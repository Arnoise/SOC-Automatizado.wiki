Después de crear el ticket en el Jira, voy a crear el mensaje de Outlook y, luego, marcar como leído el mensaje que hemos procesado. Pero primero, hay que aplicar un [defang] al dominio que ha detectado Umbrella, para que no se pueda acceder desde el correo y, por lo tanto, que Outlook, lo detecte como malicioso:

![Sin título](https://github.com/user-attachments/assets/3ceea1bd-6d43-45d6-9af8-b3cad776ecc2)

Aquí adjunto el "Code": ⬇️ [Defang_Domain.py](https://github.com/Arnoise/SOC-Automatizado/raw/main/Defang_Domain.py)

Ahora podemos crear el mensaje que será el que enviaremos al cliente:

![Sin título](https://github.com/user-attachments/assets/46211888-0ccf-48bd-8e43-9b5de67e13d8)

Aquí adjunto el "Body": ⬇️ [Outlook_Message_Body](https://github.com/Arnoise/SOC-Automatizado/raw/main/OUTLOOK_Message_Body.txt)

En este Workflow, no envío el correo al cliente por si al revisar el caso, quiero añadir algo mas.

Y, por último, marcar el mensaje procesado (el que recibimos de Graylog, nuestro SIEM) como leído:

![Sin título](https://github.com/user-attachments/assets/3c3c24fe-bd77-4d09-b71a-265b699efc58)

Hay que especificar el id del mensaje que obtenemos en nuestro primer paso del Workflow, en el '[Capítulo 4](https://github.com/Arnoise/SOC-Automatizado/wiki/Get_oldest_not_readen_mail)'.