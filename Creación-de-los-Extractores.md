Debido al input que hemos creado, los mensajes, aunque están en formato "json", Graylog los interpreta en formato texto plano, como dice el input. Para solventar dicho problema hay que crear dos extractores:
![Sin título](https://github.com/user-attachments/assets/9ec5dc95-769e-410a-8327-518d6c67af74)

Para poder crear un extractor, primero deberemos haber recibido mensajes previamente, por eso he explicado antes cómo generar eventos antes de explicar este paso.

El primero que vamos a crear, es una copia del mensaje. Esto lo hago porque en un tipo de eventos, al aplicar el segundo extractor que voy a explicar después, el mensaje original desaparecía, por lo que creo una copia, y, sobre esta copia, ejecutaremos el segundo extractor.

Para crear el primero (la copia del mensaje original), debemos crear un extractor, cargar un mensaje, elegir el campo que queramos copiar (solo habrá uno, que es el “message”):
![Sin título](https://github.com/user-attachments/assets/b6c59e16-ded7-404c-be96-9c7927015719)

![Sin título-1](https://github.com/user-attachments/assets/7e5735da-8240-4cae-a969-6f61e508e7c5)

Una vez aplicado este extractor, deberemos esperar a que salgan mensajes con el extractor aplicado, para que, al crear el segundo extracto (un json parser), lo podamos aplicar sobre este nuevo field:
![Sin título](https://github.com/user-attachments/assets/52e5963e-843b-4a1d-bcd4-33b4e5578167)

Yo dejé todo por defecto, se pude probar el extractor para ver si funciona:
![Sin título](https://github.com/user-attachments/assets/d4bfab82-b13b-4a07-871d-8af682dbf840)

Esto nos permitirá un mundo de opciones que vamos a desarrollar a continuación. Gracias a que ahora los mensajes contienen "labels" y valores en ellos, Graylog los puede ordenar mas detalladamente, lo cual nos será muy útil.