# Overview

This page provides an overview of **kodachi77** contribution to the AESD Final Project - HW-accelerated image recognition on Zybo Z7-20.

# Video Outline
See https://www.youtube.com/watch?v=olxvd2vO6KM

The video demonstrates:
* Project overview
* end-2-end demo of capturing an image and recognizing it using HW-accelerated overlay 
* Throughput and validation test

## Challenges
My most difficult challenge when implementing this project was implementing Vitis Development platform (custom HW) supporting SW and HW emulation as well as actual HW:
* Lack of board support in major tools and libraries (Vitis, FINN, PYNQ)
* Lack of documentation 
* U-boot issues
* DTG issues
* HW generation issues (Vivado, zocl)
* Functional version drift (2020-2021-2022)

## Lessons Learned

The most important topics I learned from this project were:

 * Creating Linux distributions featuring custom HW
 * Debugging U-Boot
 * Device Tree debugging
 * Interfacing with AXI4, IODMA, XRT, OpenCL
 * Creating extensible Vitis Platforms (SW simulation, HW simulation, HW)
