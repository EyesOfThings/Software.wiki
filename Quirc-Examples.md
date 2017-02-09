# Index

1. [Introduction](https://github.com/EyesOfThings/Software/wiki/Quirc-Examples#introduction)
1. [Examples and expected output](https://github.com/EyesOfThings/Software/wiki/Quirc-Examples#examples-and-expected-output)
   1. [Test 1](https://github.com/EyesOfThings/Software/wiki/Quirc-Examples#test-1)  
   1. [Test 2](https://github.com/EyesOfThings/Software/wiki/Quirc-Examples#test-2)  
   1. [Test 3](https://github.com/EyesOfThings/Software/wiki/Quirc-Examples#test-3)  
   1. [Test 4](https://github.com/EyesOfThings/Software/wiki/Quirc-Examples#test-4)  
   1. [Test 5](https://github.com/EyesOfThings/Software/wiki/Quirc-Examples#test-5)  
   1. [Test 6](https://github.com/EyesOfThings/Software/wiki/Quirc-Examples#test-6)  
   1. [Test 7](https://github.com/EyesOfThings/Software/wiki/Quirc-Examples#test-7)  
   1. [Test 8](https://github.com/EyesOfThings/Software/wiki/Quirc-Examples#test-8)  
1. [Benchmark](https://github.com/EyesOfThings/Software/wiki/Quirc-Examples#benchmark)  
  
# Introduction  
  
This application runs several examples using the Quirc library. For each test, the output will be the number of QR codes detected and their content. If an error occurs, the output will display its type.  
  
The content of the testFiles folder must be copied to the SD card (/mnt/sdcard/) resulting in /mnt/sdcard/QuircTest/.  
 
To obtain information about the used QR Codes, some QR Codes have been uploaded to [here](https://zxing.org/w/).  
  
[See a demo video here](https://www.flickr.com/photos/132007111@N03/25187556153/in/album-72157663571622754/) 
  
# Examples and expected output  
  
## Test 1  
  
This example is a basic test. The image contains a unique QR code, without margins on the sides. The main purpose is to check the proper behavior of the library.  
  
Files required:  
- File: /mnt/sdcard/QuircTest/TestQR.png  
The image size is 150 x 150 px.    
![test1](https://github.com/PruebasVisilab/limon/blob/master/img/test1.png)  
  
In this example, the output is:  
  
UART: Test 1  
UART: num_codes: 1  
UART: Data: EoT  
UART: ----------------  
  
## Test 2   
  
Second test image contains a QR Code and text. The main purpose is to check if Quirc library distinguish between QR Codes and text, decoding the code and ignoring the text.  

In contrast to Test 1, this image has margins. In this way, we can know if Quirc looks for the QR Code.  
  
Files required:  
- File: /mnt/sdcard/QuircTest/TestTex.png  
The image size is 490 x 490 px. 
  
 ![test2](https://github.com/PruebasVisilab/limon/blob/master/img/test2.png)  
  
The output of the Test 2 is:  
  
UART: Test 2   
UART: num_codes: 1   
UART: Data: http://www.qrdroid.com   
UART: ----------------  
  
## Test 3  
  
Just as Test 1, in Test 3 we will use an image without margins and its content will be a unique QR Code. As opposed to Test 1, the test image size is 500 x 500 px. Test 3 has as its objective to verify if Myriad can use Quirc library to decode images with this size.  
  
Files required:   
- File: /mnt/sdcard/QuircTest/Test500x500.png   
![test3](https://github.com/PruebasVisilab/limon/blob/master/img/test3.png)  
  
The output is:  
  
UART: Test 3    
UART: num_codes: 1   
UART: Data: EoT 500 x 500 px   
UART: ----------------  
  
## Test 4  
  
The previous tests used images without rotation. Therefore, the main purpose is to check if Quirc library can decode rotated QR codes. In this case, the image size is 300 x 300 px.  
  
Files required:  
- File: /mnt/sdcard/QuircTest/TestRotated.png  
![test4](https://github.com/PruebasVisilab/limon/blob/master/img/test4.png)  
  
The output of Test 4 is:  
  
UART: Test 4   
UART: num_codes: 1   
UART: Data: Rotated Code EoT   
UART: ----------------  
  
## Test 5  
  
Test 5 is an expansion of Test 4. Once again, the QR Code is rotated, but in Test 5 rotation is greater than Test 4. Test 5 has as its objective to verify if rotation affects the recognition and decoding.  
  
Files required:  
- File: /mnt/sdcard/QuircTest/TestRotatedError.png  
The image size is 225 x 225 px.  
![test5](https://github.com/PruebasVisilab/limon/blob/master/img/test5.png)  
  
The output is:  
  
UART: Test 5     
UART: num_codes: 1   
UART: Data: ECC failure   
UART: ----------------  
  
Even though the example recognizes a QR Code, Quirc library cannot decode it.  
  
## Test 6  
  
In this test, the QR Code will be red. The main objective is to check if Quirc library can recognize different colors. The image size is 50 x 50 px.  
  
Files required:  
- File: /mnt/sdcard/QuircTest/TestRedCode.png  
  
![test6](https://github.com/PruebasVisilab/limon/blob/master/img/test6.png)  
  
The output is:  
  
UART: Test 6   
UART: num_codes: 1    
UART: Data: Red Code EoT   
UART: ----------------  
  
## Test 7  
  
This test aims at verifying that the Quirc port can recognize and decode several codes in the same image. The test image contains two QR Codes, one is rotated.  
  
Files required:  
- File: /mnt/sdcard/QuircTest/TestTwoQR.png  
The image size is 400 x 300 px.  
  
![test7](https://github.com/PruebasVisilab/limon/blob/master/img/test7.png)  
  
The output of Test 7 is:  
  
UART: Test 7   
UART: num_codes: 2   
UART: Data: EoT Data: http://eyesofthings.eu/   
UART: ----------------  
  
## Test 8 
  
The main purpose of this test is to check if the Quirc library port can work with very small sizes. The test image size is 25 x 25 px.  
  
Files required:  
- File: /mnt/sdcard/QuircTest/TestTooSmall.png  
  
The output is:  
  
UART: Test 8   
UART: num_codes: 1     
UART: Data: Invalid version   
UART: ----------------  
  
Like that test 5, Quirc library detects a QR Code, but the library cannot decode it. In this case, the error is different.   
  
# Benchmark  
  
The following table shows the times in the execution of example program. For each test, there are 3 times: Time in loadCode (reads the image and creates the necessary structures), time in readQR (detects and reads the information) and total time.  
  
From these times, we can draw the following conclusions:  
  
1. As expected, method loadCode uses most of the time.  
1. The higher image size, the higher time.  
1. The higher number of QR codes, the higher time to decode QR code.  
  

  







  

 
  


  





  
  







  

