#  Tri-Node-BareMetal-Mesh

**A Heterogeneous, High-Performance Wi-Fi Mesh System for "Last Mile" Internet Distribution.**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Platform: ESP32](https://img.shields.io/badge/Platform-ESP32-red.svg)](https://www.espressif.com/en/products/socs/esp32)
[![Platform: PicoW](https://img.shields.io/badge/Platform-PicoW-blue.svg)](https://www.raspberrypi.com/products/raspberry-pi-pico-w/)

##  The Mission
To democratize internet access by turning a single mobile or fiber uplink into a managed, distributed community network. This project bypasses high-level abstractions (No Arduino/MicroPython) to achieve maximum throughput and deterministic behavior on low-cost silicon.

---

##  System Architecture

The network utilizes a **Headend/Repeater/Edge** topology across three hardware nodes:

### 1. The Gateway (ESP32 WROOM)
* **Role:** Edge Router & Billing Engine.
* **Implementation:** Developed using **ESP-IDF v5.1+**.
* **Core Logic:** Custom-configured `lwIP` stack with **NAPT (Network Address Port Translation)** enabled for hardware-accelerated Layer 3 routing.
* **Services:** DHCP Server, DNS Forwarder, and an embedded HTTP/JSON server for telemetry and user authentication (Captive Portal).

### 2. The Relay (Raspberry Pi Pico W #1)
* **Role:** Range Extender / Transparent Bridge.
* **Implementation:** **Pico SDK (C)**.
* **Core Logic:** Concurrent **STA + AP** mode. Utilizes the CYW43439 driver to relay traffic from the Gateway to the Edge.
* **Optimization:** Implements a **LwIP Raw PCB Filter** to drop non-essential traffic at the link layer, preserving limited SPI-bus bandwidth.

### 3. The Scout (Raspberry Pi Pico W #2)
* **Role:** Cognitive Spectrum Monitor.
* **Implementation:** **Pico SDK (C + PIO)**.
* **Core Logic:** Performs active background site surveys.
* **Intelligence:** SDR-inspired logic to detect 2.4GHz interference and coordinate "Channel Hops" across the entire mesh via UDP commands to the Gateway.

---

##  Engineering Highlights
* **Zero-Bloat C:** Strictly C and Assembly for minimal memory footprint and predictable timing.
* **Traffic Shaping:** Integrated **Token Bucket Filter** on the Gateway to prevent backhaul saturation by single users.
* **Asymmetric Multiprocessing:** Offloading networking tasks to the second core on both ESP32 and RP2040 to maintain UI responsiveness.
* **Spectrum Agility:** Dynamic channel management to mitigate congestion in dense residential environments.

---

##  Getting Started

### Prerequisites
* **VS Code** with the **ESP-IDF Extension**.
* **Pico SDK** installed and configured in your environment.
* **CMake** & **Ninja** build tools.

### Installation & Deployment

1. **Clone the Repository:**
   ```bash
   git clone --recursive [https://github.com/sincerelystepper/Tri-Node-BareMetal-Mesh.git](https://github.com/sincerelystepper/Tri-Node-BareMetal-Mesh.git)
