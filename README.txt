Google Fitbit Air redesign: site + live AR try-on
=================================================

WHY THIS FOLDER EXISTS
The claude.ai artifact viewer blocks the camera, so the try-on can't run there.
This folder is the whole site plus ar.html, ready to put on any HTTPS host.

PUT IT ONLINE (about 1 minute, free)
(Live on GitHub Pages: https://kartikkasat1120-max.github.io/fitbit-air-redesign/)

1. Unzip this file.
2. Open https://app.netlify.com/drop in a desktop browser.
3. Drag the unzipped folder onto the page. Sign in if asked.
4. Netlify gives you an https:// link. Open it.
   The QR code in "See it on your wrist" now opens the live try-on on your phone.

Alternative: GitHub Pages (push the folder to a repo, then Settings > Pages).

USING THE TRY-ON
- Open <your-link>/ar.html on your phone (or scan the QR on the desktop page).
- Tap "Start camera" and allow camera access.
- Point the rear camera at your other wrist, back of the hand towards the camera.
- Pick a colour, then "Save photo" or "Choose this band" (goes back to the page
  with that band selected).
- The first load downloads Google's hand-tracking model (~8 MB). Use good Wi-Fi.

WORKS ON
- Android: Chrome. iPhone: Safari (iOS 16+). Desktop: Chrome, Edge, Safari with a webcam.
- It needs HTTPS. It won't work from a file:// link or inside the claude.ai viewer.

TIPS FOR THE PRESENTATION
- Good, even light. Plain background. Sleeve pulled up.
- Keep the whole hand in frame: tracking uses the knuckles to find the wrist.
- Rehearse once on the venue Wi-Fi, and keep a screen recording as backup.

PRIVACY
Hand tracking runs on the phone (MediaPipe Hand Landmarker). No camera frames
are uploaded or stored. A photo is only saved if you tap "Save photo".
