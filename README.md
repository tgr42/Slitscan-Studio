# Slit Scan Studio

Make slit-scan images and videos from video files or a webcam, right in your browser.

It is a single HTML file. There is nothing to install, nothing is uploaded, and it works offline. Your videos stay on your computer.

**Try it:** https://tgr42.github.io/Slitscan-Studio/

<p align="center"><img src="screenshots/main-dark.png" alt="Slit Scan Studio in dark mode" width="600" hspace="20"></p>


## What it does

- **Slit-scan prints.** Take a thin slit from every frame of a video and stack the slits into one image. Choose horizontal or vertical slits, the slit position and width, the start and end points, and the image length.
- **Smooth motion.** Optional smoothing between frames, with a Standard method and an Edge-safe method.
- **Twist videos.** Turn a clip into a slit-scan video.
- **Batch.** Make many prints from one video in one go and download them as a zip.
- **Webcam mode.** Scan live from a camera, including a Sweep mode.

<p align="center"><img src="screenshots/webcam-horizontal-51-gallery.png" alt="Slit Scan Studio webcam mode" width="350" hspace=""> <img src="screenshots/webcam-scanning.png" alt="Slit Scan Studio webcam mode" width="350" hspace="5"></p>

- **Credit line.** Optionally burn a credit or title into saved prints, with your choice of corner and colour. You can pick the colour from the print itself.
- **File properties.** Saved JPEG files carry the source video name, the source time range, the slit settings, the program name, and your Author and Copyright, so they show on the Details tab in Windows.

<p align="center"><img src="screenshots/saving-and-credit.png" alt="Slit Scan Studio saving and credit" width="30%" hspace="20"></p><br>

- **Remembers things.** Your settings, and the last video with its start, end and length, are kept between visits.
- **Gallery.** Keep your prints in a gallery with flip and rotate buttons, a Compare view and a full-size print viewer.
- **Keyboard shortcuts.**
- **Themes.** Light and dark, with a choice of colours.
<p align="center"><img src="screenshots/theme-picker.png" alt="Slit Scan Studio theme picker" width="600"></p>  

## How to use it

1. Open `index.html` in a modern browser (Edge, Chrome or Firefox).
2. Choose a video, or switch to the webcam.
3. Pick the slit direction, position, start and end, and the image length.
4. Press the button to make the print.
5. Save it as JPEG or PNG.

## Tips

- Save as **JPEG** if you want the details (title, author, copyright and so on) to show in Windows file properties. Windows does not show these fields for PNG.
- Footage with a steady camera and one moving subject, such as cars passing or an object on a turntable, gives the clearest results.
- Higher frame rates (120 or 240 fps) give smoother, more detailed prints.
- Large videos are processed in your browser, so a computer with more memory handles long, wide prints better.


<p align="center"><img src="screenshots/example-print.png" alt="Slitscan of ex-military Land Rover" width="700" hspace=""></p>
<p align="center"><img src="screenshots/P9201212_Findhorn-stones waves.png" alt="Waves and stones at Findhorn beach" width="340" hspace="5"> <img src="screenshots/P9201214_Findhorn-stones waves.png" alt="Waves and stones at Findhorn beach" width="340" hspace=""></p>
<p align="center"><img src="screenshots/Woman-Findhorn-H14.png" alt="Woman waling on Findhorn beach" width="700" hspace=""></p>

## Privacy

Everything runs locally in your browser. No video, image or setting is sent anywhere. Settings and the last-used video are stored in your own browser only.

## Notes

- Fonts load from Google Fonts when you are online. Offline, the app falls back to a system font.
- Settings are stored per web address, so a different address starts with fresh settings.
<br>
© 2026 Tim Riches. All rights reserved.
