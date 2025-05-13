En este caso he hecho la instalación en un Ubuntu 20.04 en AWS (hay que tener en cuenta que esto es lo único que cuesta dinero de todo lo descrito a continuación, pero, de hacerse en local, sería totalmente gratuito, ya que, en AWS, pagas por el tipo de máquina y sus prestaciones, en este caso una “m5.large”, la mas baja que se requiere para ejecutar Graylog).

Para crear la máquina, vamos al menú de EC2 en AWS, y vamos a “Instances” > “Instances”, luego Launch instances:
![Sin título](https://github.com/user-attachments/assets/bc6c6c5c-c729-4bc3-89d6-6b7aa04218e2)

Y elegimos la siguiente máquina:
![Sin título](https://github.com/user-attachments/assets/3680a572-d9ac-4cc8-93c2-fa56c66b808c)

Para lo demás hay que elegir el tamaño de disco que dependerá de la cantidad de logs que tengamos.

Es importante recalcar que, para poder acceder posteriormente a la máquina a través de portal web, deberemos crear una “Public IPv4 address”, lo cual cuesta dinero y en AWS se muestra como Elastic IPs, las cuales podemos crear y asignar desde el menú de AWS de EC2:
![Sin título](https://github.com/user-attachments/assets/486cc72d-4359-4782-b130-072c64c05991)

Al asociar una IP a nuestra máquina, ya podremos acceder a ella. Para aumentar la seguridad, podemos especificar que sólo se pueda acceder a dicha maquina desde la red de nuestra organización. Para ello hay se puede acceder a la pestaña "Security" de nuestra estancia, en la que podremos especificar varias reglas a modo de firewall:
![Sin título](https://github.com/user-attachments/assets/9a9c2a0e-c1e1-40c5-bcfa-09d6460d03d3)

A continuación, con la maquina ya creada y funcional, deberemos instalar Graylog OPEN.

La documentación oficial está muy bien y al seguirla no me dio ningún problema en ninguna ocasión, por lo que pongo la URL aquí:

[Ubuntu Installation](https://go2docs.graylog.org/current/downloading_and_installing_graylog/ubuntu_installation.htm)