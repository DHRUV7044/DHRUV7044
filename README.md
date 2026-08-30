# Dhruv Shingala

Electronics & VLSI Engineering student passionate about digital design, hardware description languages (Verilog/VHDL), physical layout design flow, TCAD semiconductor process simulations, and low-level embedded systems programming.

---

## 🛠️ Technical Skill Set

- **Hardware Description & Digital Design**: Verilog RTL, VHDL, Custom Instruction Set Architectures (ISA), CPU datapath & control logic design.
- **VLSI CAD Flow**: Schematic capture, custom layout design, physical verification (DRC, LVS) using Assura & PVS, and parasitic RC extraction (QRC) via Cadence Virtuoso.
- **Semiconductor Process Simulation**: 3D process integrations, photolithography mask layouts, STI (Shallow Trench Isolation) fabrication modeling via Coventor SEMulator3D.
- **Embedded & IoT Engineering**: C/C++ programming, ESP32/Arduino microcontrollers, sensor integration (ultrasonic HC-SR04/JSN-SR04M, IR reflectance sensors), H-Bridge motor drivers (TB6612FNG), PID control loops.
- **Systems & Automation**: Event-driven C programming (Linux Netlink sockets, `poll()` interface), terminal shell scripts, CLI tool execution wrappers, terminal automation via Python `pexpect`, CI/CD build scripts.
- **Software & Frontend Development**: Python, Kotlin (Android MVVM + Retrofit), Vanilla HTML/CSS/JS, GNOME Shell extension development.

---

## 💻 Projects Portfolio

### 1. Digital Logic & Processor Architecture

*   **[CUSTOM-CPU](https://github.com/DHRUV7044/CUSTOM-CPU)**: A custom-designed 16-bit processor architecture modeled in the **Digital** logic simulator. Features modular ALU modules (Adder, Comparator, Multiplier, Divider, Shifter, Logic Core), Register File (`REG V1`), Instruction/Data memory addressing, and custom Instruction Set Architecture (ISA).
*   **[CUSTOM_CPU_KBD_V1](https://github.com/DHRUV7044/CUSTOM_CPU_KBD_V1)**: Collaborative custom 16-bit processor logic design. Served as technical mentor, coordinating datapath buses and supervising the integration of modular sub-circuits (ALU, Program Counter, register file).
*   **[Shingala-Dhruv.-U24EV057](https://github.com/DHRUV7044/Shingala-Dhruv.-U24EV057)**: A collection of Verilog RTL assignments including combinational circuits (Array/Booth multipliers, encoders, decoders, multiplexers) and sequential machines (universal shift registers, barrel shifters, sequence detectors, traffic light controller FSMs, elevator controllers, 16x16 register files, LUT RAM arrays) simulated with `iverilog` + `gtkwave`.
*   **[hdl_cao](https://github.com/DHRUV7044/hdl_cao)**: VHDL implementation of arithmetic units (Carry Save Adders, Ripple Carry Adders, Half/Full adders, 7x9 array multipliers) simulated in Xilinx Vivado environments.
*   **[CAO_lab](https://github.com/DHRUV7044/CAO_lab)**: Xilinx Vivado projects containing VHDL source and testbench files for basic adder logic.

### 2. VLSI Physical Design & Process Engineering

*   **[VD_lab](https://github.com/DHRUV7044/VD_lab)**: Complete Cadence Virtuoso IC design workflow. Catalogs schematic entry, layout matching design rules, physical verification (DRC & LVS via Assura/PVS), and parasitic extraction using Quantus QRC comparing post-layout RC parasitics vs. ideal schematic waveforms.
*   **[Sit-lab](https://github.com/DHRUV7044/Sit-lab)**: Semiconductor fabrication process simulation using Coventor SEMulator3D. Details STI (Shallow Trench Isolation) process recipes (VPROC) and mask layers (CAT), alongside planar CMOS process integration flows.

### 3. Embedded Systems & IoT

*   **[water_level_data_feTCH](https://github.com/DHRUV7044/water_level_data_feTCH)**: Wireless IoT water level monitoring system. Includes ESP32 firmware reading ultrasonic sensors (HC-SR04/JSN-SR04M) and serving live JSON data over Wi-Fi, paired with an Android TV overlay application written in Kotlin (MVVM, Retrofit, overlay services) showing horizontal bars over TV screens.
*   **[laptop_ssh_checker](https://github.com/DHRUV7044/laptop_ssh_checker)** & **[ssh_monitor](https://github.com/DHRUV7044/ssh_monitor)**: C-based Linux daemon using Netlink routing sockets for event-driven network interface changes, UDP socket connect query for local IP routing, and automatic git commits publishing status to a static client-side dashboard hosted on GitHub Pages.
*   **[cadence-monitor-agent](https://github.com/DHRUV7044/cadence-monitor-agent)** & **[cadence-monitor](https://github.com/DHRUV7044/cadence-monitor)**: Python licensing checking script automating server console menu logins via `pexpect` to check Virtuoso instance logs, paired with an HTML/JS dashboard displaying SVNIT VLSI laboratory license states.
*   **[LINE-FOLLOWER](https://github.com/DHRUV7044/LINE-FOLLOWER)**: Team robotic project. Responsible for hardware schematic design, power routing, and sensor placement mapping for an Arduino-based autonomous robot utilizing 5x IR sensors, H-Bridge drivers, and a PID control loop.

### 4. Utilities & Developer Tools

*   **[dhruv-tool-set](https://github.com/DHRUV7044/dhruv-tool-set)**: A terminal-based command-line menu launcher written in Python, designed to organize execution paths for compiler scripts (GCC, ESP-IDF), logic analyzers (PulseView/Sigrok), terminal emulators, and IDEs.
*   **[BuildPilot](https://github.com/DHRUV7044/BuildPilot)**: Python-based build automation tool for .NET MAUI / Android / desktop compilation, managing backups rotations and GitHub Release deployments.
*   **[nettrack](https://github.com/DHRUV7044/nettrack)**: Customizable GNOME Shell 46 panel extension displaying real-time upload/download speeds, memory usage, CPU status, and system metrics.
*   **[vd_file_generator](https://github.com/DHRUV7044/vd_file_generator)**: Web report editor with LaTeX equation support (MathJax), editable observation grid tables, base64 image drag-drop encoding, and print stylesheet optimization to generate structured VLSI lab records.
*   **[machine-communication-test](https://github.com/DHRUV7044/machine-communication-test)**: Web dashboard communication experiment using Vercel serverless function backend (`api/messages.js`) to read and write database payloads directly to a GitHub JSON repository storage.

---

## 🌐 Web Dashboards & Hub

*   **[Central Landing Hub](https://DHRUV7044.github.io/)**: Gateway routing to the Portfolio, Cadence Status Monitor, SSH Monitor, and Machine Communication Tester.
*   **[Personal Portfolio Page](https://DHRUV7044.github.io/Portfolio/)**: Showcase of projects and skills in a responsive, glassmorphic layout.

---

## 📬 Contact Information

- **LinkedIn**: [Dhruv Shingala](https://linkedin.com/in/Dhruv%20shingala)
- **Instagram**: [@dhruv.m.shingala](https://instagram.com/dhruv.m.shingala)
- **Email**: [dhruve.shingala@gmail.com](mailto:dhruve.shingala@gmail.com)
