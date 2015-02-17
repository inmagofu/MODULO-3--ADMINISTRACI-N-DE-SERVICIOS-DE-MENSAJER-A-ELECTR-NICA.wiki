
# 1--Diferencia entre SMTP Y POP,POP3, IMAP características de cada uno, ventajas y desventajas,enlaces a páginas o videiosde interes. 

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