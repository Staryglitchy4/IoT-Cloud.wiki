# IoT-Cloud

El código utiliza el sensor MPU6050, un acelerómetro y giroscopio de 3 ejes; para obtener lecturas de aceleración y velocidad angular. Estas lecturas se envían a la plataforma Arduino Cloud, conectando el ESP8266MOD a una red. Luego, los datos se muestran en un Dashboard dentro de Arduino Cloud, lo que permite visualizar las lecturas de forma remota. El objetivo es obtener y monitorear las lecturas sin estar presentes físicamente, es decir, mediante una conexión remota. En este caso, el código solo obtiene y muestra las lecturas del MPU6050, sin importar que el dispositivo receptor esté en una red distinta.

