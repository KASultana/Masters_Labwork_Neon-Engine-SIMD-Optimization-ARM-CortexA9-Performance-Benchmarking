# Neon-Engine-SIMD-Optimization-ARM-CortexA9-Performance-Benchmarking

This repository contains the laboratory work and performance analysis for the course **CE515: Advanced Processor Architecture and SoC Design**, supervised by **Dr. Nicolas Barbot (Associate Professor, Grenoble INP - Esisar, UGA, Valence, France**. The project focuses on optimizing computational kernels using **ARM NEON SIMD** intrinsics on a **Xilinx Zynq 7000 SoC**.

## 📋 Overview
The project compares the execution efficiency of standard C implementations against optimized versions using the **NEON SIMD engine**. By utilizing 64 and 128-bit registers, SIMD allows for parallel data processing, significantly boosting performance in data-heavy tasks.

---

## 🛠️ Hardware & Tools
*   **Board:** Zybo Z7 Development Board (Zynq-7000 SoC).
*   **Processor:** Dual-core ARM Cortex-A9 MP Core.
*   **Software:** Xilinx Vitis / Vivado SDK (2019.2).
*   **Programming:** Baremetal C and Linux-based application (Linaro Ubuntu).

---

## 🚀 Implemented Kernels
The following functions were developed and benchmarked to evaluate the performance of the NEON engine:

1.  **Timing Infrastructure:** Using the Zynq 7000 real-time timer (`xtime_l.h`) to measure cycle counts accurately.
2.  **Sum of Array:** Summing 2048 elements of 16-bit signed integers.
3.  **Matrix Multiplication:** 4x4 floating-point (32-bit) matrix multiplication.
4.  **Edge Detection:** Gradient magnitude calculation ($|G|=|E-W|+|N-S|$) for image processing.
5.  **Linux BMP Processing:** Applying edge detection on bitmap images in a Linux environment and profiling with `gprof`.

---

## 📊 Benchmarking & Results
Performance was analyzed by comparing the execution time (in processor cycles) for both C and NEON implementations across various compiler optimization levels (`-O1`, `-O2`, `-O3`).

| Implementation | Description | Performance Gain |
| :--- | :--- | :--- |
| **Standard C** | Sequential processing on ARM core | Reference Base |
| **NEON SIMD** | Parallel processing using NEON intrinsics | Significant Speedup observed |

---

## 📂 Project Structure
*   `/src`: Contains source files (`main.c`, `neon.c`, `platform.c`).
*   `/include`: Header files for platform and timing configuration.
*   `Makefile`: Automated build script using `arm-none-eabi-gcc`.
*   `docs`: Project report and reference slides.

---

## 💻 How to Build
1.  **Environment:** Set up Xilinx tools:
    ```bash
    C:\Xilinx\Vitis\2019.2\settings64.bat
    ```
2.  **Compile:** Use the provided Makefile:
    ```bash
    make
    ```
3.  **Run:** Load the `main.elf` onto the board via `xsct`:
    ```tcl
    connect -host 127.0.0.1 -port 3121
    targets 2
    dow main.elf
    con
    ```

---

## 🎓 Acknowledgements
This lab was completed as part of the CE515 course based on the curriculum by **Professor Nicolas Barbot**. 
**Contributors:** Kazi Aklima Sultana and Maya Zaaroura.
## 📖 References
1.  NEON Programmer's Guide (ARM DEN0018A).
2.  Cortex-A9 NEON Media Processing Engine Manual.
3.  ARM Architecture Reference Manual (ARMv7-A).
