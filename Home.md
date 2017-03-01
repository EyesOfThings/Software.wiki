# Index
  
1. [Overview](https://github.com/EyesOfThings/Software/wiki#overview)  
1. [Myriad](https://github.com/EyesOfThings/Software/wiki#myriad)  
 
   1. [Libraries](https://github.com/EyesOfThings/Software/wiki#libraries)  
      - [OpenCV](https://github.com/EyesOfThings/Software/wiki#opencv)  
      - [libccv](https://github.com/EyesOfThings/Software/wiki#libccv)   
      - [Quirc](https://github.com/EyesOfThings/Software/wiki#quirc)   
      - [Crypto](https://github.com/EyesOfThings/Software/wiki#crypto)   
      - [SDCardIO](https://github.com/EyesOfThings/Software/wiki#sdcardio)  
      - [cblas](https://github.com/EyesOfThings/Software/wiki#cblas)  
      - [embUnit](https://github.com/EyesOfThings/Software/wiki#embunit)  
      - [libpng](https://github.com/EyesOfThings/Software/wiki#libpng)  
      - [zlib](https://github.com/EyesOfThings/Software/wiki#zlib)  
      - [Audio](https://github.com/EyesOfThings/Software/wiki#audio)  
      - [HistogramMatching](https://github.com/EyesOfThings/Software/wiki#histogrammatching)  
      - [timeFunctions](https://github.com/EyesOfThings/Software/wiki#timefunctions)  
      - [ElfLoader](https://github.com/EyesOfThings/Software/wiki#elfloader)  
      - [FlashIO](https://github.com/EyesOfThings/Software/wiki#flashio)  
      - [WifiFunctions](https://github.com/EyesOfThings/Software/wiki#wififunctions)  
      - [JsonParser](https://github.com/EyesOfThings/Software/wiki#jsonparser)  
  
   1. [Applications](https://github.com/EyesOfThings/Software/wiki#applications)  
      - [OpenCV Examples](https://github.com/EyesOfThings/Software/wiki#opencv-examples)   
      - [libccv Examples](https://github.com/EyesOfThings/Software/wiki#libccv-examples)  
      - [Quirc Examples](https://github.com/EyesOfThings/Software/wiki#quirc-examples)  
      - [sdcard Example](https://github.com/EyesOfThings/Software/wiki#sdcard-example)  
      - [audio Example](https://github.com/EyesOfThings/Software/wiki#audio-example)  
      - [HistogramMatching Example](https://github.com/EyesOfThings/Software/wiki#histogrammatching-example)  
      - [Controller Example](https://github.com/EyesOfThings/Software/wiki#controller-example)    
      - [WiFi Examples](https://github.com/EyesOfThings/Software/wiki#wifi-examples)  
      - [Pulga Control Application](https://github.com/EyesOfThings/Software/wiki#pulga-control-application)   
      - [MicroPython](https://github.com/EyesOfThings/Software/wiki#micropython)  
      - [MicroPython Examples](https://github.com/EyesOfThings/Software/wiki#micropython-examples)  
      - [JsonParser Example](https://github.com/EyesOfThings/Software/wiki#jsonparser-example)  
   
   1. [Unittests](https://github.com/EyesOfThings/Software/wiki#unittests)  
      - [crypto](https://github.com/EyesOfThings/Software/wiki#crypto-1)  
      - [sdcard](https://github.com/EyesOfThings/Software/wiki#sdcard)   
      - [HistogramMatching](https://github.com/EyesOfThings/Software/wiki#histogrammatching-1)  
      - [timeFunctions](https://github.com/EyesOfThings/Software/wiki#timefunctions-1)   
      - [flash](https://github.com/EyesOfThings/Software/wiki#flash)  
      - [flash rtems](https://github.com/EyesOfThings/Software/wiki#flash-rtems)  
      - [wifiFunctions unittests](https://github.com/EyesOfThings/Software/wiki#wififunctions-unittests)  
  
1. [Desktop](https://github.com/EyesOfThings/Software/wiki#desktop)  
   
   1. [Libraries](https://github.com/EyesOfThings/Software/wiki#libraries-1)  
      - [Paho](https://github.com/EyesOfThings/Software/wiki#paho)  
   
   1. [Applications](https://github.com/EyesOfThings/Software/wiki#applications-1)  
      - [EoT control mode java](https://github.com/EyesOfThings/Software/wiki#eot-control-mode-java)  
      - [EoT python desktop](https://github.com/EyesOfThings/Software/wiki#eot-python-desktop)   
  
   1. [Unittests](https://github.com/EyesOfThings/Software/wiki#unittests-1)  
      - [pulga](https://github.com/EyesOfThings/Software/wiki#pulga)  
  
1. [Documents](https://github.com/EyesOfThings/Software/wiki#documents)  
   
   1. [MQTT API](https://github.com/EyesOfThings/Software/wiki#mqtt-api)  
  
1. [Android](https://github.com/EyesOfThings/Software/wiki#android)  
  
   1. [Applications](https://github.com/EyesOfThings/Software/wiki#applications-2)  
      - [Control Application](https://github.com/EyesOfThings/Software/wiki#control-application)  
      - [Google Play Skeleton Application](https://github.com/EyesOfThings/Software/wiki#google-play-skeleton-application)  
  
# Overview  
  
Welcome to the software wiki of "Eyes of Things", an international project focused on building an open embedded computer vision platform. See more information about EoT in the [website](http://eyesofthings.eu/?page_id=228).  
  
After more than a year of development we are gradually migrating to this public repository. Expect more software in the upcoming weeks. We are doing likewise with the hardware boards.  
  
The repository is essentially organized according to platform. 'Myriad' is the platform used by EoT. There are also folders for Android and desktop platforms.  
  
Unless stated otherwise, this code is released under the MIT License.
  
We encourage you to contribute (e.g. new features, bug fixes, a great idea, etc.) to the project. All contributions are welcome and greatly appreciated!  
   
# Myriad 
## Libraries  
### OpenCV  
  
OpenCV is a widely-used computer vision library with thousands of functions. OpenCV 1.0 has been ported to the EoT board. Additionally, functionality has been added so that later OpenCV versions can be executed in an external server.  
    
[Read more](https://github.com/EyesOfThings/Software/wiki/OpenCV)  
  
### libccv  
  
libccv is a minimalist open-source computer vision library for embedded devices. It has been ported to the EoT board with some limitations.  
  
[Read more](https://github.com/EyesOfThings/Software/wiki/libccv)  
  
### Quirc  

Quirc is a library for extracting and decoding QR codes from images. It is fast enough to be used with real time video. 
  
[Read more](https://github.com/EyesOfThings/Software/wiki/Quirc)    
  
### Crypto  
  
Crypto is a library for file system encryption. It uses the symmetric key block cipher algorithm "Advanced Encryption Standard" (AES) with the Counter Mode (CTR) in order to provide data confidentiality. The cryptographic functionality is applied on the file system in the SD card (see [SDCardIO](https://github.com/EyesOfThings/Software/wiki#sdcardio)).  

It is used in:  
- OpenCV Examples
- libccv Examples  
   
### SDCardIO  
  
SDCardIO is a library for file system management. It is used to develop applications that interact with the SD card in the EoT board.  
  
[Read more](https://github.com/EyesOfThings/Software/wiki/SDCardIO)  
  
### cblas  
  
cblas is a combination of CBLAS and CLAPACK libraries ported to the Myriad 2 SoC.  
  
It is used in:  
- libccv     
  
[Read more on cblas/README.md](https://github.com/EyesOfThings/Software/blob/master/Platform%20Software/myriad/libs/leon/cblas/README.md)  
  
### embUnit  
  
Embedded Unit is unit testing framework for Embedded C System.  
  
It is used in:  
- crypto unittests  
- sdcard unittests  
  
[Read more on embUnit/readme_en.txt](https://github.com/EyesOfThings/Software/blob/master/Platform%20Software/myriad/libs/leon/embUnit/readme_en.txt)  
  
### libpng  
  
libpng is the official PNG reference library ported to the Myriad 2 SoC. It supports almost all PNG features, is extensible, and has been extensively tested for over 20 years.  
  
It is used in:  
- OpenCV   
- libccv  
- Quirc examples  
  
[Read more on libpng/README.md](https://github.com/EyesOfThings/Software/blob/master/Platform%20Software/myriad/libs/leon/libpng/README.md)  
  
### zlib  
  
zlib is a general purpose data compression library ported to the Myriad 2 SoC. All the code is thread safe.  The data format used by the zlib library is described by RFCs (Request for Comments) 1950 to 1952.  
  
It is used in:  
- OpenCV   
- libccv  
- libpng  
  
[Read more on zlib/README.md](https://github.com/EyesOfThings/Software/blob/master/Platform%20Software/myriad/libs/leon/zlib/README.md)  
  
### Audio  
  
Audio library provides functions for playing and recording audio in the Myriad 2.  
  
[Read more](https://github.com/EyesOfThings/Software/wiki/Audio)   

### HistogramMatching  
  
HistogramMatching library provides functions to:  
  
- Convert images into different colour spaces.
- Compute colour histograms.
- Compute histogram matching scores.  
  
[Read more](https://github.com/EyesOfThings/Software/wiki/HistogramMatching)  
  
### timeFunctions  
  
timeFunctions library provides common time functions.  
  
### ElfLoader  
  
ElfLoader library provides functionality to load ELF files from the flash into the memory (ELF files are the binary application files).
  
### FlashIO  
  
FlashIO library provides functions for read/write file access from/to the EoT Flash-EEPROM. It provides a minimal filesystem for the flash memory to manage the placement and retrieval of the individual applications (bootloader, control mode and user apps) in the EoT flash memory.  
  
### WifiFunctions  
  
WiFiFunctions library provides common wifi functions such as handling WLAN events, generating an Access Point or changing the operation mode of the device.  
  
[Read more](https://github.com/EyesOfThings/Software/wiki/WifiFunctions)  
  
### JsonParser  
  
JsonParser library provides structures for JSON parsing using only fixed-extent memory. This implementation is based on MircoJSON 1.3, which can be found unmodified [here](http://www.catb.org/esr/microjson/).  
  
## Applications  
### OpenCV Examples  
  
This application runs several examples using the OpenCV library. 
  
[See a demo video here](https://www.flickr.com/photos/132007111@N03/25812548386/in/album-72157663571622754/)  
  
[Read more](https://github.com/EyesOfThings/Software/wiki/OpenCV-Examples)  
  
### libccv Examples  

This application runs several examples using the libccv library.  
  
[Read more](https://github.com/EyesOfThings/Software/wiki/libccv-Examples)  
  
### Quirc Examples  

This application runs several examples using the Quirc library. 

[See a demo video here](https://www.flickr.com/photos/132007111@N03/25187556153/in/album-72157663571622754/)

[Read more](https://github.com/EyesOfThings/Software/wiki/Quirc-Examples)  
  
### sdcard Example  
  
This application runs an example using the SDCardIO library.    
  
### audio Example 
  
This application runs an example using the Audio library.  
    
### HistogramMatching Example  
  
This application runs an example using the HistogramMatching library. 
  
### Controller Example  
  
This application runs an example using the following libraries:  
- FlashIO  
- Crypto  
- SDCardIO  
  
### WiFi Examples  
 
This application runs several examples using the WiFi library. 
  
[Read more](https://github.com/EyesOfThings/Software/wiki/WiFi-Examples)  
  
### Pulga Control Application  
  
This application is the proposed tiny MQTT broker implementation for EoT devices.
  
[Read more](https://github.com/EyesOfThings/Software/wiki/Pulga-Control-Application)  
  
### MicroPython  
  
This application implements a MicroPython interpreter using the [MQTT_API](https://github.com/EyesOfThings/Software/blob/master/Platform%20Software/doc/MQTT_API.md) on myriad site.  
  
[Read more](https://github.com/EyesOfThings/Software/wiki/MicroPython)  
  
### MicroPython Examples  
  
This application runs several commands using MicroPython port for Myriad 2.  
  
[Read more](https://github.com/EyesOfThings/Software/blob/master/Platform%20Software/myriad/apps/microPython_test/Readme.md)  
  
### JsonParser Example  
  
This application runs an example using the JsonParser library.  
  
## Unittests  
### crypto  
  
This application runs several tests using the Crypto library.    
  
### sdcard  
  
This application runs several tests using the SDCardIO library.  
  
[Read more](https://github.com/EyesOfThings/Software/wiki/sdcard)  
  
### HistogramMatching  
  
This application runs several tests using the HistogramMatching library.  
  
### timeFunctions  
  
This application runs several tests using the timeFunctions library.  
   
### flash  
  
This application runs several tests using the FlashIO library.

### flash rtems  
  
This application runs several tests using the FlashIO library with RTEMS components.  
  
### wifiFunctions unittests   
  
This application runs several tests using the WiFiFunctions library.  
  
[Read more](https://github.com/EyesOfThings/Software/wiki/wifiFunctions-unittests)  
    
# Desktop  
## Libraries  
### Paho  
  
Paho Java Client is an MQTT client library written in Java for developing applications that runs on the Java Virtual Machine, JVM. Moreover, it can be used under Android through the Paho Android Service.  
  
[Read more](https://github.com/EyesOfThings/Software/wiki/Paho)  
  
## Applications  
### EoT control mode java  
  
This is an example application that connects and interacts with the EoT control mode (pulga_control_app). It provides a way to use the basic device access and configuration functionalities available in that mode. Communication is done through a specific API used via MQTT messages.  
  
[Read more](https://github.com/EyesOfThings/Software/wiki/EoT-control-mode-java)  
  
### EoT python desktop  
  
This application runs several examples using MicroPython application and EoT control mode java application.  
  
[Read more](https://github.com/EyesOfThings/Software/blob/master/Platform%20Software/desktop/apps/EoT_Python_Desktop/readme)  
  
## Unittests  
### pulga  
  
This application runs several tests using the Pulga Control Application.  
  
[Read more](https://github.com/EyesOfThings/Software/wiki/pulga)   
  
# Documents    
## MQTT API   
  
This document shows useful information about MQTT commands.  
  
[Read more](https://github.com/EyesOfThings/Software/blob/master/Platform%20Software/doc/MQTT_API.md)  
  
# Android  
## Applications  
### Control Application  
  
This is an example application that connects and interacts with the EoT control mode (pulga_control_app). It provides a way to use the basic device access and configuration functionalities available in that mode. Communication is done through a specific API used via MQTT messages.  
  
[Read more](https://github.com/EyesOfThings/Software/wiki/Control-Application)    
  
### Google Play Skeleton Application  
  
This is an example application that uploads a executable file to the Myriad 2. It uses Pulga.  
  
[Read more](https://github.com/EyesOfThings/Software/blob/master/Platform%20Software/android/apps/GooglePlaySkeletonApp/README.md)  
  
  
  
