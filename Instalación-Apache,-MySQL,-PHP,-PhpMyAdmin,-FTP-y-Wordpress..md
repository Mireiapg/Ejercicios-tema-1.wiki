##**1- Instalación Apache** 
Para empezar la instalación en nuestra máquina virtual, primero pondremos los siguientes comandos en Ubuntu:  
· Para refrescar el listado de paquetes: **sudo apt-get update**  
· Después Upgrade para instalar los nuevos paquetes actualizados: **sudo apt-get upgrade**  
· Después de haber actualizado los paquetes, nos disponemos a instalar Apache con el siguiente comando: **sudo apt-get     install apache2**    
Para comprobar que apache se ha instalado correctamente en nuestro servidor Ubuntu, vamos ir a nuestro navegador, y en la barra de dirección ponemos la ip que tenemos en el servidor. Para ver la ip que tenemos asignada, pondremos lo siguiente ifconfig y nos aparecerá la configuración ip de nuestro servidor, saldrá algo así  
![imagen](http://grabilla.com/0511b-cb292900-53ea-413c-b9e2-3f29fc4edebf.png)  

Una vez sabemos la ip que tenemos la pondremos en el navegador y nos llevará a la página siguiente:   
![imagen](http://grabilla.com/0511b-c798e0a3-ca71-45aa-b6f3-e1ffefd02ba9.png)  


##**2- Instalación MySQL**  
Para instalarlo, iremos a nuestro servidor y pondremos el siguiente comando: **sudo apt-get install mysql-server**  
Nos pedirá la contraseña de usuario y comenzará a instalar mysql en nuestro servidor.
Durante la instalación nos hará una pregunta que responderemos si y nos pedirá que creemos una contraseña para el usuario root.  
![imagen](https://camo.githubusercontent.com/84755231386825a621595fe6e9417184b23ab50b/687474703a2f2f67726162696c6c612e636f6d2f30353131382d39313936653532372d643839332d346231642d393064662d3930366636333639653935312e706e67)    


Acto seguido instalaremos la base de datos MYSQL con el siguiente comando: **$sudo mysql_install_db**  
Para asegurar la instalación pondremos el comando: **$sudo mysql_secure_installation**  
Nos hará una serie de preguntas que tendremos que contestar:    

-Change the root password? [Y/n]= ¿Cambiar la contraseña root? [Y/n] N  
-Remove anonymous users? [Y/n]= ¿Quitar a los usuarios anónimos? Y  
-Disallow root login remotely? [Y/n]= ¿Prohibir el login remoto del root? Y  
-Remove test database and access to it?[Y/n] ¿Quitar la base test y su acceso? Y  
-Reload privilege tables now? [Y/n]= ¿Re cargar los privilegios? Y  

Si todo esta correcto, saldrá algo así:  
![imagen](https://camo.githubusercontent.com/f1d5ba9f094279390f226717e00b4c23f134b824/687474703a2f2f67726162696c6c612e636f6d2f30353131382d64343430623032382d306637642d343862342d616432362d3032633637636163343364632e706e67)  

Para salir de MYSQL simplemente pondremos quit.  

##**3. Instalación Openssh**    
Para instalar openssh en nuestro servidor, escribiremos el siguiente comando: **sudo apt-get install openssh-server**  

##**4. Instalación vsftpd**    

Para instalar utilizaremos el comando : **$sudo apt-get install vsftpd**  
Una vez instalado, lo configuraremos para que funcione. Primero haremos una copia de seguridad : ** sudo cp vsftpd.conf vsftpd.old **    
Una vez hemos hecho la copia, modificaremos el archivo vsftp.conf con el editor nano de ubuntu: **sudo nano vsftpd.conf** y modificaremos las siguientes lineas:   

anonimous_enable=NO * Hay que decirle que NO para deshabilitar usuarios anónimos  
write_enable=YES * Para que los usuarios puedan subir y descargar archivos  
local_umask=022 * Para que los usuarios vean solo su carpeta y no puedan navegar libremente por el sistema.  
chroot_local_user=NO * Nos ayuda a que cada usuario acceda solo a su carpeta personal  

Guardamos el nuevo archivo con CTRL-X y reiniciamos para que se activen los cambios.  

##**5. Instalación PHP5**    

Para instalar PHP en nuestro servidor pondremos el siguiente comando: **$sudo apt-get install php5 libapache2-mod-php5 php5-mcrypt**  
 
Ahora vamos a configurarlo, para ello vamos a abrir el archivo dir.conf que se encuentra en la ruta /etc/apache2/mods-enabled/ y lo modificaremos con el editor nano de la siguiente manera: **sudo nano /etc/apache2/mods-enabled/dir.conf** lo que hay que hacer es pasar el archivo  index.php al principio, delante de index.html  
 Para finalizar reiniciamos apache con **$sudo service apache2 restart**  


##**6. Instalación PhpMyAdmin**  
Para instalarlo en nuestro servidor pondremos: **$sudo apt-get install phpmyadmin**  

Nos dirá que le digamos para que servidor lo queremos, elegiremos apache pulsando espacio. Después nos preguntara si queremos configurar la base de datos con dbconfig y le diremos que si, pondremos una contraseña y ya estará instalado.  
 Por último  para activarlo pondremos el comando  **$sudo php5enmod mcrypt** y después reiniciamos apache2: **$sudo service apache2 restart**    

##**7. Instalación Wordpress  

Primero debemos descargar una versión de Wordpress.  

![imagen](http://grabilla.com/0511b-df84f78b-da54-4cf9-80ea-c7da370f05ba.png)  

Lo subiremos mediante el programa filezilla a una carpeta de que debemos crear en nuestro servidor /home/servidor-15 con el nombre de wordpress. Lo localizaremos en nuestra parte y la arrastraremos hasta la parte del servidor donde hemos creado el directorio wordpress.  

![imagen](http://grabilla.com/0511b-01fd68df-8add-48ba-8905-33dc28a13119.png)  

Una vez lo tenemos en nuestra carpeta, tenemos que copiarlo a su nueva ubicación con el siguiente comando (desde /home/servidor-4) **$sudo cp wordpress -r /var/www/html/**  

Ahora debemos crear con PhpMyAdmin una base de datos para poder utilizar wordpress y configurarla, en el cotejo elegiremos utf-8 spanish. En el navegador ponemos la ip/wordpress (192.168.1.40/wordpress) y nos pedirá unos datos, una vez rellenados ya podemos trabajar con Wordpress  

![imagen](http://grabilla.com/0511b-89946227-2a37-445c-8680-214823368c1a.png)