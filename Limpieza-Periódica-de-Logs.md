Una vez lo terminé todo y lo testeé bajo una gran carga de incidencias, me di cuenta de que en el servidor donde estaba alojado Shuffle, había algo que estaba ocupando mucho espacio en el disco desde que había puesto en marcha todo. Resulta que, Shuffle, por defecto, no borra la cache (registros) de cada ejecución de un Workflow, por lo que, si estamos ejecutando varios cada pocos segundos, puedes acabar con un tamaño de cache considerable.

Se pueden monitorizar los índices accediendo a la siguiente URL:
![Sin título](https://github.com/user-attachments/assets/65815b3e-65cf-4589-8bb8-56cdc1711ffb)

Subrayo el índice que guarda las ejecuciones de los workflows. Este es el que puede crecer de manera desmesurada si no se elimina manualmente (en mi caso, lo dejé unos pocos días y llegó a ocupar unos 4GB).

Se puede encontrar más información al respecto en el archivo “.env” que se encuentra dentro de la carpeta en la que se instaló Shuffle. En ella puedes encontrar el enlace a los índices que, en mi caso, usa OpenSearch y las credenciales para poder acceder:
![Sin título](https://github.com/user-attachments/assets/87800b93-7aff-4d9c-b9d0-4ef5e343aea8)

Ahora creamos el script y lo programamos para que se ejecute a las 02:00 AM cada 3 días usando crontab:
Adjunto script: ⬇️ [clear_shuffle_cache.sh](https://github.com/Arnoise/SOC-Automatizado/raw/main/clear_shuffle_cache.sh)

![Sin título](https://github.com/user-attachments/assets/6f17fed3-fd9a-40d1-8f91-89aaad688199)

Además, al hacer la instalación por Docker, éste también guarda los logs y puede llegar a ocupar mucho:
![Sin título](https://github.com/user-attachments/assets/2ee08dd5-7035-4e3b-b731-cd2657697ca9)

Estos son los archivos que causan que el disco se llene:
![Sin título](https://github.com/user-attachments/assets/08577661-62ee-4069-a316-a369b21b28d5)

Con el siguiente comando (esta acción no es peligrosa) que se pude programar con crontab mismamente, para que se ejecute cada hora, y así evitar que el disco se llene:
![Sin título](https://github.com/user-attachments/assets/365a7a73-b34a-4a7c-b0f7-458a8d2d7c15)

![Sin título-1](https://github.com/user-attachments/assets/fdaad4f9-2f31-46d0-b286-75bf29a75210)
