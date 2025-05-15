Para solventar el que los mensajes de correo estén en formato HTML, lo que hago es aplicar varias regex con un comando de bash:
![Sin título](https://github.com/user-attachments/assets/eacdeefd-b5e4-43da-9c92-d61d8ad9135f)

Aquí adjunto el "Code": ⬇️[HTML_to_JSON.sh](https://github.com/Arnoise/SOC-Automatizado/raw/main/HTML_to_JSON.sh)

Si funciona correctamente, el script nos devolverá el mensaje, otra vez en "JSON", y por suerte, Shuffle ya parsea este formato, por lo que tendremos a nuestra disposición todo tipo de etiquetas y valores para poder jugar:
![Sin título](https://github.com/user-attachments/assets/0db55782-7bb6-4416-a431-48577b7f56e6)