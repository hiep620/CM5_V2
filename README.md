# CM5_V2 Carrier Board

Hardware design repository for a custom 4-layer carrier board built for the **Raspberry Pi Compute Module 5 (CM5)**, designed in **Altium Designer**.

## 📋 Overview

This project focuses on a compact, high-speed carrier board integrating essential peripheral interfaces, controlled impedance routing, and dedicated power management for embedded Linux and industrial applications.

* **EDA Tool:** Altium Designer
* **Project File:** `CM5.PrjPcb`
* **PCB File:** `PCB4.PcbDoc` (4-layer stackup)
* **Design Output:** BOM (`CM5.BomDoc`), OutJob (`CM5.OutJob`), Assembly & Schematic PDFs

---

## 🧩 Hardware Architecture & Schematics

The schematic design is organized into modular hierarchical sheets:

| Sheet | Description |
| :--- | :--- |
| `Power.SchDoc` | Discrete DC-DC power management and rail distribution |
| `Ethernet.SchDoc` | Gigabit Ethernet interface with ESD protection |
| `HDMI.SchDoc` | HDMI video output (high-speed differential pairs) |
| `MIPI.SchDoc` | MIPI CSI/DSI camera and display interfaces |
| `PCIe.SchDoc` | PCIe expansion interface (M.2 / high-speed lanes) |
| `USB.SchDoc` | USB data interface and Type-C / port protection |
| `Micro SD.SchDoc` | MicroSD card slot interface |
| `GPIO.SchDoc` | General-purpose I/O and expansion headers |

---

## ⚡ High-Speed Routing & Controlled Impedance

High-speed differential pairs and single-ended traces are routed with controlled impedance matching. Detailed calculations and screenshots are documented in the `Thông số trở kháng/` directory:

* **Differential Pairs:** `DIFF85`, `DIFF90`, `DIFF100`
* **Interfaces Covered:** PCIe, HDMI, Gigabit Ethernet, USB, MIPI CSI
* **Reference Document:** `Thông số trở kháng/Thông số trở kháng .docx`

---
## 🖼️ 3D PCB Preview
## 🖼️ 3D PCB Preview

| Top View | Bottom View |
| :---: | :---: |
| <img width="380" alt="Top" src="https://github.com/user-attachments/assets/bdc4e436-d7a5-4c86-916d-81b81b78ef0c" /> | <img width="380" alt="Bottom" src="https://github.com/user-attachments/assets/6c374322-d6ed-41f5-a1a6-34f627ccf5e0" /> |

## 📂 Repository Structure

```text
CM5_V2/
├── CM5.PrjPcb                 # Altium Designer project file
├── PCB4.PcbDoc                # 4-layer PCB layout
├── CM5.BomDoc                 # Bill of Materials
├── CM5.OutJob                 # Output Job configuration
├── *.SchDoc                   # Modular schematic sheets
├── Assembly CM5.pdf           # PCB assembly drawing
├── CM5.pdf                    # Full schematic PDF
├── Test.pdf                   # Additional test/review documentation
└── Thông số trở kháng/        # Controlled impedance calculations & images
