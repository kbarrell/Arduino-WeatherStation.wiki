The cloud based IoT platform [TagoIO](https://tago.io/) has been used to accumulate the observation data forwarded through TTN and to handle both the presentation of a status dashboard as well as on-forwarding to a public [Weather Observations Website WOW](https://bom-wow.metoffice.gov.uk/).  The TTN Integration with TagoIO forwards each received payload of observation data, after having reformatted it for the TagaIO API requirements.  Received data is accumulated in a data Bucket in Tago and assigned against a specific Device.   TagoIO needs to be configured for several specific tasks:
* Decoding and filtering the incoming payload from TTN
* Preparing the revised data set for submission to WOW
* Defining scheduled or conditionally-triggered Actions to be taken

## Incoming Payload Decode & Filter
Following inspection of the payload format delivered by TTN, a filtering / decoding script was developed to:
* Filter and discard data fields provided by TTN which are not central to the weather observations themselves.  Examples include the details of the LoRaWAN radio parameters used to deliver data to TTN, payload counters from the device transmission.
* Calculate the Compass Point heading that corresponds to the reported wind direction angle which was received as degrees form North. A look-up of lat/long positions corresponding to compass point directions around the observation site is added, in order to assist graphical display on the reporting dashboard.

The Payload Decoder script follows:
```javascript
/* This is a default example for payload parser.
** The ignore_vars variable in this code should be used to ignore variables
** from the device that you don't want.
**
** Testing:
** You can do manual tests to this parse by using the Device Emulator. Copy and Paste the following code:
** [{ "variable": "payload", "value": "0109611395" }]
**
*/
// Add ignorable variables in this array (blacklist).
const black_list = ['port','data_rate','frequency','dev_id','counter','is_retry','snr','decoded_payload','downlink_url','rssi','ttn_payload','hardware_serial','gtw_id','coding_rate','latitude', 'longitude','location_source','altitude'];
//{"variable":"location","value": "Winston", "location":{"lat":-38.2929,"lng":144.996}}
//  Leaves the following variables (whitelise) to be passed through filter
//  variables white_list = ['field1', 'field2', 'field3', 'field4', 'field5', 'field6', 'field7', 'field8', 'field9','timestamp','devicetemp' ]
// Remove unwanted variables.
payload = payload.filter(x => !black_list.includes(x.variable));

// You can edit any variable that's being added to your device.
// For example, if you need to convert a variable from Fahreinth to Celsius, uncomment the following code:
// const temperature = payload.find(x => x.variable === "temperature");
// if (temperature) {
//   temperature.value = (5 / 9) * (temperature.value - 32);
//   temperature.unit = "C";
// }
const compassPts = [
  ['N',	-38.24760362,	144.996206],
  ['NNE',	-38.25102673,	145.0181455],
  ['NE',	-38.26077578,	145.0367449],
  ['ENE', -38.27536873,	145.0491727],
  ['E', -38.29258605,	145.0535367],
  ['ESE', -38.30980746,	145.0491727],
  ['SE', -38.32441027,	145.0367449],
  ['SSE', -38.33416919,	145.0181455],
  ['S', -38.33759638,	144.996206],
  ['SSW', -38.33416919,	144.9742665],
  ['SW', -38.32441027,	144.9556671],
  ['WSW', -38.30980746,	144.9432393],
  ['W', -38.29258605,	144.9388753],
  ['WNW', -38.27536873,	144.9432393],
  ['NW', -38.26077578,	144.9556671],
  ['NNW', -38.25102673,	144.9742665]
];
var index = 0;
//  Find compass point for wind direction 
const windDir = payload.find(x => x.variable === "field7");
if (windDir.value <= 349) {
  index = Math.round((windDir.value)/22.5);
}

payload.push({"variable":"winddirloc","value": compassPts[index][0], "location":{"lat":compassPts[index][1],"lng":compassPts[index][2]}});
```