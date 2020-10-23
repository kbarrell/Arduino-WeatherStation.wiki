# Welcome to the Arduino-WeatherStation wiki!

This project expands on a multi-sensor weather station design originally published at http://cactus.io/projects/weather/arduino-weather-station. Rather than the Ethernet-based backhaul of that original design, this current integration adopts LoRaWAN radio technology to web-connect the weather station via The Things Network https://www.thethingsnetwork.org.  Although the extended radio range of LoRaWAN technology was not required for the residential site at which the weather station was to be deployed, LoRa and TTN-hosted web distribution was chosen through personal interest to explore the technologies involved, and as a platform for expanding low power sensor coverage across the site in subsequent projects.

The project objective has been to deploy a full-capability station to collect weather observations and upload them to a web hosting platform for reporting and analysis. Taking advantage of the back-end integrations available via TTN, the TagoIO cloud IoT platform, https://tago.io has been used to provide the primary reporting dashboard.  In addition, it further enables onward distribution of data to a dedicated weather observation website providing community access to both Bureau of Meteorology and private citizen-supplied observations:  http://bom-wow.metoffice.gov.uk.  The set of observations provided from the weather station are:
* Air temperature
* Relative Humidity
* Barometric pressure at mean sea level
* Rainfall rate
* Daily accumulated rainfall
* Wind speed
* Wind direction
* Wind gust speed
* Wind gust direction

As a first Arduino development project for this author, the initial configuration was chosen to adopt the simpler, static-configuration options for LoRaWAN, with a view to increasing the flexibility with subsequent releases. Similarly, a low-cost option was chosen for the initial LoRaWAN gateway to TTN - Offering only a single radio channel rather than the standard 8-channel, this gateway was used to prototype and prove the back-end design before investing in a full function gateway.  Note that although multiple instances of similar single-channel starting points are posted across the TTN Forum, these single channel packet forwarders are considered at odds with the community-access objectives of the TTN operation and are not formally supported - and indeed openly discouraged.

While generally following the hardware approach of the original cactus.io design, this sketch integrates the examples of sensor reading provided there, with LoRa-based data transmission to the TTN, using the MCCI LMIC library, and specifically the ttn-abp-dragino-lorashield-au915 example from Thomas Laurenson: https://www.thomaslaurenson.com/blog/2018/07/21/dragino-lorashield-on-AU915-using-arduino-lmic-library.  The key components / configuration choices adopted for the initial development can be summarised as:

Target device: Dragino LoRa Shield (AU915) with Arduino Mega 2560
LoRaWAN Target frequency: AU915 sub-band 2 (916.8 to 918.2 uplink)
LoRaWAN Authentication mode: Activation by Personalisation (ABP)
TTN Gateway:   Dragino LG-01N packet forwarder
TTN Application Integrations:   TagoIO and ThingSpeak
