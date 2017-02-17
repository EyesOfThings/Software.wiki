# Index  
  
1. Introduction  
   - Functionality 
   - Additional functionality   
   - QoS levels  
   - Control mode  
1. API (MQTT Restricted Topics)  
1. Limitations  
1. Dependencies  
  
# Introduction  
  
Pulga, which means flea in Spanish, is the proposed tiny MQTT broker implementation for EoT devices. Its name derives from [Mosquitto](https://mosquitto.org/), which is a widely-used Open Source MQTT v3.1 message broker written by Roger Light. As opposed to Mosquitto, Pulga is a lightweight broker designed to be run in embedded systems. While Mosquitto requires at least 3MB RAM, Pulga has been tested using only 512KB and probably can still run using less memory.  
  
[[]]  
  
To develop Pulga it was necessary to start from the ground-up implementing only the minimal parts of the protocol. It uses the MQTTPacket library of the [Eclipse Paho MQTT C/C++ client library](http://www.eclipse.org/paho/) for embedded platforms. This library contains the lowest level C library which supplies simple serialization/deserialization routines depending on the type of message sent/received.  
  
## Functionality  
  
In particular, Pulga has the following MQTT protocol functionality implemented:  
  
1. Manage connection/disconnection of a client.  
1. Publish message.  
1. Multiple clients can connect to Pulga and subscribe/unsubscribe to topics.  
1. Topics/subscriptions management. Currently Pulga does not consider hierarchical topics (subtopics), only basic topics.  
1. Keep alive functionality through the ping request.  
  
With respect to other typical features of a MQTT broker as defined by the protocol, there are some of them that are not implemented because of the main focus of Pulga broker. More specifically Pulga does not manage retained messages, the definition of a session as clean or durable, or the “last will” option, which allows a client to send a message that it wishes the broker to forward when it disconnects unexpectedly.  
  
## Additional functionality   
  
As used in EoT, Pulga includes other functionality that a typical MQTT broker does not have. The most important is that it adds the possibility of defining 'restricted' topics. This option allows to include new uses for the MQTT broker. When a Publish message is received, Pulga first detects if the topic is a 'restricted' one using a simple parser on the broker, changing the typical publish behaviour as the programmer defines. This approach allows the user to have additional functionality:  
  
- Send/receive files. Considering that the MQTT protocol sends binary messages (the text of an MQTT message is always serialized) it is possible to use an MQTT message to send binary data without serializing/deserializing it. This process would allow us to upload the applications we want to run into the device or send the captured images in the EoT device to a client that requests them.  
- Configuration of the EoT device. By defining different configuration topics, Pulga is able to manage the different EoT parameters and to configure the WiFi connection of the device. A simple parser is used to manage the messages published.  
- Configuration of access to a WiFi infrastructure. The configuration device can send the required connection data to the EoT device. This data can be stored in the device and used by preloaded applications to connect to an existing WiFi.  
  
## QoS levels  
  
Moreover MQTT defines three levels of Quality of Service (QoS). The QoS defines how hard the broker/client will try to ensure that a message is received. There are three levels of QoS defined by the MQTT protocol:  
  
1. The broker/client will deliver the message once, with no confirmation.  
1. The broker/client will deliver the message at least once, with confirmation required.  
1. The broker/client will deliver the message exactly once by using a four step handshake.  
  
The current Quality of Service (QoS) implemented in Pulga is the QoS 1.  
  
## Control mode  
  
See you at Monday!  
  






  
  


