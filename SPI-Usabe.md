# SPI Configuration
### Driver Configuration
As a first step you need to enable SPI Driver and configure them. You have to open microhalPortConfig_xxxxxx.h where xxxxxx depend on your target processor, ie. on stm32f3 targets it will be: microhalPortConfig_stm32f3xx.h
In configuration file you have to find SPI configurations sections and uncomment define for SPI that you need to use.<br>
Example:
```
#define MICROHAL_USE_SPI1_POLLING 
```
will enable SPI1 with diriver using Polling implementation. If you want to enable SPI2 with driver using Interrupt implementation you need tu enable:
```
#define MICROHAL_USE_SPI2_INTERRUPT
```

### Pin configuration
In most MCU you have connect your SPI device to pins by using some kind of IOMux. To do this you need to call:
```
stm32f3xx::IOManager::routeSPI<1, SCK, stm32f3xx::GPIO::PortA, 5>();
stm32f3xx::IOManager::routeSPI<1, MISO, stm32f3xx::GPIO::PortA, 6>();
stm32f3xx::IOManager::routeSPI<1, MOSI, stm32f3xx::IOPin::PortA, 7>();
```
This code is for stm32f3xx targets in other target you have to replace stm32f3xx with your target namespace is connect pins:
- SPI 1 SCK to PortA 5
- SPI 1 MISO to PortA 6
- SPI 1 MOSI to PortA 7

### SPI initialization
You have inform SPI driver about speed and mode that you want to use:
```
stm32f3xx::SPI::spi1.init(stm32f3xx::SPI::Mode1, stm32f3xx::SPI::Prescaler8);
stm32f3xx::SPI::spi1.enable();
```
For more information about SPI Modes you can look here: https://en.wikipedia.org/wiki/Serial_Peripheral_Interface?section=5#Mode_numbers