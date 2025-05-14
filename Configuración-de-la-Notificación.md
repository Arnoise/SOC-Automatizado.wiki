Una vez configurado el servidor SMTP, debemos configurar la notificación por correo, con ella, podremos probar si la configuración SMTP es correcta o no.

Para ello tendremos que ir a Alerts > Notifications > Create notification

Y en “Notification Type, seleccionamos “Email Notification”

Así lo configuré yo:
![image](https://github.com/user-attachments/assets/78cce921-00cd-4a3e-b447-ff63389ecdb7)

Aquí podemos elegir quien envía y recibe las notificaciones:
![image](https://github.com/user-attachments/assets/cfb5109d-2258-49a0-b492-736fc3c63f31)

Y aquí elegimos qué se ve en el cuerpo del mensaje:
![image](https://github.com/user-attachments/assets/9a025bad-d7b7-4e05-bfd8-26af4e6a38a4)

Yo quería que se viera el mensaje en texto plano como se obtiene del script. Al final, le estamos diciendo que, por cada mensaje, extraiga el field de este que queramos, en este caso “copia_de_mensaje”.

Luego podemos probar si funciona todo:
![image](https://github.com/user-attachments/assets/968501bb-bcf1-452f-86c3-e86da01c022c)

Graylog mostrará todo en el log en caso de fallar, por lo que se puede detectar qué puede estar fallando con relativa facilidad.