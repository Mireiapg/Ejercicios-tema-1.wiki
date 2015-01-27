**1- Instalación Apache**  
Para empezar la instalación en nuestra máquina virtual, primero pondremos los siguientes comandos en Ubuntu:  
· Para refrescar el listado de paquetes: **sudo apt-get update**  
· Después Upgrade para instalar los nuevos paquetes actualizados: sudo apt-get upgrade  
· Después de haber actualizado los paquetes, nos disponemos a instalar Apache con el siguiente comando: sudo apt-get     install apache2    
Para comprobar que apache se ha instalado correctamente en nuestro servidor Ubuntu, vamos ir a nuestro navegador, y en la barra de dirección ponemos la ip que tenemos en el servidor. Para ver la ip que tenemos asignada, pondremos lo siguiente ifconfig y nos aparecerá la configuración ip de nuestro servidor, saldrá algo así  
![imagen](http://grabilla.com/0511b-cb292900-53ea-413c-b9e2-3f29fc4edebf.png)  

Una vez sabemos la ip que tenemos la pondremos en el navegador y nos llevará a la página siguiente:   
![imagen](http://grabilla.com/0511b-c798e0a3-ca71-45aa-b6f3-e1ffefd02ba9.png)  


**2- Instalación MySQL**  
Para instalarlo, iremos a nuestro servidor y pondremos el siguiente comando: sudo apt-get install mysql-server  
Nos pedirá la contraseña de usuario y comenzará a instalar mysql en nuestro servidor.
Durante la instalación nos hará una pregunta que responderemos SI y nos pedirá que creemos una contraseña para el usuario root.  