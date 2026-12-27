# e-paper-firmware

This project’s goal is to run on an ESP32-S3 and show images on an e-paper screen, while providing a reusable firmware foundation for the display pipeline and related custom components.

## Project setup (ESP-IDF + ESP32-S3)

This repository is structured as a standard ESP-IDF project targeting **ESP32-S3**.

### Prerequisites

- ESP-IDF installed and exported in your shell
- Python environment set up per ESP-IDF instructions
- A connected ESP32-S3 board

### Build, flash, and monitor

From the repository root:

```bash
idf.py set-target esp32s3
idf.py build
idf.py -p <PORT> flash monitor
```

On boot, the firmware prints basic hardware information (target, cores, revision, features, flash size), which serves as a minimal skeleton application.

## Custom components from another GitHub repository

For external components, this repository uses ESP-IDF component dependencies declared in `idf_component.yml`.
See [`components/README.md`](components/README.md) for the complete workflow and examples.
