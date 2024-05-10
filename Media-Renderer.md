The device.xml is generated dynamically.

The other xml documents are provided as files:
- [connmgr.xml](https://github.com/pschatzmann/arduino-dlna-server/blob/main/docs/xml/MediaRenderer/connmgr.xml) ([as header](https://github.com/pschatzmann/arduino-dlna-server/blob/main/src/DLNA/devices/MediaRenderer/conmgr.h))
- [control.xml](https://github.com/pschatzmann/arduino-dlna-server/blob/main/docs/xml/MediaRenderer/control.xml) ([as header](https://github.com/pschatzmann/arduino-dlna-server/blob/main/src/DLNA/devices/MediaRenderer/control.h))
- [transport.xml](https://github.com/pschatzmann/arduino-dlna-server/blob/main/docs/xml/MediaRenderer/transport.xml) ([as header](https://github.com/pschatzmann/arduino-dlna-server/blob/main/src/DLNA/devices/MediaRenderer/transport.h))

The corresponding header files have been generated with the help of __xxd__. This data will be stored in PROGMEM!