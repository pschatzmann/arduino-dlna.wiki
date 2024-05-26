We try to provide the implementation example for a DLNA media renderer.

The following xml documents are provided as files:
- [connmgr.xml](https://github.com/pschatzmann/arduino-dlna-server/blob/main/docs/xml/MediaRenderer/connmgr.xml) ([as header](https://github.com/pschatzmann/arduino-dlna-server/blob/main/src/dlna/devices/MediaRenderer/conmgr.h))
- [control.xml](https://github.com/pschatzmann/arduino-dlna-server/blob/main/docs/xml/MediaRenderer/control.xml) ([as header](https://github.com/pschatzmann/arduino-dlna-server/blob/main/src/dlna/devices/MediaRenderer/control.h))
- [transport.xml](https://github.com/pschatzmann/arduino-dlna-server/blob/main/docs/xml/MediaRenderer/transport.xml) ([as header](https://github.com/pschatzmann/arduino-dlna-server/blob/main/src/dlna/devices/MediaRenderer/transport.h))

The corresponding header files have been generated with the help of __xxd__. This data will be stored in PROGMEM!

The device.xml is generated dynamically:

```xml
<?xml version="1.0"?>
<root xmlns="urn:schemas-upnp-org:device-1-0">
<specVersion>
<major>1</major>
<minor>0</minor>
</specVersion>
<URLBase>http://192.168.1.35:9876/dlna</URLBase>
<device>
<deviceType>urn:schemas-upnp-org:device:MediaRenderer:1</deviceType>
<friendlyName>Arduino Media Renderer</friendlyName>
<manufacturer>Phil Schatzmann</manufacturer>
<manufacturerURL>https://www.pschatzmann.ch/</manufacturerURL>
<modelDescription/>
<modelName/>
<modelNumber/>
<serialNumber/>
<UDN>uuid:09349455-2941-4cf7-9847-1dd5ab210e97</UDN>
<UPC/>
<iconList>
<icon>
<mimetype>image/png</mimetype>
<width>512</width>
<height>512</height>
<depth>8</depth>
<url>/icon.png</url>
</icon>
</iconList>
<serviceList>
<service>
<serviceType>urn:schemas-upnporg:service:RenderingControl:1</serviceType>
<serviceId>urn:upnp-org:serviceId:RenderingControl</serviceId>
<SCPDURL>/RC/service.xml</SCPDURL>
<controlURL>/RC/control</controlURL>
<eventSubURL>/RC/event</eventSubURL>
</service>
<service>
<serviceType>urn:schemas-upnporg:service:ConnectionManager:1</serviceType>
<serviceId>urn:upnp-org:serviceId:ConnectionManager</serviceId>
<SCPDURL>/CM/service.xml</SCPDURL>
<controlURL>/CM/control</controlURL>
<eventSubURL>/CM/event</eventSubURL>
</service>
<service>
<serviceType>urn:schemas-upnp-org:service:AVTransport:1</serviceType>
<serviceId>urn:upnp-org:serviceId:AVTransport</serviceId>
<SCPDURL>/AVT/service.xml</SCPDURL>
<controlURL>/AVT/control</controlURL>
<eventSubURL>/AVT/event</eventSubURL>
</service>
</serviceList>
</device>
</root>
```