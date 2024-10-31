# IoT-Cloud

Integrantes:

* Garcia Rodríguez Javier Rodrigo
* Náchez Sánchez Haziel Enrique
* Montes Arellano Hiram David
* Zanella Camacho Ana Paula

## Resumen
El código utiliza el sensor MPU6050, un acelerómetro y giroscopio de 3 ejes; para obtener lecturas de aceleración y velocidad angular. Estas lecturas se envían a la plataforma Arduino Cloud, conectando el ESP8266MOD a una red. Luego, los datos se muestran en un Dashboard dentro de Arduino Cloud, lo que permite visualizar las lecturas de forma remota. El objetivo es obtener y monitorear las lecturas sin estar presentes físicamente, es decir, mediante una conexión remota. En este caso, el código solo obtiene y muestra las lecturas del MPU6050, sin importar que el dispositivo receptor esté en una red distinta.

## Configuración Arduino Cloud
Para empezar a usar Arduino Cloud, tenemos que registrar nuestras variables en la nube, además de registrar nuestra tarjeta de evaluación con microcontrolador.

<img src="https://github.com/user-attachments/assets/107bd920-7b1d-4871-a9d1-aadc5ef31e56" width=75% height=75%>

Usaremos dos variables, una para los ángulos (Giroscopio) y otra para la aceleración; en este caso serán Strings para imprimir los valores para cada eje (X, Y y Z). Una vez asociado el dispositivo le ingresamos las credenciales de la red, esto para poder comunicarse con el servidor de Arduino.

<img src="https://github.com/user-attachments/assets/ae3db8a8-589d-4028-a396-b914ba772bc7" width=75% height=75%>

En la sección de Sketch podemos programar el microcontrolador, además de ingresar las librerías necesarias para el correcto funcionamiento del MPU60550, el código usado se encuentra en este mismo repositorio en la sección **Code**.

<img src="https://github.com/user-attachments/assets/cc1cc1e9-e1df-4007-9aab-6297b82f41a7" width=75% height=75%>

En la sección de dashboard podemos generar widgets para visualizar los valores de las variables en la nube, estos widgets también podemos visualizarlos por medio de la app IoT Remote.

## Conexion del ESP866MOD y el sensor MPU6050

<img src="https://github.com/user-attachments/assets/08d01c58-ebaf-4a64-96ff-ceabd01a64a0" width=25% height=25%>
<img src="https://github.com/user-attachments/assets/aa899177-c05f-4534-8d57-337fe4ba1ed1" width=25% height=25%>

En las imágenes se muestra la conexión del ESP al MPU, con alimentación de 3.3 V, usando la conexión I2C, GPIO5 al SCL y GPIO4 al SDA. Este posteriormente se conectó a la computadora donde se hicieron todas configuraciones y la subida del código al microcontrolador. Para verificar su funcionamiento se mostraron las lecturas del sensor en consola y adicionalmente en un celular se inicializó el Dashboard de la plataforma de Arduino Cloud, donde se mandaba la información del sensor a la red y página de Arduino.

**Se anexa un video de su funcionamiento**

[Funcionamiento de la conexion con Arduino Cloud](https://github.com/user-attachments/assets/41fb70b2-4a3c-4327-8626-6d5b2c51bd2c)

Por lo tanto, lo que se espera observar es que el sensor tome lecturas de aceleración y velocidad angular, dichas lecturas deben cambiar con base en la orientación del sensor y cambio de posición; por parte del Arduino Cloud debemos presenciar dichos cambios en algún dispositivo que no tenga una conexión física con el microcontrolador, como es el caso del celular mostrado en el video, esto permite el manejo de dispositivos de manera remota.