# Overview

This project involves building a hardware-accelerated image recognition system on the **Zybo-Z7** board, 
which features the Zynq-7000 SoC - a versatile platform combining ARM Cortex-A9 processing with FPGA fabric. 
The project aims to leverage the embedded Linux environment on the ARM processor to handle software tasks, 
such as data handling and user interface, and offload computationally intensive operations, 
like the neural network's layers, to the FPGA for accelerated performance.

I am also going to synthesize hardware for some peripherals, for example MIPI CSI-2 bus,
HDMI output, AXI bus/interconnect using Vivado-compatible IP's created by Digilent.

By implementing the neural network model in the programmable logic, this project explores efficient data 
processing and hardware-software co-design, resulting in a responsive and optimized image recognition 
system capable of accurately identifying handwritten digits from the MNIST dataset in real-time.

My goal is to show that even such an outdated hardware platform as Zybo-Z7 can still perform inference
at the rate of thousands images per second.

![Zybo Z7 with camera](images/zybo-z7-with-camera.png)

# Target Build System

**Petalinux** tools from AMD/Xilinx, that in essence is **Yocto** project with several custom layers and Python build scripts, will be used as a build system 
for the project.

More info on Petalinux can be found on [AMD website](https://www.amd.com/en/products/software/adaptive-socs-and-fpgas/embedded-software/petalinux-sdk.html)

Yocto will be configured to use Digilent-supplied modifications to Linux and U-Boot. 
See https://github.com/Digilent/linux-digilent and https://github.com/Digilent/u-boot-digilent.

# Hardware Platform

[Zybo Z7-20](https://digilent.com/reference/programmable-logic/zybo-z7/start) development board from Vivado will be used. The Zybo Z7-20 development board by Digilent is a versatile, low-cost platform designed for embedded processing and digital circuit development, especially well-suited for applications like image processing, digital signal processing, and embedded systems projects. Here’s an overview of the main hardware features:

| Feature                 | Details                                                    |
| ----------------------- | ---------------------------------------------------------- |
| SoC                     | Xilinx Zynq-7000 Z-7020                                    |
| ARM Processor           | Dual-core ARM Cortex-A9 (667MHz)                           |
| FPGA Logic Slices       | 13.3k                                                      |
| 6-input LUTs            | 53.2k                                                      |
| RAM                     | 512 MB DDR3L                                               |
| Flash                   | 16 MB Quad-SPI                                             |
| Display Interfaces      | HDMI In/Out                                                |
| Audio                   | 3.5 mm Audio Jack with I2S codec                           |
| Networking              | 10/100 Ethernet                                            |
| USB                     | USB OTG                                                    |
| GPIO and Expansion      | 4 Pmod Ports, Arduino/ChipKIT header, MIPI CSI-2 interface |
| LEDs, Buttons, Switches | 4 LEDs, 4 Buttons, 4 Switches                              |
| Debugging               | USB-JTAG, USB-UART                                         |

[Digilent Pcam 5C](https://digilent.com/shop/pcam-5c-5-mp-fixed-focus-color-camera-module/) designed around the Omnivision OV5640 5 megapixel (MP) color image sensor or USB camera can be used for capturing images for further processing. 

Hardware will be sourced by myself.

# Project Goal and Motivation

Our custom system architecture is presented below:

![System Diagram](images/system-diagram.svg)

Colored boxes will be developed by me. This includes:

* NN Hardware acceleration IP
* Python application to perform inference
* Nice to have: native application that uses either XRT or OpenCL to run inference.

You can visualize project flow as follows:

![Project Flow](images/project-flow.svg)

# Open Source Projects Used

For this project several open-source projects will be used:

1. **FINN** - Fast, Scalable Quantized Neural Network Inference on FPGAs - https://github.com/Xilinx/finn. I will be using my own fork of this project since it doesn't support Zybo-Z7 board I will be using
2. **Vivado Library** - Contains IP cores and interface definitions compatible with Xilinx Vivado IP Catalog - https://github.com/digilent/vivado-library. This project is also forked by me to fix synthesis errors and make it Vivado 2022 compatible.
3. **PyTorch** (see https://pytorch.org/) will be used for Neural network training.
4. **Brevitas** - PyTorch library for neural network quantization - https://github.com/Xilinx/brevitas
5. PYNQ Zybo Z7-20 - Guide to build PYNQ-compatible image for Zybo Z7-20 - https://github.com/gabrielpgagne/pynq-zybo-z720

# Previously Discussed Content

This project is going to bring together Deep Learning, hardware acceleration and Linux support.

Apart from common knowledge of main neural network architectures for image recognition (FC, variations of CNN, DNN etc) we will use neural network quantization and binarization in order to create effective hardware implementations of our accelerator.

In order to create required hardware and software for the project this project will utilize:

* general knowledge of Linux (both application and kernel level)
* understanding of Petalinux/Yocto build system (adding layers, applying patches)
* creating/debugging device trees
* debugging u-boot issues
* using IODMA driver for interacting with our neural network.

None of the code from ECEA Embedded Linux Courses will be reused.

# New Content

This project will require:

* defining at least 2 hardware configurations (platforms with different peripherals). Two platforms are will be used as follows:
  * "Full" platform - runs on actual hardware
  * "Vitis" - allows software and hardware emulation
* creating embedded Linux distributions that support these platforms
* creating user-space application interacting with IODMA driver which in turn communicates with our hardware implementation of neural network and performs inference and throughput tests
* **Nice to have** Use MIPI CSI-2 5Mp camera to capture images for inference
* Otherwise we will capture images using USB camera.

# Shared Material

I do not plan to reuse any coursework for completing this project.

# Source Code Organization

HW/Yocto/Petalinux Repository containing "full" platform is hosted at https://github.com/kodachi77/zybo-z7-petalinux

HW/Yocto/Petalinux Repository containing Vitis development platform is at https://github.com/kodachi77/zybo-z7-vitis

MNIST training code, BNN Network creation code is hosted in a repository at https://github.com/kodachi77/zybo-z7-mnist

Fork of FINN project is located at https://github.com/kodachi77/finn

Vivado IP VHDL library will be located at https://github.com/kodachi77/vivado-library

# Team project members:

 - **kodachi77** - Scrum Master, Product Owner and Development Team

# Schedule Page

Project schedule can be found here: [here](Final-Project-Assignment-Schedule).