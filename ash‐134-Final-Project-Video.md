# ash-134 Final Project Video & Outline

## Video Link
* **Demo Video Link**: [https://youtu.be/cAyyWMu5xUg](https://youtu.be/cAyyWMu5xUg)

---

## Video Outline
1. **Project Introduction & Architecture Overview (0:00 - 0:45)**
   - High-level overview of the environmental monitoring daemon and target runtime environment.
   - Core architecture: User-space C daemon, logging engine, and alerting triggers.

2. **Build System & Source Code Walkthrough (0:45 - 1:30)**
   - Walkthrough of repository layout (`server/` directory, Makefile).
   - Clean compilation verification using `make`.

3. **Live Demonstration (1:30 - 3:00)**
   - Binary execution: running `sensor-daemon` in the Linux environment.
   - Live telemetry output: temperature and humidity reading parsing.
   - Log file persistence verification (`/tmp/sensor_data.log`).
   - Threshold alert verification when simulated temperature exceeds 30.0°C.

4. **Challenges Faced (3:00 - 4:00)**
   - **Signal Handling & Resource Cleanup**: Ensuring that the daemon gracefully flushes file streams and closes system log handlers upon receiving `SIGINT` or `SIGTERM`.
   - **Cross-Platform Build Structure**: Structuring recursive Makefiles to ensure clean builds across standard development containers and target embedded rootfs trees.

5. **Lessons Learned (4:00 - 4:45)**
   - Practical experience in structuring user-space Linux background services (daemons).
   - Deeper understanding of logging pipelines and error recovery in embedded Linux applications.