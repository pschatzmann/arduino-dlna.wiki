This project can be built (and debugged) on the desktop using CMake.
A regular build is done with:

```bash
mkdir build
cd build
cmake ..
make
```
You can also build for __Debugging__:

```bash
mkdir build
cd build
cmake -DCMAKE_BUILD_TYPE=Debug ..
make
```

## Running the Tests

The build also creates some test programs in `build/examples/tests`. The following ones check themselves and exit with a non zero code if a test fails:

```bash
./examples/tests/http-range/http-range
./examples/tests/buffered-print/buffered-print
./examples/tests/tinyfatfs-adapter/tinyfatfs-adapter
./examples/tests/renderer-metadata/renderer-metadata
```

The [tests](https://github.com/pschatzmann/arduino-dlna/tree/main/tests) directory contains Python integration tests (pytest) which run against a media server on the desktop or on a microcontroller. Please consult the [README](https://github.com/pschatzmann/arduino-dlna/blob/main/tests/README.md) for the details.
