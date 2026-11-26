
A DLNA device uses __UDP, HTTP, XML and SOAP__ to discover and manage services, which adds quite some complexity.

I implemented the functionality from scratch using the __standart Arduino Network API__ and avoided external dependencies.

The [DLNAControlPoint](https://pschatzmann.github.io/arduino-dlna/classtiny__dlna_1_1DLNAControlPoint.html) sets up a control point and lets you execute actions.
The [DLNADevice](https://pschatzmann.github.io/arduino-dlna/classtiny__dlna_1_1DLNADevice.html) class provides the setup for a basic DLNA device service. Devices are represented by the [DLNADeviceInfo](https://pschatzmann.github.io/arduino-dlna/classtiny__dlna_1_1DLNADeviceInfo.html) class. A device registers itself on the network and answers UDP DLNA queries and requests:

- UDP communication is handled via a [Scheduler](https://pschatzmann.github.io/arduino-dlna/classtiny__dlna_1_1Scheduler.html) and a [Device Request Parser](https://pschatzmann.github.io/arduino-dlna/classtiny__dlna_1_1DLNADeviceRequestParser.html).
- HTTP requests are handled with the bundled [TinyHttp Server](https://pschatzmann.github.io/arduino-dlna/classtiny__dlna_1_1HttpServer.html).
- XML is generated dynamically and not stored in RAM: the output is collected in a small buffer ([BufferedPrint](https://github.com/pschatzmann/arduino-dlna/blob/main/src/basic/BufferedPrint.h)), so that it is not sent in tiny network packets
- XML service descriptions can be stored as char arrays in PROGMEM or generated dynamically using the [XMLPrinter](https://pschatzmann.github.io/arduino-dlna/structtiny__dlna_1_1XMLPrinter.html) class
- XML Parsing can be done using the [XMLParser](https://pschatzmann.github.io/arduino-dlna/classtiny__dlna_1_1XMLParser.html), [XMLParserPrint](https://pschatzmann.github.io/arduino-dlna/classtiny__dlna_1_1XMLParserPrint.html) and [XMLAttributeParser](https://pschatzmann.github.io/arduino-dlna/classtiny__dlna_1_1XMLAttributeParser.html)

Developing and debugging on a microcontroller is tedious; therefore this project can also be compiled and run on a __Linux os OS X desktop__.

