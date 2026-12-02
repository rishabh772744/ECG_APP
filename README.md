# Cardio Care: Live ECG Monitoring App

Cardio Care is a portable ECG monitor with a companion mobile app. A small device worn by the patient reads their ECG, works out their heart rate on the spot, and sends the readings and its GPS location over the mobile network. The app shows the live trace, the current heart rate and where the device is, and keeps a list of emergency contacts.

We built it as a team of three for our B.Tech minor project at Manipal University Jaipur in 2021, and it was graded A+.

**Demo video:** https://youtu.be/jHHniasFbH8

This repository holds the mobile app. The user and emergency-contact API lives in [ECG_Backend](https://github.com/rishabh772744/ECG_Backend) (a copy is also in the `backend/` folder here).

## How it fits together

```mermaid
flowchart LR
    A["ECG device<br/>ESP32 + ECG sensor + GPS + GSM/GPRS"] -->|"readings, heart rate, location"| B["ThingSpeak channel<br/>(time-series storage)"]
    B -->|"REST, latest 30 readings"| C["Cardio Care app<br/>(Ionic React, Android)"]
    C <-->|"login, profile, contacts"| D["ECG_Backend API<br/>(Node.js, Express, Heroku)"]
    D <--> E[("MongoDB Atlas")]
```

1. **On the device**, ESP32 firmware written in C++ filters the raw ECG signal and calculates heart rate, so only clean, useful values leave the device.
2. **Over the mobile network**, the device sends ECG samples, heart rate and GPS coordinates to a ThingSpeak channel, which stores them as a time series.
3. **In the app**, the home screen pulls the most recent readings, drops anything older than 30 minutes, and plots the ECG trace. It also shows the latest heart rate and flags anything outside 60–100 bpm.
4. **The location screen** reads the latest GPS fix and shows it on Google Maps.
5. **Accounts and emergency contacts** go through our own Express API and are stored in MongoDB.

## Features

- Phone-number sign-in with a one-time passcode
- Live ECG chart and heart-rate reading with a simple normal/abnormal indicator
- Device location on a map
- Emergency contacts you can add and view
- Profile with name, date of birth and avatar

## Tech stack

- **App:** Ionic React, TypeScript, Capacitor (Android), Axios, React Google Charts, Google Maps
- **Device:** ESP32, C++ firmware, GSM/GPRS module, GPS
- **Cloud:** ThingSpeak for sensor data; Node.js, Express and MongoDB Atlas on Heroku for user data

## Running it locally

You'll need Node.js, and Android Studio if you want to build the Android app.

```bash
npm install
npm start            # runs the app in the browser
```

To build for Android:

```bash
npm run build
npx cap sync android
npx cap open android # then run it from Android Studio
```

The ThingSpeak channel and API base URL are set in `src/pages/`. Point them at your own channel and backend if you're running your own copy.

## What I'd do differently now

This was a student prototype, and some decisions wouldn't survive in production. Since then I've spent several years running SaaS platforms on AWS, and these are the changes I'd make first:

- **Push instead of polling.** The app fetches the latest readings on request. Today I'd have the device publish over MQTT and stream updates to the app, which is faster and kinder to device batteries and data plans.
- **Secrets out of the code.** API keys and connection strings belong in environment variables or a secrets manager, not in the repository.
- **Proper authentication.** The API trusts the user ID sent by the app. I'd issue signed tokens after OTP verification, give OTPs an expiry, and send them through a real SMS provider.
- **History, not just a window.** Readings older than 30 minutes are hidden. A time-series database would let patients and doctors look back over days or weeks.
- **HTTPS everywhere**, including the sensor-data calls.
