# NumCrack

<div align="center">

**Independent security research & platform interoperability for NumWorks graphing calculators.**

[![License: GPL-3.0](https://img.shields.io/badge/License-GPL%203.0-blue.svg)](https://www.gnu.org/licenses/gpl-3.0)
[![Hardware: N0120](https://img.shields.io/badge/Hardware-N0120-orange.svg)](#)

</div>

---

## About NumCrack

**NumCrack** is an independent research collective dedicated to studying embedded device security and unlocking the full potential of consumer graphing calculator hardware. We believe hardware owners have the fundamental right to study, inspect, and run independent, open-source software on hardware they legitimately own.

Our projects focus on ethical reverse engineering of device interfaces, robust vulnerability research, and building developer-friendly open-source tooling.

---

## Flagship Projects

NumCrack currently maintains three core projects targeting the **NumWorks N0120**:

- [**Slothax-N0120**](https://slothax.andrei1010.dev/): An [open-source](https://github.com/NumCrack/Slothax-N0120) exploit to flash the LibreCalc bootloader on Epsilon `16.3.0` - `26.4.0`
- [**Librehax**](https://librehax.andrei1010.dev/): An exploit to flash the LibreCalc bootloader on Epsilon `26.4.1`
- **LibreCalc**: An [open-source](https://github.com/NumCrack/LibreCalc) custom bootloader, kernel and userland for NumWorks hardware

_We previously maintained **Wirehax** too, an [open-source](https://github.com/NumCrack/Wirehax) exploit to boot unsigned code on Epsilon `20.4.0` - `26.3.0`, but it was officially superseded by Slothax-N0120 on Dec 10, 2026._

---

## Unlocking Timeline

Over the years various projects have existed to unlock your calculator and get a custom bootloader. We listed them for you per Epsilon version:

- `<16.3.0`: Your device is already unlocked.
- `16.3.0` - `26.4.0`: You can use [Slothax-N0120](https://slothax.andrei1010.dev/) to unlock your device.
- `26.4.1`: You can use [Librehax](https://librehax.andrei1010.dev/) to unlock your device.
- `26.4.2+`: Librehax is officially patched on these versions. We currently aren't aware of any exploits for these versions. Did you find one? [Feel free to tell us](https://github.com/NumCrack/.github/blob/main/SECURITY.md)!

---

## Legal & Compliance

All software and research published under **NumCrack** follow strict legal and ethical boundaries:

1. **Third-Party Intellectual Property:**
  - _NumWorks_ and _Epsilon_ are registered trademarks of NumWorks SAS.
  - References to device or firmware names and models are strictly for **nominative fair use** to indicate hardware compatibility.
  - **No proprietary firmware dumps, OS images, bootloaders, or cryptographic keys are hosted or distributed** in any NumCrack repository.
2. **Right to Interoperability & Research:**
  - Development is conducted under interoperability exemptions codified in **EU Directive 2009/24/EC (Article 6)** and **US DMCA 17 U.S.C. § 1201(f)**.
3. **Academic Integrity:**
  - NumCrack tools are designed exclusively for security research and hobbyist operating system development.
  - **Our software is not designed, intended, or condoned for academic cheating or examination tampering.**
  - Flashing custom software alters or disables the hardware Exam Mode LED. Users are solely responsible for ensuring compliance with examination boards regulations (e.g., France *Circulaire n° 2015-178*, College Board SAT/AP, IB).

For comprehensive legal information, disclaimers, and warranty notices, consult [`LEGAL.md`](https://github.com/NumCrack/.github/blob/main/LEGAL.md).

---

<div align="center">
<sub>Maintained with precision by the NumCrack Team. Built for hardware owners, researchers, and developers.</sub>
</div>
