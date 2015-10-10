# Car OBD 2 Analysis
## Background
* OBD-II data aggregation
 * part: OBD-II signals transmitter H/W + Bluetooth + OBD-II signals sender Android App + Data Network (2G+)
 * Read OBD-II signals from Dongle directly attached to the car port
 * Send OBD-II signals data from Dongle to Bluetooth-enabled Android device
 * Publishes (pushes) OBD-II signals data from Android device to messaging server: "iot/obd2/camry"
* OBD-II data analysis
 * part: OBD-II data aggregator (server S/W)
 * Subscribes OBD-II signals data to messaging server: "iot/obd2/camry"
 * Receives OBD-II signals data from messaging server: e.g. { timestamp, car_info, location_gps, fuel gauge level, engine oil gauge level, car speed, car temperature, etc. }
 * Filter OBD-II signals data: Reasoning Engine & Filtering for subscriber's of specific condition (e.g. if fuel gauge level is low <= 20%, then let me know)
 * Publishes analyzed OBD-II data: matched / filtered data is published to subscriber (app user)
* Car management app
 * part: car management app (Android or PC / Linux app)
 * Subscribes to specific filter alarm: e.g. fuel gauge level alarm with low ( <= 20%)
 * Receives specific alarm & notifies it to user: e.g. voice { "fuel level is low, it's under 20%!" }

## OBD-II signals transmitter
* ELM 327 OBD2 Scanner
 * ELM 327 Bluetooth OBD2 Scan Tool Super Mini Bluetooth CAN-BUS Diagnostic Tool with Power Switch for Android Symbian Windows ([Amazon.com $9.99](http://www.amazon.com/gp/product/B014CONT48?colid=26LGMCOJMK88R&coliid=I1VLT3088M7TVX&ref_=wl_it_dp_o_pC_nS_ttl))

## OBD-II signals data receiver
* Android Application
 * Android Torque (free version)
 * Open Source application: [https://github.com/pires/android-obd-reader], modify this s/w and send data to messaging server
![android-obd-reader](https://github.com/pires/android-obd-reader/raw/master/Screenshot.png)
* Linux Application (prefer receiving signals data via Android App, or Raspberry Pi / Arduino + 2G+)
 * Open-source OBD-II diagnostics: python - [pyOBD](http://www.obdtester.com/pyobd)
* Other S/W: [link](http://elmelectronics.com/obdsoftware.html#Other)

## OBD-II IoT messaging broker
* build with MQTT messaging server (or AWS IoT broker - same MQTT + HTTP)
