# Welcome to the swindle wiki!
# Introduction
Swindle is a custom port of the great blackmagic probe project.
It is built on top of lnArduino and can be built for GD32Fxx, CH32V3xx and RP2040 chip.
For GD32 and CH32VXX you need a model with 256 kB of flash and 48/64 kB of SRAM.
The main differences compared to the original BMP are :
- Build using cmake
- Gdb interface in rust
- Compatible with cortexM chips , only SWD
- Compatible with CH32V3x chips, both as debugger and debugee
- Basic FreeRTOS support

# Using
* [Install](./Installing)
* [Basic Usage](./Using(basic))
* [Connecting & updating](./Pinout-and-update)
* [Extra swindle](./extra) commands

# Building
* Building for [RP2040](./host_rp2040) 
* Building for [GD32F303](./host_gd32f303) 
* Building for [CH32V3x](./host_ch32vxx) 

