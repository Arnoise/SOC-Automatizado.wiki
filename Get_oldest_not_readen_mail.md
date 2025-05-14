El primer paso, es obtener el correo más antiguo que no esté marcado como leído:
![Sin título](https://github.com/user-attachments/assets/d0ba686b-de92-4d10-a286-45eba35bbe47)

Las query que llevan el signo "$" delante, han sido creadas previamente como se muestra en el capítulo anterior.

Esto lo hago así porque quiero procesar los mensajes uno por uno. Y una vez procesado, se va a marcar como leído en el último paso del Workflow (voy a explicar cómo más adelante).

Y aquí viene el primer problema:
![Sin título](https://github.com/user-attachments/assets/cd27d332-daa5-4423-a561-23633370056e)

El "body" del correo, aparece codificado en "html", lo que destroza por completo la estructura "json" que habíamos conseguido anteriormente (Graylog).

Pero antes de seguir con la solución a este problema, introduciré las variables y condicionantes que podemos usar en Shuffle.

Para probar, añado un “repeat back to me”, que básicamente nos devuelve el valor que le especifiquemos:

![Sin título](https://github.com/user-attachments/assets/57ab2de6-cc72-44fa-b953-f0096160ddff)

En este caso, el “status” que nos devuelve la aplicación de Outlook al hacer la petición mencionada al inicio de este capítulo. La variable se puede autocompletar si le damos al botón “+”. Este abrirá un desplegable en el que encontraremos todas las aplicaciones conectadas previamente a dicho nodo, y todos los campos que podemos elegir (si mantenemos el ratón encima de cada campo, nos mostrará el valor de la última ejecución, así nos podemos hacer una idea de qué contienen).

Bien, una vez hecho esto, seleccionamos el “cable” que sale de este nodo al siguiente y le añadimos una condición:
![Sin título](https://github.com/user-attachments/assets/9fd3507f-af9b-481e-a04e-05167b427786)

En este caso, que la aplicación contenga como estatus 200, si no, no sigue con el Workflow.