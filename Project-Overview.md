Welcome to the aeld-final-project wiki!
# Project Overview

## 1. Project Goals and Motivation
The goal of this project is to build a lightweight, custom Embedded Linux system for real-time environmental monitoring and threshold alerting. Using a custom Buildroot image, the system will collect temperature and humidity data (or simulated sensor data via daemon), log it locally, and expose a lightweight web/socket interface for remote monitoring.

### Architecture Diagram
+-------------------------------------------------------+
|                Target Hardware (RPi 4 / QEMU)         |
|                                                       |
|  +-----------------+      I2C/Sim     +------------+  |
|  | Sensor Daemon   | <--------------  | Sensor HW  |  |
|  | (C Application) |                  +------------+  |
|  +--------+--------+                                  |
|           | IPC / Socket                              |
|           v                                           |
|  +-----------------+      HTTP/TCP    +------------+  |
|  | Web/Socket Svr  | -------------->  | Remote     |  |
|  | & Alert Logger  |                  | Client PC  |  |
|  +-----------------+                  +------------+  |
|  |          Custom Buildroot Linux Image           |  |
+-------------------------------------------------------+

## 2. Target Build System
* **Buildroot** (Selected for its simplicity, fast build time, and straightforward package customization).

## 3. Hardware Platform
* **Raspberry Pi 4 Model B** (with **QEMU ARM64 virtual machine** as the primary development and fallback testing target, which is natively supported by the course base platform).

## 4. Open Source Projects / Packages
In addition to the base Buildroot packages used in previous assignments, this project intends to use:
* **libgpiod** (for hardware GPIO interaction): https://git.kernel.org/pub/scm/libs/libgpiod/libgpiod.git/
* **SQLite** or flat-file syslog (for lightweight local data logging): https://www.sqlite.org/index.html
*(Note: If relying strictly on standard POSIX C sockets and file I/O, no external third-party open-source packages outside the base Buildroot tree are required).*

## 5. Previous Assignment Content Used
* **AESD Socket Server (`aesdsocket`)**: We will reuse the socket communication and multithreading/daemon framework developed in previous assignments as the backbone for our data transmission server.
* **Base Buildroot Configuration**: Reusing the rootfs overlay and external tree structure (`base_external`) from previous assignments.

## 6. Previously Discussed Course Content Covered
* **System Daemons & Process Management**: Running the sensor polling and socket server as background Linux daemons started via init scripts (`S99...`).
* **POSIX Threads & Synchronization**: Using mutexes to safely share logged sensor data between the polling thread and the network socket thread.
* **Buildroot External Trees**: Adding custom packages (`Config.in` and `.mk` files) to compile our C application directly into the target root filesystem.

## 7. New Content Not Covered in the Course
* **I2C / Hardware Sensor Interfacing in Linux User-Space** (or Watchdog Timer integration): Interfacing with Linux `/dev/i2c-*` device nodes (or `/dev/watchdog` for system fault recovery) to ensure high reliability in an embedded environment.

## 8. Integration with Other Courses
* Not applicable. This project is implemented exclusively for this course.

## 9. Source Code Organization
* **Buildroot Implementation Repo**: Hosted in the main submission repository: https://github.com/ash-134/aeld-final-project
* **Application Source Code Repo**: All custom C application scripts and source code will be organized in https://github.com/ash-134/aeld-final-project
* **Additional Repositories**: 
  * GitHub Projects & Wiki Host Repository: https://github.com/ash-134/aesd-final-project
  * GitHub Projects Board: https://github.com/users/ash-134/projects/1

## 10. Team Members
* **Individual Project**: Implemented solely by **ash-134** (Role: Full-stack Embedded Engineer — Buildroot configuration, C daemon development, testing, and documentation).

## 11. Project Schedule Link
* Please refer to the **[Schedule Page](./Schedule)** for Sprint planning, GitHub Projects board link, and Sprint 1 issues.
## Student Video Demos
* **ash-134 Video Demo**: [ash-134 Final Project Video](./ash-134-Final-Project-Video)
