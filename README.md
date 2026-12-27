# PresentFace

Attendance web app that uses login, location, face recognition and a head-turn check to make proxy attendance harder.

**Live app:** https://abhay1785-bot.github.io/presentFace/

## Features
- Email login with teacher approval of each student
- Teacher is warned when two accounts have a similar face or share a browser, and cannot approve a face that is already approved
- Password reset and date-wise attendance view
- Geofence set by the teacher
- Random head-turn check against still photos
- Photo taken with each attendance, visible to the teacher
- One entry per student per day, CSV export
- Monthly attendance history and percentage for students
- Manual attendance correction by the teacher, labelled as manual

## How to use
1. Student: create an account, allow the camera, register your face and wait for approval.
2. Teacher: log in with the verified teacher account, set the class location and approve students.
3. Student: tap **Mark my attendance**, allow location and follow the instructions.

## Built with
HTML, CSS, JavaScript, [face-api](https://github.com/vladmandic/face-api), Geolocation API, Firebase Authentication and Cloud Firestore.

## Privacy and limitations
This is a hackathon prototype.
- With consent, face data and attendance photos are stored in Firestore.
- The teacher can delete a student and their records. The login account itself is removed from the Firebase console.
- Location, face and head-turn checks run in the browser, so a skilled user can bypass them. GPS can be faked.

## What's next
Server-side checks, rotating QR codes and stronger liveness detection.

## AI use
The code and this README were generated with Claude, an AI assistant by Anthropic.
