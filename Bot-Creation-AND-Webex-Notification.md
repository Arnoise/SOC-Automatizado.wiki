Para crear notificaciones en Webex, nos hará falta crear un Bot desde la siguiente URL (deberemos crear una cuenta en Webex):

[Cómo crear un Bot en Webex](https://developer.webex.com/my-apps/new/bot)

Una vez creado, nos deberemos quedar con su token. Luego, deberemos saber el ID de la sala que previamente habremos creado en Webex, y, a la que luego, le tendremos añadido el propio Bot (usar el “Bot Username” para agregarlo como si se tratara de un usuario):
![Sin título](https://github.com/user-attachments/assets/25c759da-f6c9-4581-9c40-99a26224450a)

Para saber el ID de la sala, se puede ir a la versión web de Webex, entrar en la sala y en la URL, aparece codificado en base 64 (para descodificarlo uso [Cyberchef](https://gchq.github.io/CyberChef/)):
![Sin título](https://github.com/user-attachments/assets/0952e6c4-b48b-4315-8e6a-2a366e3bda95)

Para crear la notificación de Webex, añado una aplicación “Http” en Shuffle, en la que elegiremos la acción POST. En ella, habrá que especificar la URL (https://webexapis.com/v1/messages) y, en los headers, el token del Bot creado previamente:

![Sin título](https://github.com/user-attachments/assets/d45c7823-664b-4dd6-96b6-a6fe42ee4c5e)

En el "Body" será donde especificaremos el ID de la sala creada con el Bot en ella. Aquí lo adjunto: ⬇️ [Webex_Notification](https://github.com/Arnoise/SOC-Automatizado/raw/main/WEBEX_Notification.txt)

Una vez probemos, los notificaciones se verán de esta manera:

![Sin título](https://github.com/user-attachments/assets/2a0a274d-2e7f-41f1-99a9-11c5e14819fe)
