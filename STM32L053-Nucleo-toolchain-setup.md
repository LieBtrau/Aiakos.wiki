# Installing toolchain
Compiling code didn't seem to work with the built-in Fedora gcc (4.9.2), so the [toolchain from Launchpad.net](https://launchpad.net/gcc-arm-embedded) was chosen instead.  From the website you can download pre-compiled libraries (32bit) for Linux or other OS's.

# Arm-none-eabi-gdb
This one is needed for debugging.  In Fedora it's installed by default, in Ubuntu you have to type:  

    sudo apt-get install gdb-arm-none-eabi

# Getting the libraries and an example project
* Register yourself to [mbed](https://developer.mbed.org/).
* Select your board
* Create an example project
* Export it to Gcc Make
* Open the makefile of that project and set the GCC_BIN variable to point to the /bin-directory of your toolchain.
* Run make ...  It should build without generating errors.  

By exporting to GCC, mbed has been so kind to pre-compile their SDK.  If you want to see the source files of the mbed library, you'll have to clone the [mbed-SDK](https://github.com/mbedmicro/mbed) and setup the build system yourself.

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
On Fedora:  

    :~$ sudo yum install libusb1-devel  

On Ubuntu:

    sudo apt-get install libusb-1.0-0-dev  

3. Configure, build and install 

    :~$ ./configure --prefix=/usr --enable-maintainer-mode --enable-stlink  
    :~$ make  
    :~$ sudo make install  

4. Check if the installation succeeded

    openocd -v  

## Creating "plugdev" group and adding the current user
In Ubuntu this step is not needed.  

    :~$ groupadd --force --system plugdev   
    :~$ usermod --append -G plugdev $USERNAME  

Restart your system now to make all above changes take effect.

## Testing OpenOCD 
### Checking openOcd connection
1. Connect the STM32L053 to your computer.
2. Open a terminal and run the following command

    :~$ openocd -f board/stm32l0discovery.cfg  

The output should show some messages starting with "Info :"  
If that is not the case, run the openocd command with debugging info enabled and see if you can find where it goes wrong.

    :~$ openocd -f interface/stlink-v2-1.cfg -f target/stm32l0.cfg -d  

### Checking with Telnet
If you get the above fixed, while openocd is running, open another terminal window and test the following commands.

     :~$ telnet localhost 4444  
     > poll  
     > init
     > reset halt  
     > flash probe 0  
     STM32L flash size is 64kb, base address is 0x8000000  
     flash 'stm32lx' found at 0x08000000  
     > exit  

### Check with gdb
While openocd is running, run the gdb version of your toolchain or the one from Fedora in another terminal window.  The following commands should work without generating errors.

    :~$ arm-none-eabi-gdb  
    (gdb) target remote :3333  
    (gdb) mon reg  
    (gdb) info frame  
    (gdb) quit

# QtCreator setup
You need at least QtCreator 3.4.0

## Creating a project
* File -> New File or Project... -> Import Project -> Import Existing project
* -> Project Name: Fill in a self-chosen project name
* -> Location: Browse to the folder where the project (e.g. some C sources and a makefile) reside
* The next steps in this process are self-explanatory.

## Enabling the BareMetal plugin
Help -> About Plugins... -> Device Support -> BareMetal  
This is a plugin developed by Tim Sander.  If you want to see that guy in action, watch the [FOSDEM video](http://video.fosdem.org/2015/devroom-embedded/uc_qtcreator.mp4).

## Creating a Kit
### Compiler setup
I don't think this is really necessary, as the compiler path has been defined in the makefile.  
Tools -> Options -> Build&Run -> Compilers -> Add -> GCC  
We use the compiler from the launchpad toolchain, not the one from Fedora.  
[Screenshot of setting up the compiler](https://drive.google.com/open?id=0B5_mAlpV8IjvbmQ0S0lWSmJGcWM&authuser=0)
  
### Debugger setup
Tools -> Options -> Build&Run -> Debuggers -> Add  
Pay attention here, this is the **gdb from Fedora, not the one from the launchpad toolchain**.  The launchpad toolchain is built in 32bit mode, the gdb of that toolchain want to use 32bit Python.  As we're running on a Fedora 64bit machine, this doesn't work (in a straightforward) way.  
[Screenshot of "debugger" setup](https://drive.google.com/open?id=0B5_mAlpV8IjvOFVKV3B0ampLWWs&authuser=0)
 
### BareMetal setup
Tools -> Options -> BareMetal -> Add -> OpenOCD  
The configuration file is the one that you would use in the "-f" argument of OpenOCD.  For the STM32L053 Nucleo, "/usr/share/openocd/scripts/board/stm32l0discovery.cfg" can be used.  
[Screenshot of "BareMetal" setup](https://drive.google.com/open?id=0B5_mAlpV8IjvS1lVMmEybkdIMXc)

### Devices setup
Tools -> Options -> Devices -> Add -> Bare Metal Device -> Start Wizard -> GDB server provider: Nucleo_STM32L053    
[Screenshot of "Devices"-setup](https://drive.google.com/open?id=0B5_mAlpV8IjvSkV5eTNJUzRSeVU)

### Kit setup
Tools -> Options -> Build&Run -> Kits -> Add  
This step ties all of the above steps together  
[Screenshot of "Kit"-setup](https://drive.google.com/open?id=0B5_mAlpV8IjvY3BmdDB0V3p3ak0&authuser=0)

### Attaching the kit to your project
Press Ctrl+5 -> Add Kit (or change the current Kit by clicking on the current kit)

#### Build settings
[Build settings, top of window](https://drive.google.com/open?id=0B5_mAlpV8IjvSVRFX1M4emZhYU0&authuser=0)  
[Build settings: bottom of window](https://drive.google.com/open?id=0B5_mAlpV8IjvaTRqTzRwd3NlVnM&authuser=0)  

#### Run settings
[Run settings: top of window](https://drive.google.com/open?id=0B5_mAlpV8IjvTk5rTjFLZmpUdVE&authuser=0)  
[Run settings: bottom of window](https://drive.google.com/open?id=0B5_mAlpV8IjvYkowcmZQblh2bm8&authuser=0)  

# Libraries
1. [mbed](https://developer.mbed.org/): code supported also for MCUs of other vendors: examples, GCC support, easiest to use
2. [STM32CubeL0](http://www.st.com/web/en/catalog/tools/PF260508): Official code from ST: examples (also FreeRTOS), no GCC support
3. [STM32SnippetsL0](http://www.st.com/web/en/catalog/tools/PF260788): Example Code snippets covering STM32 L0 serie
4. [LibOpenCM3](http://libopencm3.org/wiki/Main_Page): open source project: no examples, no support