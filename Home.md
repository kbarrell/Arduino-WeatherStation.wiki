Welcome to the Arduino-WeatherStation wiki!

This project expands on a multi-sensor weather station design originally published at http://cactus.io/projects/weather/arduino-weather-station. Rather than the Ethernet-based backhaul of that original design, this current integration adopts LoRaWAN radio technology to web-connect the weather station via The Things Network (TTN) https://www.thethingsnetwork.org.

The project objective has been to deploy a full-capability station to collect weather observations and upload them to a web hosting platform for reporting and analysis. Taking advantage of the back-end integrations available via TTN, the TagoIO cloud IoT platform, https://tago.io has been used to provide the primary reporting dashboard. In addition, it further enables onward distribution of data to a public-interest weather observations website providing community access to both Australian Bureau of Meteorology and private citizen-supplied observations: http://bom-wow.metoffice.gov.uk. 

The initial implementation has chosen hardware, gateways, device libraries etc. based on browsing related community online forums.  Many potential improvements remain to be explored.  Items on the *future enhancements* list include:
* Replace ABP configuration by OTA activation of the station on TTN
* Introduce a newly-acquired multi-channel TTN gateway - The Things Indoor Gateway, TTIG
* Update to the latest available MCCI LMIC library version
* Explore adoption of the MCCI LoRaWAN higher abstraction level library, in place of direct LMIC calls.

