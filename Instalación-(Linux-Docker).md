Una vez ya tenemos los logs fuera de Graylog, podemos seguir con la creación del SOAR, con el cual, automatizaremos varios aspectos en relación con las incidencias. Hay que aclarar que, los logs de Graylog se extraen de esta manera, debido a que fue la única que encontré viable a través de las opciones que ofrece Graylog OPEN, que como indican, está bastante más limitado que la versión Enterprise (de pago).

 

Esta vez creé una máquina virtual con Ubuntu 20.04 en vSphere, porque voy a necesitar que esté encendida 24/7:

![Sin título](https://github.com/user-attachments/assets/aed23fbb-baa2-4564-a967-c9ccaa6053fb)

Una vez instalada y configurada la máquina, se procede con la instalación de Shuffle. Como es una instalación relativamente sencilla, dejo la guía del propietario:

https://github.com/shuffle/shuffle/blob/main/.github/install-guide.md

 

Antes de la instalación, hay que asegurarse de que tengamos Docker Engine instalado y actualizado en nuestra máquina:

https://docs.docker.com/engine/install/ubuntu/