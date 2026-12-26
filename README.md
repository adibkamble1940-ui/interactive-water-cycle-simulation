# Interactive Water Cycle Simulation

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![p5.js](https://img.shields.io/badge/p5.js-ED225D?style=flat&logo=p5dotjs&logoColor=white)
![Arduino](https://img.shields.io/badge/Arduino-00979D?style=flat&logo=arduino&logoColor=white)

An interactive, animated simulation of the water cycle — evaporation, condensation, precipitation and collection — built with HTML, CSS, JavaScript and [p5.js](https://p5js.org/). Learners can explore each stage, adjust simulation parameters, and answer built-in quiz questions.

## Features

- Animated canvas showing the stages of the water cycle
- Interactive controls for exploring how parameters affect the cycle
- Quiz mode with instant feedback
- Info sections explaining evaporation, condensation, precipitation and collection
- Optional Arduino/ESP32 hardware integration over Web Serial, so physical sensors and controls can drive the simulation

## Repository layout

> The runnable project currently sits in a nested folder (an artefact of how it was uploaded). The entry point is:
>
> [`interactive-water-cycle-main/interactive-water-cycle-main/index.html`](interactive-water-cycle-main/interactive-water-cycle-main/index.html)

```text
interactive-water-cycle-simulation/
└── interactive-water-cycle-main/
    └── interactive-water-cycle-main/
        ├── index.html      # Entry point
        ├── style.css       # Page styling
        ├── script.js       # UI, quiz and info logic
        ├── simulation.js   # p5.js water-cycle animation
        ├── arduino.js      # Web Serial hardware integration
        ├── water_cycle_arduino.ino  # Arduino/ESP32 sketch
        └── README.md       # Original project README
```

Flattening this nested folder to the repository root is a worthwhile tidy-up, and would also make GitHub Pages deployment straightforward.

## Run it locally

No build step or package installation is required.

```bash
git clone https://github.com/adityabkamble/interactive-water-cycle-simulation.git
cd interactive-water-cycle-simulation/interactive-water-cycle-main/interactive-water-cycle-main
```

Then either open `index.html` in a browser, or serve the folder:

```bash
python -m http.server 8000
# visit http://localhost:8000
```

Serving over `http://localhost` is recommended, because browser features such as Web Serial require a secure context (HTTPS or localhost) and a Chromium-based browser.

## Arduino integration (optional)

1. Open `water_cycle_arduino.ino` in the Arduino IDE.
2. Select your Arduino/ESP32 board and port, then upload the sketch.
3. Open the simulation in a Chromium-based browser, connect the board over USB, and use the page's connect control to pair it via Web Serial.

The simulation works without any hardware attached; the Arduino support is an optional physical-computing extension.

## Attribution

The original project README in this repository credits the design and development to **Bhanu Pal**, a B.Tech (ECE) student, as an interactive educational tool combining web development, creative coding and embedded systems. This copy is hosted in [Aditya Kamble](https://github.com/adityabkamble)'s account; credit for the original work belongs to its author as stated in the nested README.
