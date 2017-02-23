# Index  
  
1. [How to run them](https://github.com/EyesOfThings/Software/wiki/pulga#how-to-run-them)  
1. [Tests implemented](https://github.com/EyesOfThings/Software/wiki/pulga#tests-implemented)  
1. [Expected output of the tests](https://github.com/EyesOfThings/Software/wiki/pulga#expected-output-of-the-tests)  
1. [Additional information](https://github.com/EyesOfThings/Software/wiki/pulga#additional-information)  
  
# How to run them  
  
The steps for executing them are:  
  
1. Run myriad/apps/pulga_control_app in the EoT device. It will create an AP (SSID = Myriad2Wifi, password = visilabap, if the WifiFunctions library has not been modified) and will start the MQTT broker.  
1. When Pulga shows "Waiting" in the command line, run the test.py file. This test will create a MQTT client which will connect to the generated AP and will test several of the functionalities of Pulga.  
  
# Tests implemented  
  
1. _ConnectToBrocker_ --> The client tests if it is able to connect to and disconnect from the broker. It also tests the connection of the client if it is already connected.  
1. _SubscribeUnsubscribe_ --> The client tests the subscription and unsubscription from a topic.  
1. _UploadFile_ --> The client tests the upload file feature.  
1. _DownloadFile _--> The client tests the download file feature.  
1. _UploadDownloadFileAreEqual_ --> The test compares the downloaded file with the uploaded file.  
1. _RequestSnapshot_ --> The client requests a snapshot from Pulga.  
1. _UpdateDate_ --> The client tests the update date functionality.  
1. _GetDate_ --> The client tests the get date functionality.  
1. _EOTMakeDirSD_ --> The test creates a dir “Test” in the SD card.  
1. _EOTListFilesSD_ --> The client obtains the complete list of files contained in the SD card.  
1. _EOTDeleteFileSD_ --> The test deletes the file uploaded previously to the SD card.  
1. _EOTDeleteDirSD_ --> The test deletes the dir “Test” from the SD card.  
1. _UploadElf_ --> The test uploads an Elf binary to the flash memory of the EoT device.  
  
# Expected output of the tests  
  
The expected output of the tests must be similar to:  
  
test00ConnectToBroker (\_\_main\_\_.PulgaTests) ... Waiting for connection to reach NM_ACTIVE_CONNECTION_STATE_ACTIVATED state   ...  
Connection established!  
ok  
test01SubscribeUnsubscribe (\_\_main\_\_.PulgaTests) ... Check if unsubscription was successful  
ok  
test02UploadFile (\_\_main\_\_.PulgaTests) ... Uploading 000000 chunk  
Uploading 000001 chunk  
……  
Uploading 000013 chunk  
ok  
test03DownloadFile (\_\_main\_\_.PulgaTests) ... Downloading chunk  
Downloading chunk  
……  
Downloading chunk  
ok  
test04UploadDownloadFileAreEqual (\_\_main\_\_.PulgaTests) ... ok  
test05RequestSnapshot (\_\_main\_\_.PulgaTests) ... ok  
test06UpdateDate (\_\_main\_\_.PulgaTests) ... ok  
test07GetDate (\_\_main\_\_.PulgaTests) ... ok  
test08EOTMakeDirSD (\_\_main\_\_.PulgaTests) ... ok  
test09EOTListFilesSD (\_\_main\_\_.PulgaTests) ... OpenCVTests;0;Thu Dec 3 12:04:36 2015  
Thu Dec 3 12:04:36 2015  
Thu Dec 3 12:04:36 2015  
test.py;1;Fri Jan 1 00:00:18 1988  
Fri Jan 1 00:00:18 1988  
Fri Jan 1 00:00:18 1988  
……  
ok  
test10EOTDeleteFileSD (\_\_main\_\_.PulgaTests) ... ok  
test11EOTDeleteDirSD (\_\_main\_\_.PulgaTests) ... ok  
test12UploadElf (\_\_main\_\_.PulgaTests) ... Uploading 000000 chunk  
Uploading 000001 chunk  
……  
Uploading 000013 chunk  
ok  
-----------------------------------------------  Ran 13 tests in 18.286s     
  
# Additional information  
  
- About [Pulga Control Application](http://eyesofthings.eu/wp-content/uploads/deliverables/EoT_D3.1.pdf)    
- About [Myriad 2 MQTT commands](https://github.com/EyesOfThings/Software/blob/master/Platform%20Software/doc/MQTT_API.md)   
  