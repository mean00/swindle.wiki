# Welcome to the swindle wiki!
# Introduction
Swindle is a custom variant of the great [blackmagic probe](https://github.com/blackmagic-debug/blackmagic) project.

It is built on top of lnArduino and can run on  GD32Fxx, CH32V3xx, RP2040 and RP2350chips.

The main differences compared to the original BMP are :
- Build using cmake
- Front end written in Rust
- Can debug CortexM chips (only SWD, no jtag)
- Can debug CH32V3x RISCV chips (partial support for CH32v2x)
- Basic FreeRTOS support built-in
- Automatic RTT support
- Basic support for soft breakpoint (breakpoint in RAM). This is very useful for RP2040.

![swindle_pic](https://github.com/mean00/swindle/assets/8426909/89c733c6-8ac4-4458-ba40-5937fb6a50b4)


# Using
* [Install](./Installing)
* [Basic Usage](./Using(basic))
* [Connecting & updating](./Pinout-and-update)
* [Extra swindle](./extra) commands

# Building
* Building for [RP2040](./host_rp2040) 
* Building for [GD32F303](./host_gd32f303) 
* Building for [CH32V3x](./host_ch32vxx) 

