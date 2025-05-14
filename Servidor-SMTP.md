Antes de generar las alertas, debemos configurar un servidor SMTP, este, nos servirá de servidor transaccional para los eventos de Graylog, y el correo destinatario, en este caso, Outlook.

Después de probar varios, el que me gustó mas es Brevo, ya que permite 300 mails al día, tiene una interfaz clara y hay muchas estadísticas que nos permitirán ver si hemos configurado bien las alertas.

Lo primero que hay que hacer, es crear una cuenta en Brevo. Una vez creada, tendremos que entrar en la configuración para saber los siguientes valores:
![image](https://github.com/user-attachments/assets/1ce25e7d-179a-4796-bf80-2a9f23935d16)

Bien, una vez con ellos, nos tendremos que dirigir en el servidor donde tengamos instalado Graylog. La versión OPEN no cuenta con una manera para añadir esta configuración a través de interfaz, pero, por suerte, lo podemos añadir manualmente en el archivo “/etc/graylog/server/server.conf”, en el que deberemos encontrar los siguientes campos:
![image](https://github.com/user-attachments/assets/2774a283-7e88-4133-ba5b-f94da7d516e2)

En “transport_email_from_email” deberemos poner un correo que nos servirá como remitente (yo pongo el mismo con el que he creado la cuenta de Brevo).

En “transport_email_auth_username” deberemos poner lo que hay en “Iniciar sesión” en "SMTP y API" de Brevo y en “transport_email_auth_password” el valor de “Contraseña maestra”.

Por último, para que se aplique la configuración, deberemos reiniciar el servicio Graylog:
`sudo systemctl restart graylog-server`