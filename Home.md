# Raspberry Pi simulada con Azure
## Integrantes
Diego Bonilla y Juan Carlos Rubio
## Descripción
Este documento tiene como propósito explicar y guiar el paso a paso a seguir para poder implementar y hacer uso del simulador online de Raspberry PI que ofrece Microsoft Azure y la conexión que este tiene con Cloud Azure IoT Hub.
 
## Procedimiento
Para realizar esta practica de laboratorio es necesario contar con una cuenta de Azure que tenga créditos disponibles. Para hacerlo con una cuenta estudiantil debe seguir los siguientes pasos:

1.Ingresar a https://azure.microsoft.com/es-es/free/students/. 
2.Registrarse con una cuenta estudiantil.
3.Activar su cuenta mediante el correo de confirmación para recibir 100$ en créditos.

Luego de esto deberá seguir el siguiente procedimiento:

1. Ingresar a https://portal.azure.com/
2. Buscar centro de IoT, seleccionarlo y crear un nuevo Centro de IoT
![1](https://user-images.githubusercontent.com/48213229/167013767-9f530bae-a256-4e7a-b1da-4205507b4c13.jpg)
![image](https://user-images.githubusercontent.com/48213229/167013883-e940035b-2009-4a24-ab34-9e6acd29c045.png)
* Seleccione la suscripción que se usara(En este caso la estudiantil)
* Seleccionar grupo de recursos y crear uno
* Seleccionar nombre del centro de IoT
* Seleccionar la región
![image](https://user-images.githubusercontent.com/48213229/167014355-ae511fca-7d62-469f-a784-94998b2b0a81.png)
3. Configurar los datos de acceso, capacidad y oprimir el botón crear
4. Buscar la sección de dispositivos de IoT y dar click en "Agregar dispositivo"
![image](https://user-images.githubusercontent.com/48213229/167014462-b47b9e19-8abc-4574-a2dc-e89a2e8434ab.png)
5. Escribir el nombre del dispositivo y dejar la configuración por defecto  
![image](https://user-images.githubusercontent.com/48213229/167014681-1ff9de60-d285-42ad-8299-6519511493a0.png)
6. copiar la cadena de conexión principal
![image](https://user-images.githubusercontent.com/48213229/167015379-edfad496-b753-4aa7-b16c-81141ba934eb.png)
7. Abrir el siguiente enlace https://azure-samples.github.io/raspberry-pi-web-simulator/#GetStarted
8. En la línea del código con la constante "connectionString" eliminar su contenido y pegar la cadena de conexión principal que se copio antes
![image](https://user-images.githubusercontent.com/48213229/167015189-773a18bc-d0eb-484a-8ba7-3d333a6647aa.png)
9. En la consola escribir npm start

## Pruebas de funcionamiento
Para verificar que este funcionando de manera correcta hay que revisar que el led se este prendiendo y apagando cada 2 segundos. Además en la consola del simulador se generan logs de los mensajes que se mandan al servidor IoT de lo que el sensor esta midiendo en ese momento.
![image](https://user-images.githubusercontent.com/48213229/167017608-22afbcc8-4248-4185-bc11-10319068a7a8.png)

## Análisis y Desarrollo Del Sistema 
### Sensores
Se usa un sensor BME280 que integra en un solo dispositivo sensores de presión atmosférica, temperatura y humedad. Este ofrece datos precisos y un bajo consumo, lo que lo hace perfecto para el uso en microcontroladores. Por sus características se usa mayormente en dispositivos que necesiten especialmente de medición de altura como los barómetros o algunos drones.

### Sistemas embebidos
El Hardware que se tiene es un Raspberry PI 3 modelo B, que cuenta con 4 entradas principales puerto USB, 1 puerto Ethernet para conectarse a la internet, 1 puerto HDMI, 1 entrada de alimentación micro-USB y 1 salida de auto. Además es capaz de correr un sistema operativo en tiempo real y cuenta con conexiones inalámbricas como bluetooth y wifi.

Por otro lado el software mas optimo para usar la Raspberry PI 3 es con un sistema operativo propio de la compañía llamado Raspberry PI OS.

### Conectividad
La Raspberry PI 3 cuenta con las siguientes conexiones físicas:
* 40 pines GPIO
* 4 entradas USB 
* 1 puerto Ethernet
* 1 puerto HDMI
* 1 salida de audio 3.5mm
* 1 puerto para cámara de Raspberry
* 1 puerto para display de Raspberry

Cuenta con un chip BCM43438 que permite la conectividad wifi o bluetooth de forma integrada. El protocolo que se usa es el i2c, que es un bus de comunicaciones entre circuitos. Gracias a este se puede conectar la Raspberry PI al sensor BME280.

El protocolo de aplicación usado fue el MQTT y se encarga de enviar y recibir mensajes con Azure y permite hacerlo mediante código en lenguaje Python o JavaScript.

## Análisis de datos 
Cada vez que el LED parpadea se envía un mensaje al portal IoT de Azure. Como hasta el momento no se ha conectado a alguna base de datos, no se puede acceder de forma visual. Sin embargo, si se puede ver gracias a los logs lo que se envía desde la simulación ya que queda guardado en la ejecución. Con esto se obtiene como información un ID del mensaje, un ID del dispositivo, la temperatura y la humedad.

## Conclusión 
En conclusión, Azure ofrece diversas herramientas que están relacionadas con la tecnología IoT, permitiendo a las personas implementar diferentes situaciones y solucionar problemas de manera simulada-real con el uso de lenguajes de programación. además de ofrecer un gran rendimiento y la capacidad de funcionar con diferentes tipos de sensores.









