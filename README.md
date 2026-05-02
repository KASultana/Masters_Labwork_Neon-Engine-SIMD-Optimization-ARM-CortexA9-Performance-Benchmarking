# Neon-Engine-SIMD-Optimization-ARM-CortexA9-Performance-Benchmarking

This repository contains the laboratory work and performance analysis for the course **CE515: Advanced Processor Architecture and SoC Design**, supervised by **Professor Nicolas Barbot**[cite: 3]. The project focuses on optimizing computational kernels using **ARM NEON SIMD** intrinsics on a **Xilinx Zynq 7000 SoC**[cite: 3].

## 📋 Overview
The project compares the execution efficiency of standard C implementations against optimized versions using the **NEON SIMD engine**[cite: 3]. By utilizing 64 and 128-bit registers, SIMD allows for parallel data processing, significantly boosting performance in data-heavy tasks[cite: 3].

---

## 🛠️ Hardware & Tools
*   **Board:** Zybo Z7 Development Board (Zynq-7000 SoC)[cite: 3].
*   **Processor:** Dual-core ARM Cortex-A9 MP Core[cite: 3].
*   **Software:** Xilinx Vitis / Vivado SDK (2019.2)[cite: 3].
*   **Programming:** Baremetal C and Linux-based application (Linaro Ubuntu)[cite: 3].

---

## 🚀 Implemented Kernels
The following functions were developed and benchmarked to evaluate the performance of the NEON engine[cite: 3]:

1.  **Timing Infrastructure:** Using the Zynq 7000 real-time timer (`xtime_l.h`) to measure cycle counts accurately[cite: 3].
2.  **Sum of Array:** Summing 2048 elements of 16-bit signed integers[cite: 3].
3.  **Matrix Multiplication:** 4x4 floating-point (32-bit) matrix multiplication[cite: 3].
4.  **Edge Detection:** Gradient magnitude calculation ($|G|=|E-W|+|N-S|$) for image processing[cite: 3].
5.  **Linux BMP Processing:** Applying edge detection on bitmap images in a Linux environment and profiling with `gprof`[cite: 3].

---

## 📊 Benchmarking & Results
Performance was analyzed by comparing the execution time (in processor cycles) for both C and NEON implementations across various compiler optimization levels (`-O1`, `-O2`, `-O3`)[cite: 3].

| Implementation | Description | Performance Gain |
| :--- | :--- | :--- |
| **Standard C** | Sequential processing on ARM core | Reference Base |
| **NEON SIMD** | Parallel processing using NEON intrinsics | Significant Speedup observed |

---

## 📂 Project Structure
*   `/src`: Contains source files (`main.c`, `neon.c`, `platform.c`)[cite: 3].
*   `/include`: Header files for platform and timing configuration[cite: 3].
*   `Makefile`: Automated build script using `arm-none-eabi-gcc`[cite: 3].
*   `docs`: Project report and reference slides[cite: 3].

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
This lab was completed as part of the CE515 course based on the curriculum by **Professor Nicolas Barbot**[cite: 3]. 
**Contributors:** Kazi Aklima Sultana and Maya Zaaroura[cite: 3].

## 📖 References
1.  NEON Programmer's Guide (ARM DEN0018A)[cite: 3].
2.  Cortex-A9 NEON Media Processing Engine Manual[cite: 3].
3.  ARM Architecture Reference Manual (ARMv7-A)[cite: 3].
