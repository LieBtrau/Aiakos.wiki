A complete explanation can be found on [libmaple quickstart](http://leaflabs.com/docs/libmaple.html).  Here I'll describe what steps I have taken

    cd ~  
    git clone git://github.com/leaflabs/libmaple.git libmaple  
    cd libmaple  
    cp examples/serial-echo.cpp main.cpp  
    export BOARD=nucleo  
    make  

Edit build-rules.mk to point it to the location where you installed the toolchain.  After all, the default Fedora arm-none-eabi toolchain doesn't work:

    CROSS_COMPILE ?= /home/ctack/Programs/gcc-arm-none-eabi-4_9-2015q1/bin/arm-none-eabi-  

[Libmaple language reference](http://leaflabs.com/docs/libmaple.html)