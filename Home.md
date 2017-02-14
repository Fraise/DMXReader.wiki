# DMX Reader

## Introduction

As Enttec does not provide an exemple to read DMX data from their DMX USB Pro, I created a base example to do so. This code is provided as is even though I will try to correct any bug that may appear.

## Use this program

This software as been tested and compiled using Visual Studio Enterprise 2015 but any other recent version of this IDE should be able to compile it.

To make it work, you need to first download the [USB driver](http://www.ftdichip.com/Drivers/CDM/CDM20828_Setup.exe) and install it. Then just compile and run this program.

## References

**Enttec** provides  examples and links to softwares that work with the DMX USB Pro and may be used to test it at this address : https://www.enttec.com/?main_menu=Products&pn=70304

The chip used to convert the DMX protocol to USB is manufactured by **FTDI** which provides the [USB driver](http://www.ftdichip.com/Drivers/CDM/CDM20828_Setup.exe). FTDI also provides a complete developer's guide for its chip (http://www.ftdichip.com/Support/Documents/ProgramGuides/D2XX_Programmer's_Guide(FT_000071).pdf) as well as drivers for multiples OSes (http://www.ftdichip.com/Drivers/D2XX.htm).