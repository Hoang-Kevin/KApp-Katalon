# KApp-Neoshore QA Automation Challenge

This repository contains a Katalon Studio + Appium mobile automation project used to evaluate QA Automation Engineer candidates. Your goal is to demonstrate how you design, implement, stabilize, and report on automated tests for the **KApp-Neoshore** Android application (`androidapp/KApp-Neoshore.apk`).

---

## Project Overview

- **Tooling**: Katalon Studio (Groovy), Appium, Android SDK/Emulator or physical device.

---

## Getting Started

1. **Prerequisites**
   - Katalon Studio 9.x or later with Mobile testing plugins enabled.
   - JDK 11+, Node.js, and Appium Server (Appium Inspector optional).
   - Android SDK / Platform Tools and at least one emulator image or USB debugging enabled on a device.

2. **Project Import**
   - Clone or unzip this repo.
   - Open Katalon Studio → **File ▸ Open Project…** → select `KApp-Neoshore.prj`.


## Repository Layout

| Path | Purpose |
| --- | --- |
| `androidapp/` | Contains the application under test (`KApp-Neoshore.apk`). |
| `Profiles/` | Execution profiles and global variables. |
| `Object Repository/` | Mobile UI element definitions. |
| `Scripts/` | Auto-generated Groovy scripts backing each test case. |
| `Test Cases/`, `Test Suites/` | Katalon test case and suite descriptors. |
| `Keywords/` | Custom keywords (create here to encapsulate reusable logic). |
| `Reports/` | Execution output (XML, HTML, screenshots). |

---

## Evaluation Criteria

Reviewers focus on:
- Depth and clarity of automation strategy.
- Reliability of the Appium/Katalon implementation across multiple runs.
- Code organization, reusability, and adherence to best practices.
- Evidence of thoughtful test data management and configuration handling.
- Quality of documentation and instructions for future maintainers.

