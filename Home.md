# Welcome to Group 303's PCSS Miniproject.
This wiki contains information about our project and explanation of the classes and methods.


### Introduction
The program is a client --> Server --> Client communication service. Multiple clients are able to connect to a server and connect to another user and start chatting. The system facilitates chats between two people and can hold an unlimited number of chat connections.  The program is written in Java with the standard java.net library using Eclipse.


### Download instructions

The latest version of the program can be downloaded in the "release" sections. Since Eclipse does not support compiling into an executable, you will need to own a java-compatible IDE and import the project.  

The latest compiled class files can be found in the /bin folder. The program can be run from the command line with the following commands (from the bin directory in both client and server):

java pcss_client.Main
java pcss_server.Server

This release only supports connecting to a server on your own machine, but you can hardcode the IP adress in pcss_client.Client line 10.

You can run multiple clients by launching several command line windows and running the same java command.

The program does not support connecting on a shared Wifi-connection (such as institution and public networks) but should run fine on local machines and private Wifi networks.

---

### [Network Protocol](https://github.com/DSEriksen/PCSS2017/wiki/Network-Protocol)

---

### [Classes](https://github.com/DSEriksen/PCSS2017/wiki/Classes)
---

### [Methods](https://github.com/DSEriksen/PCSS2017/wiki/Methods)

---

### Contributors  
**DSEriksen** |&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;David Sebastian eriksen (deriks16@student.aau.dk)  
**elpresidentenuevo** | Jeppe Køhlert (jkahle16@student.aau.dk)  
**miival** |&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Miicha Valimaa (mvalim16@student.aau.dk)  
**MikkelBV** |&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Mikkel Brogaard Vittrup (mvittr14@student.aau.dk)  
**SimonKoed** |&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Simon Koed Pedersen (skpe16@student.aau.dk)  
**LadyPrim** |&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Sofia Villar (svill17@student.aau.dk)  

