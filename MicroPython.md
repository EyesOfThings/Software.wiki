# Index  
  
1. [Introduction](https://github.com/EyesOfThings/Software/wiki/MicroPython#introduction)  
1. [Dependencies](https://github.com/EyesOfThings/Software/wiki/MicroPython#dependencies)  
1. [Demo videos](https://github.com/EyesOfThings/Software/wiki/MicroPython#demo-videos)  
1. [Additional information](https://github.com/EyesOfThings/Software/wiki/MicroPython#additional-information)  
  
# Introduction  
  
The Python programming language's flexibility and ease-of-use have made it wildly popular in academia and in general in many realms where speed of development and flexibility is more important than performance. Python is an interpreted language, which means that it is not in principle a good fit for embedded systems. In the past, a number of attempts have been made at porting it to embedded platforms. **MicroPython** is currently the most successful port. It is a C language port of the Python 3 language. The EoT board supports MicroPython. A REPL system is already available on top of the MQTT communication protocol. This allows sending of instructions and receiving responses remotely, from a PC or tablet. Work is currently underway to extend the language to use the EoT hardware capabilities.  
  
The MicroPython interpreter uses the [MQTT_API](https://github.com/EyesOfThings/Software/blob/master/Platform%20Software/doc/MQTT_API.md) on myriad site. Multiclient is supported.  
  
[[images/micropython.png]]  
  
# Dependencies  
  
- Crypto
- SDCardIO  
- WifiFunctions  
- TimeFunctions  
- Camera  
- libccv  
  
# Demo videos  
  
- See a demo video of MicroPython running in EoT [here](https://www.flickr.com/photos/132007111@N03/25551902553/in/album-72157663571622754/)  
- See a demo video of image gradient's MicroPython [here](https://www.flickr.com/photos/132007111@N03/27080186153/in/album-72157663571622754/)  
- See a demo video of code editor's MicroPython [here](https://www.flickr.com/photos/132007111@N03/27975212685/in/album-72157663571622754/)  
- See a demo video of SD card management's MicroPython [here](https://www.flickr.com/photos/132007111@N03/28460975011/in/album-72157663571622754/)  
  
# Additional information  
  
- About [MicroPython's readme](https://github.com/EyesOfThings/Software/blob/master/Platform%20Software/myriad/apps/MicroPython/README.md)  
- About [Install and use Python in test_pulga](http://eyesofthings.eu/wp-content/uploads/deliverables/EoT_D3.1.pdf)  
  