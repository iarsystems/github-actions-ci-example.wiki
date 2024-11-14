## Introduction
The IAR C-SPY Command Line Utility (`CSpyBat`) is commonly used for non-interactive tests and such in continuous integration.

Alternatively, `CSpyBat` can also be used for flashing the target device without initiating the debug session.


## Applies to 
- IAR Build Tools for Arm version 9.50.1 or later.


## Description
The IAR C-SPY Command Line utility offers an special option that can be used for flashing the target device without entering a debug session:

| Option | Description |
|--------|-------------|
| `--download_only` | Downloads a code image without starting a debug session afterwards. |


## Example

In the example below, the IAR [I-jet](http://iar.com/ijet) is used for performing a step in which a ST [STM32F407VG](https://www.st.com/en/microcontrollers-microprocessors/stm32f407vg.html) target device is flashed with the `project.out` program:
```yaml
      - name: Flash the target
        run: |
             /opt/iarsystems/bxarm/common/bin/CSpyBat \
               /opt/iarsystems/bxarm/arm/bin/libarmPROC.so \
               /opt/iarsystems/bxarm/arm/bin/libarmJET.so \
               --plugin=/opt/iarsystems/bxarm/arm/bin/libarmLibsupportUniversal.so \
               --flash_loader=/opt/iarsystems/bxarm/arm/config/flashloader/ST/FlashSTM32F4xxx.board \
               --debug_file=project/EWARM/Debug/Exe/project.out \
               --download_only \
               --backend \
                 --cpu=cortex-m4 \
                 --fpu=vfpv4_sp \
                 --device=STM32F407VG \
                 --jet_power_from_probe=switch_off \
                 --drv_interface=SWD
```
