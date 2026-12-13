# NIRMAANASTRA

**Tactical Drone Build & Endurance Console** — pick the parts, see the drone assembled in 3D, and get a flight-time and payload estimate straight away.

**Live demo:** https://nirmanasrtra.vercel.app

![NIRMAANASTRA demo: changing the build and watching the 3D model and endurance estimate update](nirmaanastra-demo.gif)

*Animated walkthrough of the console (sped up). Estimates are for guidance, not exact figures.*

## About the project

Choosing a motor, prop, battery and frame that actually work together is mostly trial and error. NIRMAANASTRA turns that into a quick design session. You choose the parts, the console builds the 3D model and calculates what the drone can realistically do.

It works in two directions:

• **Build → Endurance:** choose the parts and see the probable hover time, mission flying time and payload headroom.<br>
• **Endurance → Build:** say how long you need to fly and get a build suggestion that can get there.

## Features

• **Craft type:** FPV or full-size drone builds.<br>
• **Frame:** quad, hexa, octa and X8 coaxial layouts, from 3 inch to 15 inch frames.<br>
• **Propulsion:** prop size, motor class, ESC and flight controller options.<br>
• **Power:** PDB, battery chemistry, cell count and capacity.<br>
• **Mission:** payload presets (camera, thermal camera, medical kit, supply pack) or a custom payload weight.<br>
• **Terrain and air:** grassland, desert, forest, mountain, snow, urban and coastal terrain that change air density and derating.<br>
• **Live 3D model:** the drone is assembled on screen with labelled parts, ghost view, prop spin and orbit controls.<br>
• **Flight estimate panel:** all-up weight, hover power and current, hover endurance range, mission flying time, max thrust, thrust-to-weight ratio and spare payload.<br>
• **Warnings:** flags when a prop is too large for the frame, outside a motor's usual range, or when battery current limits full throttle.<br>
• **Endurance vs payload graph:** see how flight time drops as payload grows.<br>
• **Motor load:** per-motor load at hover.<br>
• **Build report:** download the finished build as a report.

## Screenshots

### Build console
![Build console](1-build-console.jpg)

### FPV build with a longer endurance estimate
![FPV build](2-fpv-build-19min.jpg)

### Snow terrain
![Snow terrain](3-snow-terrain.jpg)

### Coastal terrain
![Coastal terrain](4-coastal-build.jpg)

## Technology

HTML, CSS and JavaScript with a real-time 3D WebGL scene, deployed on Vercel.

## Source code

The source code is private. A demonstration is available on request.

## Author

Designed and developed by **Subhamoy Paul**<br>
GitHub: [7he-Lychnobit3-CyborG](https://github.com/7he-Lychnobit3-CyborG)

Copyright (c) 2026 Subhamoy Paul. All rights reserved.

## Contact

📞 **Phone:** +91 72783 18398<br>
📧 **Email:** [subhamoy.paul7278318398@gmail.com](mailto:subhamoy.paul7278318398@gmail.com)<br>
💼 **LinkedIn:** [Subhamoy Paul](https://www.linkedin.com/in/subhamoy-paul-b65179294)

#makeinindia #drone #fpv #robotics #dronebuilder
