Otra vez, instalo la OpenAPI oficial de, en este caso, Jira, de la siguiente URL:

[Jira OpenAPI](https://dac-static.atlassian.com/cloud/jira/platform/swagger.v3.json?_v=1.7816.0-0.1322.0)

E instalamos la aplicación tal y como hemos mostrado anteriormente (Capítulo 3).

Luego necesitaremos de un usuario con una llave API. Para ello hay que acceder a la siguiente URL e ingresar con el usuario con el cual vamos a interaccionar en Jira (hay que crear una cuenta previamente si no se dispone de ella):

[Jira API Tokens](https://id.atlassian.com/manage-profile/security/api-tokens)

En esta página crearemos un token que nos servirá para el proceso de autenticación de la OpenAPI de Jira. Y para crear el ticket, adjunto uno a modo de ejemplo:
![Sin título](https://github.com/user-attachments/assets/8530fc54-2366-4a8e-81f3-fc28fcca400d)

Aquí es donde empieza la parte de la lógica en Jira. Debido a que me gustaba mucho la manera en la que podía ver los eventos en el SIEM (a modo de dashboard con las columnas que quisiera), quería hacer algo parecido en Jira, pero, juntando incidencias de varias herramientas. Es por eso que añadí 6 “customfield”. En estos presento 6 variables que cambian en función de la incidencia. Esto, también nos servirá para poder agrupar tickets en Jira (más adelante muestro el script que se encarga de ello).

<html><body>
<!--StartFragment--><p id="bkmrk-aqu%C3%AD-hago-una-peque%C3%B1" style="text-align: justify;">Aquí hago una pequeña tabla a modo de ejemplo, para mostrar cómo lo hice yo:</p>

ID field | Nombre field | Ticket Umbrella | Ticket DUO | Ticket Secure Endpoint (AMP)
-- | -- | -- | -- | --
customfield_10178 | VAR_1 | Herramienta UMB | Herramienta DUO | Herramienta EDR
customfield_10179 | VAR_2 | Organización Orbe | Organización Orbe | Organización Orbe
customfield_10180 | VAR_3 | Usuario ejemplo@orbe.es | Usuario eorbe | Host PC-ORBE
customfield_10181 | VAR_4 | Dominio ejemplo_mal.com | Aplicación Microsoft RDP | Detección malware.exe
customfield_10182 | VAR_5 | Categoría Malware | Razón Contraseña invalida | Categoría Amenaza detectada
customfield_10183 | VAR_6 | Fecha 2025-04-10 | Fecha 2025-04-10 | Fecha 2025-04-10

<!--EndFragment-->
</body>
</html>

Así se vería un ejemplo (en este caso estoy usando la aplicación “[Sheets](https://marketplace.atlassian.com/apps/1224710/jxl-sheets-hierarchy-structure-sum-up-time-in-status-table?tab=overview&hosting=cloud)” ya que esta nos permite colapsar tickets relacionados, lo cual veremos más adelante):
![Sin título](https://github.com/user-attachments/assets/9c60699e-e95f-4364-a814-346c89827f07)

(La aplicación es gratuita siempre y cuando no superemos los 10 usuarios en Jira).

De este modo, de un vistazo, podemos ver el contenido del ticket sin tener que acceder a él. Dentro del ticket añado un pequeño resumen a modo de descripción para dar más contexto (añado la hora la que sucedió la incidencia, por ejemplo):
![Sin título](https://github.com/user-attachments/assets/ac3e3b26-65d2-4d62-a0c1-5281740db6a6)

A parte, también añado los resultados previos que obtuvimos con la petición a Virustotal (esto me sirve para saber si el dominio es accesible y qué reputación tiene).

---

### Crear Campos Personalizados en Jira

Para poder aplicar esta configuración, deberemos primero crear campos personalizados en Jira. Para ello, tendremos que ir a la configuración del sistema:
![Sin título](https://github.com/user-attachments/assets/6eaf9505-4bd9-468a-a14e-d7c055cabcab)

Y en la en la configuración, del desplegable, seleccionamos “Actividades” y luego “Campos personalizados”:
![Sin título](https://github.com/user-attachments/assets/0af78eee-108b-43fa-8391-1995af2503a2)

A la hora de crear el campo, yo elegí la opción de “Párrafo (admite texto enriquecido)”. Esta es la opción mas útil en este caso, ya que nos permitirá tener valores con caracteres especiales:
![Sin título](https://github.com/user-attachments/assets/79188283-9264-4f6d-95cd-15ee5066b19d)

Luego añadimos nombre y descripción. Importante que, una vez creado, lo busquemos y accedamos a él para obtener su id (aparece en la URL):
![Sin título](https://github.com/user-attachments/assets/1aff72b1-fdf4-4322-8a45-fe757eb0caeb)

![imagen](https://github.com/user-attachments/assets/bc818900-afcd-420b-960b-be8da46fd333)

---

### Agrupación de Eventos Duplicados

Por último, quise agrupar eventos idénticos. Para ello hice el siguiente script en python: ⬇️ [Link_Related_Issues.py](https://github.com/Arnoise/SOC-Automatizado/raw/main/Link_Related_Issues.py)

En este script defino las variables por las cuales hará una búsqueda en el propio Jira usando la API. Si encuentra una incidencia que hace match (lo ordeno de mas antiguas a mas recientes), relaciona ésta con la nueva usando “relates to” (id= 10003) y actualiza el estado de la nueva incidencia para copiar el estado en el que se encuentra el ticket padre. Para así, la mas antigua sea la incidencia padre, y las nuevas que coinciden con la más antigua, los hijos.

Esto hará que, en conjunción con la aplicación Sheets de Jira, se vea más ordenado:
![Sin título](https://github.com/user-attachments/assets/410c72ba-3d9c-4cff-9777-26b28fcdb028)

![Sin título-1](https://github.com/user-attachments/assets/beee94bf-ddd5-4e02-8734-f3d8a9ff3467)

Para hacer que “Sheets” agrupe los incidentes por “relates to”:
![Sin título](https://github.com/user-attachments/assets/3af5c694-dc22-41f2-8778-cc7a3954c5dd)
