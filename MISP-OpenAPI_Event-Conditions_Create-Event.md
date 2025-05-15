Aquí os dejo la OpenAPI de MISP (es la oficial):

[MISP OpenAPI](https://raw.githubusercontent.com/MISP/MISP/develop/app/webroot/doc/openapi.yaml)

Una vez descargada, podremos añadir la aplicación como ya he mostrado anteriormente en el '[Capítulo 3](https://github.com/Arnoise/SOC-Automatizado/wiki/Outlook-OpenAPI---OAuth2-(Azure))'.

Antes de ponernos a ello, deberemos obtener una AuthKey para poder usar la API. Se tiene que ir a My Profile, ahí hay un apartado con “Auth keys” y le damos a “+ Add authentication key”:
![Sin título](https://github.com/user-attachments/assets/53e9cd35-c75b-4cb8-873e-98419059b536)

Antes de seguir, me detengo un momento para explicar que añadí un condicionante para diferenciar entre eventos de phishing o malware:

![imagen](https://github.com/user-attachments/assets/7b03a5d5-4d8c-44c9-9b32-81579abeaf6d)

![Sin título](https://github.com/user-attachments/assets/bf67ed94-c176-4987-a17e-fce4d6ef22da)

![Sin título](https://github.com/user-attachments/assets/e0fb718a-6e48-48fb-98d3-64116a0f70a8)

Además, añado un script en Python para obtener la IP del dominio:
![Sin título](https://github.com/user-attachments/assets/9961bb00-9cdf-4da3-9edb-49237d1b0342)

Aquí el "Code": ⬇️ [IP_From_Malware_Domain.py](https://github.com/Arnoise/SOC-Automatizado/raw/main/IP_From_Malware_Domain.py)

Y ya por último el evento:

![Sin título](https://github.com/user-attachments/assets/f181e692-305c-495b-8655-93eb08da412f)

Aquí adjunto el "Body": ⬇️ [MISP_Event_Malware](https://github.com/Arnoise/SOC-Automatizado/raw/main/MISP_Event_Malware.txt) | ⬇️ [MISP_Event_Phishing](https://github.com/Arnoise/SOC-Automatizado/raw/main/MISP_Event_Phishing.txt)

Estos eventos se generan siguiendo las instrucciones de MISP, las cuales, exigen una serie de “tags” para clasificar cada incidencia. Nosotros en este caso, automatizamos la creación de eventos, pero la publicación de estos la hacemos manual.