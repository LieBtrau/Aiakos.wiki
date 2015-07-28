# Nucleo ST-Link firmware update
The Nucleo boards I received had an older ST-Link firmware which didn't work very well.
Follow the instructions on [this link](https://developer.mbed.org/teams/ST/wiki/Nucleo-Firmware) to update your board.

# Toolchain setup
A complete explanation can be found on [libmaple quickstart](http://leaflabs.com/docs/libmaple.html).  Here I'll describe what steps I have taken:

    cd ~  
    git clone git://github.com/leaflabs/libmaple.git libmaple  
    cd libmaple  
    cp examples/blinky.cpp main.cpp  

The default arm-none-eabi toolchain from Fedora won't work.  You could install the Codesourcery toolchain as adviced by Maplelabs.  I'll continue working with the launchpad toolchain that I used for the STM32L053.
Edit /support/make/build-rules.mk to make it point to the location where you installed the toolchain:  

    CROSS_COMPILE ?= /home/ctack/Programs/gcc-arm-none-eabi-4_9-2015q1/bin/arm-none-eabi-  

# Build and upload your first program
Build your project:

    make BOARD=nucleo MEMORY_TARGET=jtag    

The Nucleo board appears as a USB-stick in your PC.  You can upload your project to the Nucleo board by copying /build/nucleo.bin to the Nucleo "USB-stick".  I think it can't be made any more simple than this.

# Setting up your debug environment
You can follow the steps as decribed in [STM32L053 Nucleo toolchain setup](STM32L053 Nucleo toolchain setup).  Below only the differences with the SMT32L053 setup are described.  
You can test the openocd connection with:  

    openocd -f board/st_nucleo_f103rb.cfg  

The QtCreator BareMetal setup is different for this nucleo board.  Use "usr/share/openocd/scripts/board/st_nucleo_f103rb.cfg" instead of "/usr/share/openocd/scripts/board/stm32l0discovery.cfg"  
[Screenshot of bare metal plugin setup for STM32F103](https://drive.google.com/open?id=0B5_mAlpV8IjvSUlYdUlIZXFEVGs)  
[Screenshot of Devices Setup](https://drive.google.com/open?id=0B5_mAlpV8IjveGpldV83VTkzNnM)  
[Screenshot of Kit setup (top)](https://drive.google.com/open?id=0B5_mAlpV8IjvMDZ2UEN1MnJKZXM)  
[Screenshot of Kit setup (bot)](https://drive.google.com/open?id=0B5_mAlpV8IjvbTR6YzhMOUt3eFE)  
[Screenshot of Build Settings](https://drive.google.com/open?id=0B5_mAlpV8IjvU1lhRTVUUTlDcmM)  
[Screenshot of Run Settings](https://drive.google.com/open?id=0B5_mAlpV8IjveDdES09GbzBKaEE)  

[Libmaple language reference](http://leaflabs.com/docs/libmaple.html)