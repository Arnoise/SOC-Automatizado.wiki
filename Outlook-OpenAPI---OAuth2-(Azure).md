Primero de todo hay que descargarse el OpenAPI de Outlook y añadirlo como aplicación, ya que, la que hay en Shuffle me daba problemas y estaba muy limitada.

Primero hay que descargarse el archivo de la siguiente URL:

[Proyecto Outlook OpenAPI](https://raw.githubusercontent.com/korteke/blog-post-artifacts/54fbc7372202fc5080f424fbd3ba7cb5fba6c1c1/2023-06-19_phishing/outlook_office365_v2.yaml)

Para añadir la aplicación, hay que subir el archivo descargado previamente:
![imagen](https://github.com/user-attachments/assets/0c3b1120-9828-4846-823f-c7c0c6c48b19)
![Sin título](https://github.com/user-attachments/assets/88743122-d45c-43a9-af01-0733e543eb59)

Luego podremos editar el logo, el nombre y la descripción. A parte de las peticiones que se pueden hacer y demás (lo veremos mas adelante):
![Sin título](https://github.com/user-attachments/assets/4f836ede-5092-4479-9cf4-9d4087d2f670)

Una vez con la aplicación creada, deberemos autenticarnos de modo que podamos usar la API de Outlook. Para ello, deberemos registrar la aplicación en el portal Azure. Yo seguí la siguiente guía y no tuve problema:

[Guía oficial para integrar Outlook en Shuffle](https://shuffler.io/apps/Outlook_Office365/integrations/Shuffle)

Como pequeño apunte, en la Redirect URI, tenéis que poner “https://<server_ip>:3443/set_authentication” si lo ejecutáis en local. En caso de usar Shuffle en la nube, lo que pone en la guía sirve.

Ahora que tenemos la aplicación activada y funcionando con nuestras credenciales, ya podremos acceder a los correos que recibimos de Graylog. Pero, antes debemos saber el ID de las carpetas que hemos creado. Para ello vamos a usar lo siguiente:
![Sin título](https://github.com/user-attachments/assets/87ad19f8-73e3-4a3f-87f2-30679b2f80e8)

Pongo "$skip=10" para que se salte los 10 primeros folders, ya que solo muestra los 10 primeros (por orden de aparición en Outlook). Lo más seguro es que no os salga esta opción, ya que la he añadido yo. Para hacerlo, tenéis que ir a la aplicación y editarla:
![Sin título](https://github.com/user-attachments/assets/fcfddd03-1c1e-4e0a-b983-64daed526aed)

Luego, hay que buscar la petición que queramos editar y añadimos la nueva query:
![Sin título](https://github.com/user-attachments/assets/8ffa7644-082a-4857-b120-f92c55e7cdab)

Aquí yo puse esta query, aunque podéis añadir las que queráis siempre y cuando sean compatibles con la API de Outlook.

Bien, una vez le demos al botón de play, si todo es correcto, nos dará status 200 y podremos ir desplegando hasta dar con la carpeta de la que queramos sacar los mails:
![Sin título](https://github.com/user-attachments/assets/881dc292-c7c6-4a91-97f5-cef404a65e12)

Con esta información, podremos comenzar a editar el Workflow. Si tenéis diferentes carpetas para organizar cada herramienta, tomar nota de cada una de ellas con su respectivo ID.