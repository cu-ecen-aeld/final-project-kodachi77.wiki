# Overview

This project involves building a hardware-accelerated MNIST image recognition system on the Zybo Z7 board, 
which features the Zynq-7000 SoC - a versatile platform combining ARM Cortex-A9 processing with FPGA fabric. 
The project aims to leverage the embedded Linux environment on the ARM processor to handle software tasks, 
such as data handling and user interface, and offload computationally intensive operations, 
like the neural network's layers, to the FPGA for accelerated performance.

I am also going to synthesize hardware for some peripherals, for example MIPI CSI-2 bus,
HDMI output, AXI bus/interconnect, LED's, switches, etc.

By implementing the neural network model in the programmable logic, this project explores efficient data 
processing and hardware-software co-design, resulting in a responsive and optimized image recognition 
system capable of accurately identifying handwritten digits from the MNIST dataset in real-time.

My goal is to show that even such an outdated hardware platform as Zybo Z7 can still perform inference
in the microsecond range.

Additionally I plan to use relatively new version of Xilinx Vivado (2022.1), because most tutrials available online
feature older versions (2017.x - 2018.x) and are no longer relevant.

# Target Build System

Yocto with several custom layers as well as Python build scripts (Petalinux) will be used as a build system 
for the project.

# Hardware Platform

*TBD: Mention hardware platform you plan to use. Include additional detail about how you plan to support with your build platform, including links to relevant documentation, if not in the list of currently [Supported Hardware](https://github.com/cu-ecen-aeld/aesd-assignments/wiki/Supported-Hardware-Platforms).*

Hardware will be sourced by myself.

# Open Source Projects Used

*TBD: Mention any open source project content you intend to use with the project, beyond the base platform buildroot/yocto packages already used in assignments.*

# Previously Discussed Content

This project will utilize general knowledge of Linux (bot application and kernel level), understanding of Yocto build system as well as dynamic LKM support in order to create required hardware and software for the project.

None of the code from ECEA Embedded Linux Courses will be reused.

# New Content

*TBD: Mention the new content you plan to cover with your assignment, separating between items we've discussed in class already but not included in previous assignments and items we have not yet discussed in class.*

# Shared Material

I do not plan to reuse any coursework for completing this project.

# Source Code Organization

*TBD: Modify the content below:*

*Buildroot or Yocto Repository will be hosted at [TBD]*

*ApplicationX code will be hosted in in a repository at [TBD]*

*We request X additional repositories for application Y and Z.*

# Team project members:

 - kodachi77 - Scrum Master, Product Owner and Development Team

# Schedule Page

Project schedule can be found here: [here](Final-Project-Assignment-Schedule.md).