The usage is similar to the blackmagic probe.

i.e. for arm
`mon swdp_scan`
`attach 1`

for ch32v3xx
`mon rvswdp_scan`
`attach 1`

There are some  extra commands available :
* mon frequency XXXk : set the debug link speed. Dont go over 1000k to debug a CH32V3!!
* mon version : display version
* mon reset : reset the target 
* mon voltage : display the reset pin voltage
* mon fos M0| M3 |  : activate freertos support
* mon rtt auto : activate and enable automatic configuration
* mon redirect 1 : redirect internal logs to the log channel

# example vscode/cortexm-debug configuration (Arm)
```{```
              ```"name": "Arm-attach",```
              ```"cwd": "${workspaceFolder}",```
              ```"executable": "build/demo.elf",```
              ```"request": "attach",```
              ```"type": "cortex-debug",```
              ```"runToEntryPoint": "main",```
              ```"servertype": "bmp",```
              ```"interface": "swd",` ``
              ```"BMPGDBSerialPort" : "/dev/ttySwindleGdb3", // ttySwindleGdb4 for RP2040/RP2350``
              ```"runToMain": true,```
          ```},```
