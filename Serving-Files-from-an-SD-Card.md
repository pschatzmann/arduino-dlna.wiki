A microcontroller can act as a DLNA __Media Server__ for the files on an SD card: DLNA clients (control points) browse the directories and the renderers download and play the files.

## How it works

The [SdFatContentProvider](https://pschatzmann.github.io/arduino-dlna/classtiny__dlna_1_1SdFatContentProvider.html) scans the file system __once__ in `begin()` and keeps the directory tree in memory (PSRAM if available). Browse requests are answered from this tree, so they do not access the SD card.

The files are served by the http server of the media server at `/files?ID=<id>`: this is the resource URL which is reported to the DLNA clients. A single call of `addFileHandler()` registers the handler, which supports

- `GET`: the full file with the correct `Content-Type` (e.g. `audio/mpeg`)
- `HEAD`: the header only
- `Range` requests: `206 Partial Content` (and `416 Range Not Satisfiable`), so that clients can seek

The content provider works with any file system which provides SdFat's recursive `ls()` and an `open(path)` method. The following file systems are supported:

| File System | Class to pass to the Content Provider | Example |
|---|---|---|
| [SdFat](https://github.com/greiman/SdFat) | `SdFs` (or another SdFat class) | [device-media-server-sdfat](https://github.com/pschatzmann/arduino-dlna/tree/main/examples/device-media-server-sdfat) |
| ESP32 file systems (`fs::FS`, e.g. `SD_MMC`) | [ESP32FSAdapter](https://github.com/pschatzmann/arduino-dlna/blob/main/src/tools/ESP32FSAdapter.h) | [device-media-server-sdmmc](https://github.com/pschatzmann/arduino-dlna/tree/main/examples/device-media-server-sdmmc) |
| [TinyFATFS](https://github.com/pschatzmann/TinyFATFS) | [TinyFATFSAdapter](https://github.com/pschatzmann/arduino-dlna/blob/main/src/tools/TinyFATFSAdapter.h) | [device-media-server-tinyfatfs](https://github.com/pschatzmann/arduino-dlna/tree/main/examples/device-media-server-tinyfatfs) |

The adapters read the directories without opening the individual entries: `ESP32FSAdapter` uses `File::getNextFileName(&isDir)` and `TinyFATFSAdapter` uses the FatFs directory functions.

## Sketch

Here is the relevant part of the SD_MMC example:

```cpp
#include "FS.h"
#include "SD_MMC.h"
#include "dlna.h"
#include "WiFi.h"
#include "tools/SdFatContentProvider.h"
#include "tools/ESP32FSAdapter.h"

ESP32FSAdapter sd(SD_MMC);
SdFatContentProvider<ESP32FSAdapter> contentProvider;

WiFiServer wifi(9000);
HttpServer<WiFiClient, WiFiServer> server(wifi);
UDPService<WiFiUDP> udp;
DLNAMediaServer<WiFiClient> mediaServer(server, udp);

void setup() {
  ...
  SD_MMC.begin("/sdcard", true);

  // scan the file system
  contentProvider.begin(sd, "/");

  // serve the files at /files?ID=<id> (GET, HEAD and Range requests)
  contentProvider.setPath("files");
  contentProvider.addFileHandler(server);

  // provide the directory tree to the DLNA clients
  mediaServer.setPrepareDataCallback(...);  // -> contentProvider.prepareData()
  mediaServer.setGetDataCallback(...);      // -> contentProvider.getData()
  mediaServer.begin();
}

void loop() { mediaServer.loop(); }
```

For TinyFATFS you use `fatfs::SDClass sd;` with `TinyFATFSAdapter fs_adapter(sd);` and for SdFat you can pass the `SdFs` object directly. Please consult the examples for the complete sketches.

## Tested Setup

The SD_MMC and TinyFATFS examples were tested on an __ESP32-S3__ with its onboard microSD slot (SDMMC in 1-bit mode; for TinyFATFS with the `Esp32SdmmcIO` driver) and a card with 2054 directory entries:

| | Directory scan at startup | Browse |
|---|---|---|
| TinyFATFS | 3.7 s | approx. 0.25 s |
| ESP32 SD_MMC (`ESP32FSAdapter`) | 7.3 s | approx. 0.25 s |

The following clients were used on Linux: VLC 3.0.20 (including seeking), GStreamer 1.24.2, ffprobe 6.1.1 and curl.

## Configuration

| Define | Default | Description |
|---|---|---|
| `DLNA_HTTP_REPLY_BUFFER_SIZE` | 1024 | Buffer size used to send replies which are generated via a callback (e.g. the XML of Browse results) |

## Troubleshooting

- `[NetworkClient.cpp:435] write(): fail on fd ..., errno: 104, "Connection reset by peer"` is reported by the ESP32 core (with Core Debug Level `Error` or higher) when a client closes the connection before the whole file was sent: e.g. when you stop the playback or when the client seeks. The server stops the transfer and is ready for the next request.
- The http server processes one request at a time: while a file is being sent, other requests have to wait.
- Make sure that the SD card can be accessed (e.g. with the SD examples of your core) before you start with the media server.

## Testing

[tests/test_file_server.py](https://github.com/pschatzmann/arduino-dlna/blob/main/tests/test_file_server.py) checks `HEAD`, `Range` requests and invalid file ids against a running media server. Use the URL of a file (from the `<res>` element of a Browse reply) with more than 1000 bytes:

```bash
pytest -q tests/test_file_server.py --file-url="http://192.168.1.50:9000/files?ID=52"
```
