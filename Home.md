
# Organization

# Architecture (HW & SW)

# Service Design

# MVP

# Implementation

## beacons

### Onyx beacon

#### Configuration of Onyx Beacons

- Registration for the 'beacon management CMS' on the website connect.onyxbeacon.com.
- Add a new 'iBeacon' with major and minor numbers which can be found on the beacon.
- Download the onyx beacon app on mobile device and activate bluetooth.
- Update the firmware on the onyx beacon in order to support eddystone protocol using the onyx beacon app (at least         version 4.0.5).
- **Issue**: Android version exists, but only offers limited functionalities. Currently, it is not possible to configure Onyx Beacons or update the firmware.
- Change protocol from 'iBeacon' to 'Eddystone URL'. Make sure that protocol actually changed to 'Eddystone' and not reverted back to 'iBeacon'.
- **Issue:** Several retries were needed in order to change the protocol. App seems to be buggy.
- Insert the URL which refers to the mysensors platform in the field 'URL'.
- **Issue:** URL must start with 'https:' and must not contain more than 17 characters. We used a link shortener.

#### Service discovery using Onyx Beacons

- Due to the missing functionality of Onyx Beacon App on Android devices and to be independent from Onyx beacons we were looking for an alternative app. Several apps were considererd:

PHY.net
- **Issue:** Beacons could not be found both on Android and iOS devices.

Google Chrome
- For Android devices, physical web needs to be activated in privacy settings. Furthermore, a 
- **Issue:** 

https://developers.google.com/web/updates/2015/07/interact-with-ble-devices-on-the-web




# Presentation

---

ab hier Bezug zur Vorlesung

# Documentation

# IoT Design Methods

# Classification to IoT Architecture

# Value Proposition