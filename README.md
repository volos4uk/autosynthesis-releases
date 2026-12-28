# Autosynth: automated chemical reactor

An automated chemical synthesis device built around the ESP32-S3, with a desktop control app, **Autosynth Control**.

## Features

- Modular state-machine firmware with cooperative multitasking
- Cascade PID controllers for precise heating
- Fail-safe logic with thermal runaway protection
- Asynchronous JSON communication over USB / Wi-Fi
- State-driven desktop UI

## Tech stack

| Part | Technology |
| --- | --- |
| Microcontroller | ESP32-S3 |
| Firmware | C++ |
| Desktop app | Electron, JavaScript |
| Link | JSON over USB / Wi-Fi |

## Download

Get the Windows build from [Releases](https://github.com/volos4uk/autosynthesis-releases/releases/latest):

- `Autosynth-Control-Setup-<version>.exe`: installer
- `Autosynth-Control-<version>.exe`: standalone executable

The app is the control panel for the Autosynth device.

## Author

Oleksandr Voloshchuk, Junior Embedded / IoT Engineer

[GitHub](https://github.com/volos4uk) · [CV](https://volos4uk.github.io/CV/)
