Una vez hemos instalado Graylog y podemos acceder a él a través de la aplicación web, debemos alimentarlo con logs. Para ello, debemos crear un input, el cual, recibirá la información que le vamos a mandar:
![Sin título](https://github.com/user-attachments/assets/dfbb5c02-d278-42dc-a69f-d98891dafcca)

Debido a limitaciones de la versión gratuita, la mejor manera de almacenar los logs en formato JSON, es creando un input “Raw/Plaintext UDP” (más adelante especifico cómo se les da el formato que buscamos, ya que como bien indica el nombre del input, sólo recibe mensajes en texto plano, sin estructura alguna, por lo que no podríamos organizar la información):
![Sin título](https://github.com/user-attachments/assets/b397e9a5-0aa6-41f1-bf06-78db9304b19d)

Lo mas importante, es establecer un puerto, el cual es el que vamos a usar a continuación. Y, como bind address, vamos a establecerlo en local, ya que con los scripts que vamos a crear, nos vamos a mandar la información obtenida a nosotros mismos, y quedará almacenada en Graylog.