The usage is basically the same as a regular blackmagic.
The USB VID-PID are different, there are updated udev rules files to create the symbolic links.
- For GD32F303 and CH32V303 : 1D50:6030
- For RP2040 : 1D50:6050

If you use the udev rules, the links are `/dev/ttyBmpGdb2` for GD32/CH32 and `/dev/ttyBmpGdb3` for RP2040.

You can use the cortex debug VS plugin, the setup is the same as for the BMP (except for the CH32Vxx chips)

**IMPORTANT : For RP2040, slowdown the interface using mon ws 5 **

**The minimum gdb setup is (ARM):**

`mon ws 5`   # Needed if you are debugging a RP2040!

`target extended-remote /dev/ttyBmpGdb2  # Replace by your symlink`

`set confirm off`

`set mem inaccessible-by-default off`

`set remotetimeout 5000`

`mon swdp_scan `

`attach 1`

`load `

**For CH32Vxx:**

`target extended-remote /dev/ttyBmpGdb2  # Replace by your symlink`

`set confirm off`

`set mem inaccessible-by-default off`

`set remotetimeout 5000`

`mon rvswdp_scan `

`attach 1`

`load `


