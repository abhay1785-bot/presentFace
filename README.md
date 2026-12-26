# PresentFace

Attendance web app that uses location, face recognition and a head-turn check to make proxy attendance harder.

**Live app:** https://abhay1785-bot.github.io/presentFace/

## Features
- Geofence: attendance only within a set radius of the class
- Face registration (with consent) and face matching
- Random head-turn check against still photos
- One entry per student per day
- One registered student per phone
- CSV download and delete-all option

## How to use
1. Open the live app and allow camera and location.
2. Set the class location.
3. Register a student's face.
4. Tap **Mark my attendance** and follow the instructions.

## Built with
HTML, CSS, JavaScript, [face-api](https://github.com/vladmandic/face-api) (`@vladmandic/face-api`), browser Geolocation API.

## Privacy and limitations
This is a hackathon prototype.
- Face data and records stay in the browser's local storage on that device.
- There is no server or teacher login, so anyone with the device can change the location or data.
- GPS can be faked, and the head-turn check can be fooled, for example by a video.

## What's next
Rotating QR codes, one-device binding and a teacher dashboard.

## AI use
The code and this README were generated with Claude, an AI assistant by Anthropic.
