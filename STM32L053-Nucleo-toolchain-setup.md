# Installing toolchain
Compiling code didn't seem to work with the built-in Fedora gcc (4.9.2), so the [toolchain from Launchpad.net](https://launchpad.net/gcc-arm-embedded) was chosen instead.
Download it and extract it to a directory.

# Getting the libraries and an example project
* Register yourself to [mbed](https://developer.mbed.org/).
* Select your board
* Create an example project
* Export it to Gcc Make
* Open the makefile of that project and set the GCC_BIN variable to point to the directory of your toolchain.
* Run make ...  It should build without generating errors.

# Set up OpenOCD 0.9.0 (or later)
## Installation
Don't waste your time trying the STM32L053 with OpenOCD 0.8.0 or earlier versions.  This component is not yet supported in those versions.

Check your installation with:

    :~$ openocd -v
    Open On-Chip Debugger 0.9.0-rc1 (2015-05-18-19:18)
    Licensed under GNU GPL v2
    For bug reports, read
	http://openocd.org/doc/doxygen/bugs.html

This version is 0.9.0-rc1. If you have this version or a later one, then there's nothing to be done.
Otherwise you'll have to compile the package from source

1. Download the source code from [Sourceforge](http://sourceforge.net/projects/openocd/).
2. Install libusb1

    :~$ sudo yum install libusb1-devel  

3. Configure, build and install 

    :~$ ./configure --prefix=/usr --enable-maintainer-mode --enable-stlink  
    :~$ make  
    :~$ make install  

## Creating "plugdev" group and adding the current user

    :~$ groupadd --force --system plugdev   
    :~$ usermod --append -G plugdev $USERNAME  

Restart your system now to make all above changes take effect.

## Testing OpenOCD 
### Checking openOcd connection
1. Connect the STM32L053 to your computer.
2. Open a terminal and run the following command

    :~$ openocd -f interface/stlink-v2-1.cfg -f target/stm32l0.cfg  

The output should end with:

    Info : stm32l0.cpu: hardware has 4 breakpoints, 2 watchpoints  

If that is not the case, run the openocd command with debugging info enabled and see if you can find where it goes wrong.

    :~$ openocd -f interface/stlink-v2-1.cfg -f target/stm32l0.cfg -d  

### Checking with Telnet
If you get the above fixed, then open another terminal window and test the following commands.

     :~$ telnet localhost 4444  
     > poll  
     > init
     > reset halt  
     > flash probe 0  
     STM32L flash size is 64kb, base address is 0x8000000  
     flash 'stm32lx' found at 0x08000000  
     > exit  

### Check with gdb
Run the gdb version of your toolchain.  The following commands should work without errors occurring.

    :~$ arm-none-eabi-gdb  
    (gdb) target remote :3333  
    (gdb) mon reg  
    (gdb) info frame  
    (gdb) quit

# QtCreator setup
File -> New File or Project... -> Import Project -> Import Existing project
-> Fill in a project name
-> Browse to the directory where your sources are