Welcome to the official Wiki of the ESP32-S3 Smart Irrigation & Climate Control project! This repository provides an industrial-grade, secure, and modular automation system designed for multi-zone agricultural management, greenhouse climate tracking, and smart lighting integration.

🚀 Project Overview
This system bridges the gap between traditional agricultural setups and modern IoT automation. Powered by an ESP32-S3 microcontroller, it offers local web-based control protected by TOTP 2FA (Google Authenticator) security, real-time sensor monitoring, and automated safety cutoffs.

Key Features:
Multi-Zone Irrigation: Manages up to 8 relay channels with individual custom timers and sequential execution modes (including dual-mode operation).

Robust Security: Implements TOTP-based two-factor authentication for administrative web interface access.

Environmental Sensing: Integrates DHT11 (Temperature & Humidity), LDR (Day/Night detection), and digital soil moisture sensors.

WLED Integration: Automatically triggers lighting effects (such as Pacific Wave water effects and automated night lighting) via HTTP REST commands.

Hardware Enclosure: Custom 3D-printed components designed for secure and clean panel assembly.

🗺️ Project Roadmap & Future Plans
We are continuously improving the system to make it more user-friendly, modular, and robust. Here is what is coming up next:

Wiring Upgrade: Replacing and extending the physical multi-core cabling for distant sensor zones to expand active sensor coverage.

Simplified Client Experience (Planned): Currently, the mobile/app interface relies on sideloading an APK (app-release.apk) stored in LittleFS. In future updates, we plan to streamline this by introducing a more direct, web-first configuration method or progressive web app (PWA) integration, removing the need to manually patch or manage standalone APK files.

Advanced Automation Rules Engine: Expanding the dynamic rule structure to support complex boolean logic across multiple triggers.

📂 Documentation Structure

[Setup & Installation Guide](https://github.com/alinguuu/ESP32-SmartIrrigation/blob/main/SETUP.md)

[Security Policies & Hardening](https://github.com/alinguuu/ESP32-SmartIrrigation/blob/main/SECURITY.md)