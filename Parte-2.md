# Part 2:Configure the Network Devices

## Step 1: Configure the Wireless Router
>Para La configuración de la red inalámbrica en el Router se accedió a las configuraciones GUI o acceso remoto a la interfaz en la sección de Wireless y realizamos algunas modificaciones como el cambio de nombre (SSID), esto permitiéndonos diferenciar la red con respecto a otras además de modificar la conexión a internet. Por otro lado, al activar el DHCP (Dynamic Host Configuration Protocol) nos ayudó asignar automáticamente una dirección IP esto con el fin de que Pepito Pérez se comunique con otras redes IP.[1] Además de esto, nos facilitó utilizar servicios de red como DNS (Domain Name System) ya que este protocolo nos permite traducir o poner nombres en vez de tener que recordar direcciones IP numéricas como es el caso de 208.67.220.220.[2] Esto sin olvidar guardar los cambios antes de salir.

![image](https://user-images.githubusercontent.com/78450717/154823948-4e90cd8d-97c3-463c-b9c5-967b90f6c1da.png)
![image](https://user-images.githubusercontent.com/78450717/154823953-32660661-91a7-44a9-8ff2-be975218e04c.png)

## Step 2: Configure the Laptop
>Así mismo en la configuración de la laptop se retiró el módulo de cobre Ethernet para reemplazarlo con el módulo Linksys-WPC300N el cual esta adecuado para la conexión a redes inalámbricas con acceso a LAN el cual es perfecto para la comunicación entre ordenadores situados en el mismo sector. Para ello primero había que apagarlo y al realizar la modificación volverlo a prender, luego de esto se ingresó al Desktop en la configuración de PC Wireless y seleccionamos la pestaña Conectar en la red inalámbrica “Home Network" que previamente llamamos de esta forma en los pasos anteriores.[3]

![image](https://user-images.githubusercontent.com/78450717/154823973-98384636-bc71-4d43-a788-7c6fb1f5fd3b.png)
![image](https://user-images.githubusercontent.com/78450717/154823974-ba7e6f05-8975-478c-b943-636ef3b0b0bc.png)


## Step 3: Configure the PC

>En forma semejante, en el PC se seleccionó en el Desktop la configuración IP. Luego de esto seleccionamos el botón de DCHP que proporciono una dirección IPv4 el cual permitió que Pepito conectara los dispositivos a la web. Finalmente, para Verificar que la PC haya recibido una dirección IPv4 digitamos en el terminal ipconfig.[4]

![image](https://user-images.githubusercontent.com/78450717/154823983-5abb2971-ed3a-41c6-93ef-aba79840e307.png)
![image](https://user-images.githubusercontent.com/78450717/154823986-2310873d-2f87-45de-936f-a1c942574450.png)


## Step 4: Configure the Internet cloud

>Para realizar es proceso de configurar el internet cloud se debe empezar instalando los módulos de red correspondientes, para este caso deberemos instalar los siguientes módulos de red:
>* PT-CLOUD-NM-1CX: servicio de conexión del modem
>* PT-CLOUD-NM-1CFE: Conexión de cable ethernet

>Para esto se deberá primero apagar los dispositivos y agregar los módulos correspondientes.[5]

![image](https://user-images.githubusercontent.com/78450717/155411489-672c7458-cb97-45ba-bf6c-e22aa889909c.png)

>Para continuar debemos identificar los puertos de origen y de llegada, para esto abrimos la la configuración de la nube en la sección de config y seleccionamos con entrada el cable coaxial y se llegada el de ethernet. 
>Para la llegada debemos verificar la entrada del proveedor por lo cual en la intefarce de ethernet debemos verificar que se encuentre en cable.

![image](https://user-images.githubusercontent.com/78450717/155411688-c58321c3-1023-4ba7-a9e6-66f78439f48e.png)
![image](https://user-images.githubusercontent.com/78450717/155411698-e8ac4837-9f84-4912-909d-199926613109.png)


## Step 5: Configure the Cisco.com server

>Para realizar la configuración de server debemos empezar la configuración de un DHCP server[6], para esto vamos a la conjuración de servicios del server y aplicamos los siguientes datos 
>* Encender el DHCP service
>* Pool name: DHCPpoo
>* Default Gateway: 208.67.220.220
>* DNS Server: 208.67.220.220
>* Starting IP Address: 208.67.220.1
>* Subnet Mask 255.255.255.0
>* Maximum number of Users: 50

![image](https://user-images.githubusercontent.com/78450717/155412073-f390a279-6ece-4eba-9009-073ba6f49c85.png)

>Para finalizar la configuración del server debemos hacer las configuraciones globales y de las interfaces de fastEthernet
>**Configuraciones globales **
>* Select Static
>* Gateway: 208.67.220.1
>* DNS Server: 208.67.220.220
>**fastEthernet**
>* IP Address: 208.67.220.220
>* Seleccionar la configuración IP Static 
>* Subnet Mask: 255.255.255.0

![image](https://user-images.githubusercontent.com/78450717/155412333-df858fca-0003-4feb-bcbd-d26260b4a93d.png)
![image](https://user-images.githubusercontent.com/78450717/155412368-2fd834d7-c418-4556-ae9c-1dbab43eb00c.png)



