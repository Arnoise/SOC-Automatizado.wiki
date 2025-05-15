Para obtener la información de cada herramienta que poseemos, hice un script en Python para cada una de ella.

El funcionamiento de cada uno es bastante similar, todo se resume en el uso del API, por lo que podemos comunicarnos con la herramienta de manera gratuita y hacer las peticiones que queramos. De esta manera, conseguimos la información.

Acostumbran a seguir el siguiente patrón: autenticación/obtención de credenciales (token), llamada para la obtención de incidencias (logs) basadas en una búsqueda con filtros, separación de incidencias para obtenerlas de manera individual, procesado para obtenerlo en un formato json en el que se le añaden los siguientes labels:

        "tool": en el que se especifica la herramienta que es.
        "organization": en el que se especifica la organización a la cual pertenece el log.
        "date": la fecha del log.
        "time": la hora en tiempo local, ya que se almacenan en formato CES.

Esto nos sirve para poder organizar mejor los logs, luego veremos por qué los añado.

Por último, se envían dichos logs a través de un socket UDP al servidor Graylog.

Los scripts están programados para que se ejecuten cada 5 minutos. Para ello, lo añadí en crontab de la siguiente manera (sudo crontab -e):
![Sin título](https://github.com/user-attachments/assets/965181b0-745a-4535-9425-362082053712)

También añado una tubería para que, al ejecutarse los scripts, se generen archivos logs para poder monitorizar si funciona o no. Hay que recalcar que, si quieren ver el contenido del log, no se les ocurra usar “cat”. Yo uso tail -f <archivo.log> para verlo en directo digamos. Pero, si queremos ver mas líneas, lo podemos especificar con tail -n <nº de líneas> <archivo.log>, con esto, podremos especificar cuantas líneas queremos ver desde la última, para no cargar todo el archivo ya que puede ser muy largo y tardaría un montón en cargarse.

Ahora vamos a repasar qué hace cada script. No sin antes recomendar seguir un orden para poder recordar donde están y qué hace cada uno. Yo lo tengo así:
![Sin título](https://github.com/user-attachments/assets/290437ed-6d64-4ec2-8f2c-72f30d7647f7)

Me parece que los scripts se explican bastante bien por lo que creo que se pueden entender si se conoce un poco del lenguaje Python. Por lo que me centraré en mostrar pequeños detalles que quizás si necesiten de una explicación por la manera que tiene Cisco de hacer las cosas. Vamos allá.

---

### ⬇️ [UMB_to_SIEM.py](https://github.com/Arnoise/SOC-Automatizado/raw/main/UMB_to_SIEM.py)

En la siguiente línea:
logs_url = 'https://api.umbrella.com/reports/v2/activity?from=-5minutes&to=now&limit=4999&verdict=blocked&policycategories=65,64,150,110,61,66,67,108,68,109&timezone=EUROPE%2fMADRID'
Podemos ver cómo se hace la búsqueda de incidencias. Para obtener las ID de los policy categories, lo hize de la siguiente manera:

Primero en Activity Search dentro de Reporting en Umbrella, seleccionamos las categorías:
![Sin título](https://github.com/user-attachments/assets/e9d472ab-ed8f-4d6e-be0f-a8aedc8d717e)

Una vez hecho esto, de la url, sólo copiamos lo que vaya después de “activity?encodedFilters=” para luego aplicar los siguientes procesos (para ello uso cyberchef):
![Sin título](https://github.com/user-attachments/assets/28ee3952-ebab-4dc8-a339-12ded85471ce)
Y aquí los tenemos. Podemos modificar la búsqueda en Umbrella a nuestro gusto hasta que obtengamos los resultados que buscamos mandar al siem. Una vez hecho esto, se procesa la parte de la url, y lo pegamos en el script.

Para obtener las credenciales: ⬇️ [UMB_API.py](https://github.com/Arnoise/SOC-Automatizado/raw/main/UMB_API.py)

---

### ⬇️ [EDR_to_SIEM.py](https://github.com/Arnoise/SOC-Automatizado/raw/main/EDR_to_SIEM.py)

Aquí otra vez nos encontramos con las categorías por las que queremos filtrar. Esta vez, volvemos a especificar los tipos de eventos por los cuales queramos filtrar:
![Sin título](https://github.com/user-attachments/assets/0d929e46-cf4e-492c-8c5c-dcf727aa3211)

En la url, encontraremos los “tid”:
![Sin título](https://github.com/user-attachments/assets/d3152630-e0b3-4a5a-8345-bbc7e06b5302)

Esta vez solo hará falta aplicar un URL Decode. Lo mismo, aplicamos los filtros que queramos para crear la búsqueda con los incidentes que queramos mandar al siem y listo.

Para obtener las credenciales: ⬇️ [EDR_API.py](https://github.com/Arnoise/SOC-Automatizado/raw/main/EDR_API.py)

---

### ⬇️ [MER_to_SIEM.py](https://github.com/Arnoise/SOC-Automatizado/raw/main/MER_to_SIEM.py)

En este lo único que hice diferente, fue agrupar los eventos por “signature” y “message”, ya que, de no hacerlo, se reportan un montón de eventos.

Para obtener las credenciales: ⬇️ [MER_API.py](https://github.com/Arnoise/SOC-Automatizado/raw/main/MER_API.py)

---

### ⬇️ [DUO_to_SIEM.py](https://github.com/Arnoise/SOC-Automatizado/raw/main/DUO_to_SIEM.py)

En este script lo más curioso, es que no pude programarlo cada 5 minutos. Lo que tuve que hacer es programar que se ejecutara cada 5 minutos, pero hacer una búsqueda de todos los eventos habidos hace 7 minutos. No se por qué motivo, al hacer la petición por api, hay un delay de 2 minutos entre que sucede un evento y aparece en la petición de búsqueda por API.

Para obtener las credenciales: ⬇️ [DUO_API.py](https://github.com/Arnoise/SOC-Automatizado/raw/main/DUO_API.py)