
A DLNA device uses __UDP, HTTP, XML and SOAP__ to discover and manage services, which adds quite some complexity.

I implemented the functionality from scratch using the __standart Arduino Network API__ and avoided external dependencies.

The [DLNAControlPoint](https://pschatzmann.github.io/arduino-dlna/classtiny__dlna_1_1DLNAControlPoint.html) sets up a control point and lets you execute actions.
The [DLNADevice](https://pschatzmann.github.io/arduino-dlna/classtiny__dlna_1_1DLNADevice.html) class provides the setup for a basic DLNA device service. Devices are represented by the [DLNADeviceInfo](https://pschatzmann.github.io/arduino-dlna/classtiny__dlna_1_1DLNADeviceInfo.html) class. A device registers itself on the network and answers UDP DLNA queries and requests:

- UDP communication is handled via a [Scheduler](https://pschatzmann.github.io/arduino-dlna/classtiny__dlna_1_1Scheduler.html) and a [Device Request Parser](https://pschatzmann.github.io/arduino-dlna/classtiny__dlna_1_1DLNADeviceRequestParser.html).
- HTTP requests are handled with the bundled [TinyHttp Server](https://pschatzmann.github.io/arduino-dlna/classtiny__dlna_1_1HttpServer.html).
- XML service descriptions can be stored as char arrays in PROGMEM, generated dynamically using the [XMLPrinter](https://pschatzmann.github.io/arduino-dlna/structtiny__dlna_1_1XMLPrinter.html) class or writing tags directly to the Arduino Print class.
- XML Parsing can be done using the [XMLParser](https://pschatzmann.github.io/arduino-dlna/classtiny__dlna_1_1XMLParser.html), [XMLParserPrint](https://pschatzmann.github.io/arduino-dlna/classtiny__dlna_1_1XMLParserPrint.html) and [XMLAttributeParser](https://pschatzmann.github.io/arduino-dlna/classtiny__dlna_1_1XMLAttributeParser.html)
- XML is generated dynamically and not stored in RAM

Developing and debugging on a microcontroller is tedious; therefore this project can also be compiled and run on a __Linux os OS X desktop__.

