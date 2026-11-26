# CarMon — Project Documentation

Welcome to the **CarMon** wiki. CarMon is a custom system for monitoring and logging vehicle operating data. The project includes OBD interface hardware, firmware, data processing tools, and an Android application. An ESP32-S3 version is being developed alongside the original PIC32 platform.

This wiki is a starting point for guides, architecture explanations, and lessons from development and board bring-up. Source files, schematics, PCB layouts, and documentation tied to a specific version remain in the main repository.

## Getting Started

- [CarMon repository](https://github.com/tio-checo/CarMon) — project source files.
- [Project README](https://github.com/tio-checo/CarMon#readme) — an overview and data processing instructions.
- [ESP32-S3 hardware](https://github.com/tio-checo/CarMon/tree/master/hw/elektro/obdII_conv_esp32s3) — published gEDA schematic and PCB layout.
- [gaf libraries](https://github.com/tio-checo/gaf) — custom gEDA symbols and PCB footprints used in CarMon; see the [setup instructions](https://github.com/tio-checo/gaf#using-the-libraries).

## Proposed Documentation Structure

The following chapters outline the documentation structure. Links lead to available pages; the remaining chapters are planned and will be added as their content is written.

### 1. Project Overview and Architecture

- CarMon's purpose and the flow of data from the vehicle to visualization and analysis.
- Differences between the original PIC32 version and the ESP32-S3 version under development.
- Main firmware modules, peripherals, and connections to host applications.
- Implementation status and verified features of each version.

### 2. ESP32-S3 Hardware

- Board overview, revisions, and main components.
- Power supply, protection circuits, connectors, and vehicle connections.
- GPIO assignments, LEDs, CAN, and other peripherals for each board revision.
- Assembly notes and the relationship between the schematic and PCB layout.

### 3. Development Environment and Firmware

- Installation and setup of the ESP-IDF version used by the project.
- Project configuration, building, and flashing firmware.
- Serial console, debugging, and troubleshooting.
- Module organization, RTL, timing, and distribution of work across CPU cores.
- A separate workflow for the original PIC32 firmware.

### 4. gEDA and PCB Libraries

- Cloning the gaf repository and registering the libraries.
- Finding symbols and footprints used in CarMon.
- Naming conventions and guidelines for editing library entries.
- Checking pin numbering, dimensions, and compatibility with the selected component.

### [5. Communication Protocol](https://github.com/tio-checo/CarMon/wiki/Communication-Protocol)

- Reference adapted from the original PIC32MX OBD Evaluation Board documentation on tio.cz.
- ASCII framing, CRC protection, module commands, responses, and examples.
- Core services, logging, CAN, OBD, RFID, and analog acquisition.
- Documented gaps and firmware-specific compatibility notes, including the ESP32-S3 port.

### 6. Measurement, Logging, and Data Analysis

- Standard OBD PIDs and definitions specific to Toyota 1AD-FTV and 2AD-FTV engines.
- Conversion of raw values into physical quantities.
- Measurement groups and sampling periods, timestamps, and record formats.
- SD recordings, DLFS, and data extraction for the applicable firmware version.
- CSV conversion and plotting with the desktop tools.

### 7. Board Bring-up and Verification

- Checks before applying power and the initial startup procedure.
- Verification of power supplies, the console, LEDs, and individual peripherals.
- Separate tests for communication and data logging.
- Recording results: board revision, firmware version, test conditions, and known limitations.

## Maintaining the Documentation

- State the board revision in hardware procedures and the firmware version or commit in firmware procedures.
- Distinguish planned features, successful builds, software tests, and verification on a physical board.
- Clearly label PIC32 and ESP32-S3 procedures to avoid mixing them up.
- Link to the relevant files in CarMon or gaf rather than duplicating source code and libraries.
- Keep Wi-Fi passwords and other credentials out of public documentation.

This wiki will grow as the project develops and verification results become available.
