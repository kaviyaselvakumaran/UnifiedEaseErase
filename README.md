# Unified Ease Erase (UEE)
### A Unified Data Sanitization System for Linux and Android Devices

**Developed by:** KAVIYA S  
**Institution:** Bannari Amman Institute of Technology

---

## Overview

**Unified Ease Erase (UEE)** is a secure and configurable data sanitization system designed to simplify storage-device erasure across Linux systems and Android devices through Android Debug Bridge (ADB).

The project aims to bridge the gap between powerful data-wiping utilities and user-friendly operation. It provides an intuitive experience for beginners while offering advanced customization, automation, and device-processing capabilities for technical users.

UEE brings multiple storage technologies and operating environments under a unified configuration-driven architecture, emphasizing reliability, transparency, consistency, and ease of use.

## Project Demonstration

🎥 **Watch the Demo:** [Unified Ease Erase – Project Demo](https://github.com/user-attachments/assets/6f0cb345-91f6-48a4-9590-a143d40dd75f)

---

## 1. Supported Platforms

### Linux
- Primary environment for UEE tools.
- Command-Line Interface (CLI) for advanced users.
- Text User Interface (TUI) for interactive operation.
- Supports configurable and automated erasure workflows.

**Run the TUI version:**
```bash
sudo python3 uee-tui.py
```

**Run the CLI version:**
```bash
sudo python3 uee-cli.py
```

### Android (via ADB)
- Automatically detects authorized Android devices.
- Provides an automated internal-storage erasure workflow.
- Supports factory-reset operations where available.
- Uses a unified configuration approach for consistent operation.

---

## 2. Supported Storage Technologies

UEE is designed to support multiple storage technologies:

| Storage Type | Description |
|---|---|
| HDD | Hard Disk Drives |
| SATA SSD | SATA-based Solid State Drives |
| NVMe SSD | Non-Volatile Memory Express Drives |
| eMMC | Embedded MultiMediaCard |
| UFS | Universal Flash Storage |

*Actual erasure capabilities depend on device hardware, firmware, operating-system permissions, and the sanitization method supported by the device.*

---

## 3. Operating Modes

### Basic Mode
Designed for users who prefer a simple and guided experience.

- Automatic storage-device detection.
- Simple erasure options.
- Write Zeroes and Write Ones patterns.
- Optional verification pass.
- Auto Erase using recommended settings.

### Advanced Mode
Designed for technical users who require greater control.

- Customizable wipe patterns.
- Configurable number of passes.
- Verification controls.
- Flexible end-action settings.
- Configuration-driven execution through CLI and TUI.

---

## 4. Unified Configuration System

UEE uses a centralized configuration file:

`uee_config.json`

The configuration file manages:

- Erasure patterns.
- Number of overwrite passes.
- Verification settings.
- Post-erasure actions.
- Consistent workflow settings across supported platforms.

This unified approach reduces configuration duplication and makes the system easier to maintain and extend.

---

## 5. Data Sanitization Methods

UEE includes configurable overwrite patterns:

| Method | Pattern |
|---|---|
| Write Zeroes | `0x00` |
| Write Ones | `0xFF` |
| Random Data | Randomly generated data |
| Multi-Pass | User-defined pattern sequences |

An optional verification process checks whether the expected data pattern was written successfully.

**Important:** Overwriting is not guaranteed to sanitize every SSD, NVMe, eMMC, or UFS device because of wear-leveling, remapped blocks, and controller-level storage management. Device-supported sanitize or secure-erase commands may be required for stronger assurance.

---

## 6. Android Erasure Workflow (ADB)

UEE extends its workflow to Android devices using ADB.

Key capabilities include:

- Automatic detection after device authorization.
- Internal-storage erasure workflow.
- Factory-reset triggering where supported.
- Reduced manual interaction.
- Consistent configuration-based operation.
- Potential for standardized bulk-device processing.

The actual scope of erasure depends on Android version, device permissions, bootloader state, and manufacturer implementation.

---

## 7. Key Features

- **Unified Architecture:** One system designed for Linux and Android workflows.
- **Dual Interface:** CLI and TUI support.
- **Flexible Configuration:** Centralized JSON-based settings.
- **Multiple Storage Technologies:** Designed for HDD, SSD, NVMe, eMMC, and UFS.
- **Customizable Erasure:** Supports multiple patterns and pass configurations.
- **Verification Support:** Optional post-erasure checks.
- **Automation-Oriented:** Designed with repeatable workflows in mind.
- **User-Friendly Design:** Suitable for beginners and advanced users.

---

## 8. Technology Stack

- **Programming Language:** Python
- **Configuration:** JSON
- **Operating Environment:** Linux
- **Android Integration:** Android Debug Bridge (ADB)
- **Interfaces:** CLI and TUI

---

## 9. Responsible Usage

UEE is intended for authorized data sanitization, device recycling, system maintenance, and responsible device decommissioning.

**Warning:** Data erasure is destructive and may be irreversible. Always verify the selected target device before starting an operation. Back up important information and use the tool only on devices you own or are authorized to manage.

---

## 10. Developer

**KAVIYA S**  
Bannari Amman Institute of Technology

*Project: Unified Ease Erase (UEE)*

---

## Final Thought

> "Data security does not end when information is deleted. True security begins when sensitive data can no longer be recovered."

**Unified Ease Erase is built on one simple vision: making secure data sanitization more accessible, consistent, and manageable across platforms.**

*Simplifying the process. Strengthening data security. Building a more responsible digital future.*
