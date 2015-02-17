1.-Diferencia entre SMTP y POP, POP3, IMAP características de cada uno, ventajas y desventajas, enlaces a paginas o vídeos de interés.

**SMTP**  
El protocolo SMTP (Protocolo simple de transferencia de correo) es el protocolo estándar que permite la transferencia de correo de un servidor a otro mediante una conexión punto a punto, funciona en linea. El protocolo SMTP funciona con comandos de textos enviados al servidor SMTP. A cada comando enviado por el cliente le sigue una respuesta del servidor SMTP compuesta por un número y un mensaje descriptivo.   

-Ventajas de usar SMTP  
Es un protocolo de servidor, no de cliente  
Le permite crear un número ilimitado de direcciones de correo electrónico en su servidor de correo, sin tener que preocuparse acerca de los alias, etc.  
-Desventajas de usar SMTP  
Necesita una IP publica  

**POP**  
Uno de los protocolos utilizados por clientes de email (Windows Mail, Outlook, etc) para recibir mensajes en el servidor de email. Los mensajes son transferidos desde el servidor hacia la computadora local cuando el usuario se conecta al servidor. Después de recibir los mensajes, la conexión puede interrumpirse, procediéndose a la lectura de los mensajes sin necesidad de continuar conectado al servidor.   

-Ventajas de usar POP  
Poder utilizar un programa especializado en la gestión de correos para descargarlos a la computadora y poder leerlos posteriormente, aún sin tener conexión a internet.  
No es necesario tener un gran espacio de almacenamiento en nuestro servidor de correo, ya que todo se descarga a la computadora   

-Desventajas de usar POP  
Si la computadora donde están almacenados los correos descargados se daña, es extraviada o robada también se pierden los correos  

**POP3**  
Es un protocolo de acceso a los mensajes almacenados en el servidor sencillo y agil. El cliente se conecta al servidor y descarga los mensajes recibidos recientemente, almacenandolos en el ordenador personal del usuario. Los mensajes descargados se eliminan del servidor, excepto que el usuario haya indicado lo contrario.  

-Ventajas de usar POP3

Los mensajes, así como su clasificación en carpetas se almacenan en nuestro ordenador. Su lectura y gestión puede hacerse sin estar conectado al servidor.  
Al eliminar los mensajes descargados, nuestro buzón no crecerá de forma indefinida, lo cual evitará la saturacirón de nuestra cuenta y el acceso será mas ágil.    
La ventaja principal que tiene este protocolo es que carpetas, mensajes, etc. se guardan en nuestro ordenador personal, con lo que nos permite leer el correo recibido sin estar conectado a la red. Además, liberamos espacio en nuestro buzón residentes en el servidor.  
Es el más extendido (prácticamente todos los clientes de correo lo soportan) y es el ideal para conectarse siempre desde un mismo ordenador. En la Universidad de Zaragoza, un 50% de las conexiones se hacen utilizando el protocolo POP3.  

-Desventajas de usar POP3   
 
Todas las operaciones se realizan en el equipo local, excepto la descarga de mensajes. En el servidor no quedarrá reflejado ninguna acción sobre los mensajes.  
Si los mensajes se descargan desde un ordenador (en el trabajo, por ejemplo), no estarán disponobles para su descarga desde otro (en casa, por ejemplo)  
Las copias nocturnas realizadas de los buzones de correo solamente contienen los mensajes residentes en el servidor en el momento de hacer la copia. No se incluye aquellos mensajes que se han ido descargando a lo largo del día.  
El cliente solamente tiene acceso al buzon de entrada (Inbox), quedando inaccesibles todas las demas carpetas que pudiran haberse creado (carpeta spam, por ejemplo)  
Si alguien tiene acceso a nuestro ordenador, tendrá acceso también a nuestra correspondencia.  
Para poder descargar los mensajes desde varios ordenadores, podemos configurar los clientes para que dejen copia en el servidor. Pero corremos el riesgo de acumular mensajes de forma indefinida, ocupando espacio y ralentizando el acceso.  
 