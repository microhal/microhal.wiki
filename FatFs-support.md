FatFs is a generic FAT/exFAT filesystem module for small embedded systems. 
Original library files and documentation can be found here: http://www.elm-chan.org/fsw/ff/00index_e.html

In microhal framework we added middle layer software that simplified integrating FatFs library into your project.<br>
We also prowided std library connector to FatFs so you can manipulate files by calling standard library functions ie.: fopen, fwrite or use C++ steams to write or read files.

### Example project that are using FatFs:
1. **\<microhal dir\>/demo projects/GPS SD Card logger** - it is small application to log GPS data into SD Card

### Main software sources that you have to include in your project:
* **\<microhal dir\>/third-party/FatFs/src** - FatFs library source code
* **\<microhal dir\>/components/FatFsConnector** - contain source code that connects FatFs library with microhal framework, contain SDDisk and RAMDisk source code
* **\<microhal dir\>/components/SDCard** - (optional) it is required only when you want to use SDCard as a storage.
* **ffconf.h** - this is configuration file for FatFs library you can find example ones in demo projects

### Configuration
There are two places when FatFs configuration take place:
1. **ffconf.h** - please consult FatFs original documentation for options inside this file
2. **microhalConfig.h** - in section  _FatFs module configuration_ you can adjust number of files opened simultaneously.

### Adding SD Card disk;

First you need to configure SPI interface to communicate with SDCard, in this example we will call it SDCardSPI, you also need to define pin that will control `SDCard` CS pin, let it be `SDCardCS`

in next step you need to create SDCard driver instance:
`Sd sdCard(SDCardSPI, SDCardCS);`<br>
after this we need to have SDCardDisk instance: `FatFs::SDCardDisk sdDisk(sdCard);`<br>
last step is to register disk into FatFs module: `FatFs::addDisk(sdDisk, "0");` where "0" is disk name it can be ie. "SD0" but this is configuration dependent (please lock into ffconf.h)
In the end code can look like:<br>
~~~~
    #include "sd.h" // for Sd
    #include "sdCardDisk.h" // for SDCardDisk
    #include "fatFsDisks.h" // for FatFs::addDisk
    #include "..." // ie. bsp.h for SDCardSPI, SDCardCS

    Sd sdCard(SDCardSPI, SDCardCS);
    FatFs::SDCardDisk sdDisk(sdCard);
    FatFs::addDisk(sdDisk, "0");
    ...
    // when you want to remove disk you have to call
    FatFs::removeDisk(sdDisk, "0");
~~~~



