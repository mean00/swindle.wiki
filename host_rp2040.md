# Using a RP2040 to debug

It is strongly suggested to use a Pico Zero, it is ridiculously small and you 'll have a pulsing led for free.

# Building
This is a minimalistic port for RP2040, it works just fine.
You'll need 
* a recent ARM-Clang (see [https://github.com/ARM-software/LLVM-embedded-toolchain-for-Arm](LLVM-embedded-toolchain-for-Arm)
* rust nightly + arm toolchain
* The [https://github.com/raspberrypi/pico-sdk](pico-sdk)
* You'll need to apply a small usb patch on the pico sdk ( lnArduino/mcus/arm_rp2040/tinyUsb/sdk.patch , else it will crash on usb)
* Edit build_default.make , just leave USE_CLANG=True, USE_RP2040=True
* make build && cd build && cmake .. && make -j 4, you 'll end up with a .uf2

# Pinout

* SWDIO  : GPIO12
* SWDCLK : GPIO13
* RESET  : GPIO11
* Uart   : GPIO4 (Tx), GPIO5 (RX)

# Rebooting to fw update
you can use a fake dfu command to reboot to mass storage mode

`sudo  dfu-util -d 1d50:6050,1d50:6031  -s 0x08002000:leave `

