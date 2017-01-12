
# Organization

# Architecture (HW & SW)

# Service Design

# MVP

# Implementation

## beacons

### Onyx Beacon

#### Configuration of Onyx Beacons

- Registration for the 'beacon management CMS' on the website connect.onyxbeacon.com.
- Add a new 'iBeacon' with major and minor numbers which can be found on the beacon.
- Download the Onyx Beacon app on mobile device and activate bluetooth.
- Update the firmware on the Onyx Beacon in order to support Eddystone protocol using the Onyx Beacon app (at least         version 4.0.5).
- **Issue**: Android version exists, but only offers limited functionalities. Currently, it is not possible to configure Onyx Beacons or update the firmware.
- Change protocol from 'iBeacon' to 'Eddystone URL'. Make sure that protocol actually changed to 'Eddystone' and not reverted back to 'iBeacon'.
- **Issue:** Several retries were needed in order to change the protocol. App seems to be buggy.
- Insert the URL which refers to the mysensors platform in the field 'URL'.
- **Issue:** URL must start with 'https:' and must not contain more than 17 characters. We used a link shortener.

#### Configuration of Eddystone Beacons
- Registration on estimote.com to buy Estimote Beacons (the ownership rights are automatically assigned to the purchaser).
- Download the Estimote app on mobile device and activate bluetooth.
- Configure the Beacons by adding the URL. 

#### Self-Development
- 

#### Conclusion:
- If you consider buying beacons, we recommend to buy the Estimote Beacons because the usability and configuration is much easier. 

#### Service discovery using Beacons

- Due to the missing functionality of Onyx Beacon App on Android devices and to be independent from Onyx beacons we were looking for an alternative app. Several apps were considered:

Google Chrome
- For Android devices, physical web needs to be activated in privacy settings. Furthermore, a web-bluetooth needs to be activated at [chrome://flags/#enable-web-bluetooth](chrome://flags/#enable-web-bluetooth). Beacons can then be found at [chrome://physical-web](chrome://physical-web) on android devices.
- **Issue:** Beacons could not be found on iOS devices.

PHY.net
- **Issue:** Beacons could neither be found on Android nor iOS devices.

Physical Web
- Works great on iOS devices 
- **Issue:** Beacons could not be found on Android devices.

BeaconScanner
- Works great on Android devices.
- **Issue:** No app available for iOS devices.

Onyx Beacon
- Beacons can be found on both operating systems, but the link provided by the beacon is not clickable. App is intended as a configuration tool for the beacons and not for service discovery.

estimote
- Beacons can be found on both operating systems, but the link provided by the beacon is not clickable. App is intended as a configuration tool for the beacons and not for service discovery.

# Ideas (not implemented)

## Self-Development (App) 
Pro: 
- Independency
- Implementation of complex use-cases possible 
Contra: 
- Costs
- High-effort to develop and maintain the application
- Beacons might dissapper from the market
- Implemetation with other apps works
Conclusion: 
- No need for a self-developed app

# Presentation

---

ab hier Bezug zur Vorlesung

# Documentation

# IoT Design Methods

# Classification to IoT Architecture

# Value Proposition