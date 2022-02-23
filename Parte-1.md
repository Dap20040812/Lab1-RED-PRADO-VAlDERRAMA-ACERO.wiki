# Part 1:Build a Simple Network in the Logical Topology Workspace

Para comenzar es necesario añadir todos los componentes necesarios, los cuales son una Pc, una Laptop y un Server-PT los cuales se encuentran en la caja de selección en la sección de “End Devices”, también utilizaremos un Wireless Router el cual se encuentra en la caja de selección en la sección “Wireless Devices” este router se encuentra con la referencia WRT300N, debemos añadir un Módem y un Cloud los cuales se encuentran en la caja de selección en la sección de Cloud-PT donde escogeremos un Cable Módem y un PT-Cloud. 
<br>

Para personalizar los nombres de los equipos con el fin de asimilarlo más al reto entregado se debe dar click en el dispositivo y luego seleccionar la pestaña Config y modificar la sección de Display Name. Para finalizar la construcción de la topología se debe cablear los equipos entre sí, el PC se conectará por medio de cable de cobre desde su interfaz de FastEthernet() hacia la interfaz de Ethernet 1 del Wireless Router, luego el Wireless Router se conectará por medio de un cable de cobre desde la interfaz de Internet hacia la interfaz de Port 1 del Cable Modem, ahora el modem se conectara a la Internet Cloud por medio de un cable coaxial desde la interfaz de Port 0 hacia la de Coaxial del Cloud, para finalizar se debe conectar el Cloud por medio de cable de cobre desde su interfaz de Ethernet hacia la interfaz de Fastethernet0 del server Cisco.com.

![image](https://user-images.githubusercontent.com/78450717/155410997-5106bd68-2d3b-49f6-acc5-73a5ec9776cc.png)
