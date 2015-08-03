# Nucleo ST-Link firmware update
The Nucleo boards I received had an older ST-Link firmware which didn't work very well.
Follow the instructions on [this link](https://developer.mbed.org/teams/ST/wiki/Nucleo-Firmware) to update your board.

# Toolchain setup
A complete explanation can be found on [libmaple quickstart](http://leaflabs.com/docs/libmaple.html).  Here is a description of the steps to take:

    cd ~  
    git clone git://github.com/leaflabs/libmaple.git libmaple  
    git clone git://github.com/mbolivar/example-libmaple-project.git example-libmaple-project  
    cp example-libmaple-project/main.cpp libmaple/  
    sed -i 's/SerialUSB/Serial2/g' example-libmaple-project/real-main.cpp

The default arm-none-eabi toolchain from Fedora won't work.  You could install the Codesourcery toolchain as adviced by Maplelabs.  I'll continue working with the launchpad toolchain that I used for the STM32L053.  You'll have to pass the path as a parameter to the makefile.  

# Build and upload your first program
### Command line
Build your project:

    cd example-libmaple-project
    make BOARD=nucleo MEMORY_TARGET=jtag CROSS_COMPILE=~/Programs/gcc-arm-none-eabi-4_9-2015q1/bin/arm-none-eabi- LIB_MAPLE_HOME=~/libmaple

### QtCreator build settings
Copy the make arguments to the build arguments in QtCreator.  **For the build to work, you'll have to set LIB_MAPLE_HOME as absolute path.  So don't use ~/**  
[Screenshot of Build Settings](https://drive.google.com/open?id=0B5_mAlpV8IjvNHFUQXRKYnNNdTA)  


### Program the board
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
[Screenshot of Run Settings](https://drive.google.com/open?id=0B5_mAlpV8IjveDdES09GbzBKaEE)  