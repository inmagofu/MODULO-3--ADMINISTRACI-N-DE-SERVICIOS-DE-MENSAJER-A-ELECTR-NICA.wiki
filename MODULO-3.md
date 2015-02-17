
# 1--Diferencia entre SMTP Y POP,POP3, IMAP características de cada uno, ventajas y desventajas,enlaces a páginas o videiosde interes. 

# DEFINICIÓN

# SMTP

Es el protocolo estándar de Internet para el intercambio de correo electrónico y responde a las siglas de Protocolo Simple de Transmisión de Correo (Simple Mail Transfer Protocol).
Para ser un poco más claro, usted al momento de enviar un correo electrónico utiliza como medio un servidor SMTP que es el encargado de hacer llegar el correo a su destino, lo podemos comparar con el servicio postal, para hacer entrega del correo necesitamos de tres datos importantes el origen, el destino y el medio que es el servidor SMTP.

En el caso del SMTP, su función es permitir que un cliente se comunique con un servidor, posibilitando que el cliente envíe un correo a uno o más receptores. El SMTP  trabaja con líneas de texto para brindar las instrucciones necesarias.
Cuando una persona envía un correo electrónico a través de este protocolo, lo que ocurre es que el cliente de correo (como Outlook Express o Mozilla Thunderbird) presenta el mensaje en cuestión a un servidor de correo a través del SMTP. El servidor envía el mensaje al Mail Transfer Agent (MTA), que apela al Domain Name System (DNS) para buscar el registro MX. Cuando éste acepta el correo, lo deriva a su vez a un Mail Delivery Agent (MDA), que puede volver a recurrir al SMTP para entregarlo al servidor de correo. Mediante el IMAP, finalmente, el usuario receptor puede recuperar el mensaje en su cliente de correo electrónico.

# POP

Cuando revisas tu email con una conexión POP, los nuevos mensajes se descargan en tu ordenador y se borran del servidor.
 
* Acceso: puesto que tus emails se han guardado en tu equipo, si quieres acceder a ellos, debes hacerlo desde tu PC.
 
* Almacenamiento: no tienes por qué preocuparte del almacenamiento online. Tus mensajes se guardan en tu equipo, por lo que puedes descargar tantos mensajes como pueda almacenar tu equipo.
 
* Copia de seguridad: es aconsejable instalar un sistema de copia de seguridad efectivo en tu equipo por si necesitas recuperar emails perdidos o eliminados.
 
* Conexión a internet: necesitas conexión a internet para descargar los emails, pero posteriormente podrás ver tus mensajes offline (es decir, sin conexión a internet).

# POP3

POP3 es el protocolo de comunicaciones más extendido para leer correo electrónico y responde a las siglas Post Office Protocol.
Las cuentas de mail tipo POP3 permiten:
Descargar toda la información en el disco duro del cliente (el programa de lectura de correo, Outlook, Eudora, etc..), de forma que el servidor no retenga ninguna copia de los mensajes.
Descargar toda la información en el disco duro del cliente y que el servidor mantenga copia de los mensajes. Esta modalidad permitirá descargar el mail en todos los clientes en los que tengas configurada la misma cuenta.
Los servidores POP3 (Protocolo de oficina de correos 3) retienen los mensajes de correo electrónico entrantes hasta que el usuario compruebe su correo y entonces los transfieren al equipo. POP3 es el tipo de cuenta más habitual para el correo electrónico personal. Normalmente, los mensajes se eliminan del servidor después de comprobar el correo.

# DIFERENCIAS VENTAJAS Y DESVENTAJAS

IMAP y POP3: 

VENTAJAS

Comunicación bidireccional entre el servidor de correo y el cliente de correo electrónico, lo que permite que varios dispositivos trabajen con una misma cuenta viendo los cambios realizados por todos
Los correos están en todo momento en el servidor, por lo que se puede acceder a ellos desde cualquier lugar, teniendo un dispositivo con acceso a internet
En caso de una avería en el ordenador en el que esté configurado el buzón, o si por cualquier razón se elimina la cuenta, siempre es posible recuperar los correos
Al no descargarse los correos directamente en el dispositivo que accede al servidor de correo no consume espacio local
Es posible gestionar carpetas locales y archivos desde el servidor
Permite la búsqueda de mensajes por medio de palabras claves


DESVENTAJAS

No es posible acceder a los correos sin acceso a internet
En caso de hacer un uso intensivo del servicio de correo, es necesaria una gran cantidad de espacio de almacenamiento en el servidor
Las carpetas que se hayan creado con IMAP no podrán ser leídas usando POP (la única excepción es la carpeta de la Bandeja de entrada)


Recomendamos usar SMTP. Este es el protocolo apropiado para recibir correo. Si tiene una línea permanente o un router de marcado bajo demanda, use SMTP. POP3 fue diseñado solo para los clientes de correo electrónico, no para que los servidores de correo recuperasen el correo.
Sin embargo, en algunos casos podría no tener esta opción y tendría que usar POP3 para descargar su correo.
Usando POP3 para recibir correo



#  2-DEFINIR LAS CARACTERÍSTICAS PRINCIPALES DE LOS SERVIDORES DE CORREO MICROSOFT EXCHANGE,EXIM,QMAIL Y SENDMAIL, TENIENDO EN CUENTA LOS SIGUIENTES ASPECTOS:
 Seguridad
 Rendimiento
 Sencillez configuración 
 Interacción con bases de datos
 Integración con smtp
 Documentación disponible 
 Tamaño comunidad

Microsoft Exchange:
Exchange es un servidor de comunicación basado en el correo electrónico de colaboración empresarial. Las licencias de Exchange se pueden adquirir en Microsoft y sus distribuidores.

Exim/sendmail:
Hay ya una gran cantidad de programas de transporte de correo para sistemas Unix. Uno de los más conocidos es sendmail, desarrollado por Eric Allman en la Universidad de California, en Berkeley. GNU/Linux también usa Exim, escrito por Philip Hazel de la Universidad de Cambridge.
Comparado con sendmail, Exim es bastante joven. Para la gran mayoría de los sitios con requerimientos de correo electrónico, sus capacidades son muy parecidas.
Ambos admiten un conjunto de ficheros de configuración que deben ser adaptados a cada caso particular. Aparte de la información que se necesita para hacer funcionar el subsistema de correo (como puede ser el nombre de la computadora local), hay muchos más parámetros que deben ajustarse.





# 3-QUÉ SON LOS WEBMAIL? ENUMERA LOS MÁS CONOCIDOS

Webmail, correo electrónico de sitio web, correo basado en web o correo web, es un servicio que permite acceder a tu cuenta de correo electrónico a través de una página web utilizando un navegador y sin descargar los mensajes al propio ordenador.

Este servicio es muy útil, ya que puedes leer, enviar y organizar tu correo electrónico desde cualquier ordenador, desde cualquier parte del mundo, con conexión a Internet.

La privacidad de los usuarios de webmail se lleva a cabo mediante la utilización de nombres de usuario y contraseña únicos.

Los principales servidores de webmail son:

hotmail
gmail
yahoo

Un estudio realizado este mes muestra la clasificación y ranking de los webmails en todo el mundo. Yahoo sigue aún por delante de Outlook y Hotmail.
 
Ranking Top 10 de los webmails más utilizados por los particulares:

Webmail	
Cuota de Mercado
Yahoo! Mail	
29%
OutlookOutlook 2003 y Outlook 2007	
27%/ 14% / 13%
Hotmail	
25%
Apple Mail	
4%
Gmail	
4%
Comcast	
3%
AOL Mail	
3%
Thunderbird	
2%
Windows Live Mail (Desktop)	
2%
iPhone	
1%
 
Ranking Top 10 de los webmails más utilizados por los profesionales:

Webmail	Cuota de Mercado
OutlookOutlook 2003 y Outlook 2007	
36%/ 29% / 7%
Hotmail	
33%
Yahoo! Mail	
14%
Gmail	
6%
Apple Mail	
4%
Windows Live Mail (Desktop)	
3%
Thunderbird	
2.4%
iPhone	
1.3%
Lotus Notes	
0.2%
AOL Mail	
0.1%

Este ranking de Webmail confirma que es muy importante enviar un email de prueba en Yahoo, Hotmail y Outlook antes de enviar una campaña de email marketing, para asegurar que nuestro email se ve correctamente y atraviesa los filtros Anti-spam.







