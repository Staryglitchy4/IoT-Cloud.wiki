# IoT-Cloud

El código utiliza el sensor MPU6050, un acelerómetro y giroscopio de 3 ejes; para obtener lecturas de aceleración y velocidad angular. Estas lecturas se envían a la plataforma Arduino Cloud, conectando el ESP8266MOD a una red. Luego, los datos se muestran en un Dashboard dentro de Arduino Cloud, lo que permite visualizar las lecturas de forma remota. El objetivo es obtener y monitorear las lecturas sin estar presentes físicamente, es decir, mediante una conexión remota. En este caso, el código solo obtiene y muestra las lecturas del MPU6050, sin importar que el dispositivo receptor esté en una red distinta.

<img src="https://github.com/user-attachments/assets/08d01c58-ebaf-4a64-96ff-ceabd01a64a0" width=25% height=25%>
<img src="https://github.com/user-attachments/assets/aa899177-c05f-4534-8d57-337fe4ba1ed1" width=25% height=25%>

En las imágenes se muestra la conexión del ESP al MPU, con alimentación de 3.3 V, usando la conexión I2C, GPIO5 al SCL y GPIO4 al SDA. Este posteriormente se conectó a la computadora donde se hicieron todas configuraciones y la subida del código al microcontrolador. Para verificar su funcionamiento se mostraron las lecturas del sensor en consola y adicionalmente en un celular se inicializó el Dashboard de la plataforma de Arduino Cloud, donde se mandaba la información del sensor a la red y página de Arduino.

## Se anexa un video de su funcionamiento
[Funcionamiento de la conexion con Arduino Cloud](https://github.com/user-attachments/assets/41fb70b2-4a3c-4327-8626-6d5b2c51bd2c)