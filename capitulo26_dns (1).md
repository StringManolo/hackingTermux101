## Capítulo 26: Protocolo DNS

Domain Name System (DNS) en español Sistema de nombres de dominio es el protocolo que se encarga de traducir los nombres de dominio que escribimos en el navegador (por ejemplo example.com) a las direcciones IP que utilizan los dispositivos para comunicarse entre ellos (por ejemplo 192.0.2.10). _Recuerda que un protocolo es un conjunto de reglas que definen la forma de comunicarse entre dos partes, lo vimos en el capítulo HTTP. Un nombre de dominio es el nombre con el que identificamos una web, como example.com. Y una dirección IP es el número que identifica a cada dispositivo conectado a una red, algo así como su número de teléfono._  
  
Las máquinas solo entienden de números (IPs) y a las personas se nos da mucho mejor recordar palabras. DNS es la agenda de contactos de internet. Cuando quieres llamar a tu madre no te sabes su número de memoria, buscas "Mamá" en la agenda y el móvil ya sabe a que número llamar. Con DNS pasa exactamente lo mismo, tu escribes example.com y el sistema busca cual es la IP de ese nombre.  
  
En el [Capítulo 25: Protocolo HTTP](#cap%C3%ADtulo-25-protocolo-http) usamos el comando `ncat example.com 80`. Antes de que ncat pudiese abrir el tunel con el servidor, alguien tuvo que decirle cual es la IP de example.com y ese alguien es DNS. Fíjate que DNS y la cabecera *Host* de HTTP trabajan juntos: DNS nos dice *a que IP* tenemos que conectar y la cabecera Host le dice al servidor *que web* de las que tiene alojadas es la que queremos.  

##### Conceptos básicos de redes
En este capítulo vamos a hablar de varias cosas que pertenecen al mundo de las redes. Antes de empezar vamos a explicar las que vas a necesitar, para que no te pierdas despues:  
  
- *Cliente y servidor*: El cliente es quien pide algo y el servidor quien se lo da. Cuando abres una web, tu móvil (o mas bien el navegador) es el cliente y el ordenador que tiene la web guardada es el servidor. Los servidores son programas que se quedan esperando a que alguien les pida cosas. Como vimos en el [Capítulo 17: Introducción a Servicios](#cap%C3%ADtulo-17-introducci%C3%B3n-a-servicios), un servicio es un programa que se ejecuta en segundo plano. Un servidor DNS es un servicio que responde preguntas sobre nombres de dominio.  
  
- *Dirección IP*: Es el número que identifica a un dispositivo en una red. Existen dos versiones. *IPv4* son cuatro números del 0 al 255 separados por puntos, por ejemplo 192.0.2.10. Es la versión de toda la vida, pero solo permite unos 4.300 millones de direcciones y ya no quedan suficientes para todos los dispositivos del mundo. Por eso existe *IPv6*, que son 8 grupos de números y letras separados por dos puntos, por ejemplo `2001:db8::1` (cuando hay muchos ceros seguidos se pueden abreviar con ::). IPv6 permite una cantidad de direcciones enorme. El problema es que muchas redes (sobre todo las de datos móviles y las wifis de casa) todavía no tienen IPv6 activado. Esto nos va a dar algún aviso mas adelante, pero no es un fallo grave.  
  
- *Puerto*: Un dispositivo tiene una sola IP, pero puede tener muchos servicios funcionando a la vez (una web, un servidor DNS, un servidor SSH...). Para saber a cual de ellos va dirigido cada mensaje se utilizan los puertos. Son números del 0 al 65535. Si la IP es la dirección de un edificio, el puerto es el número del piso. Cada servicio tiene su puerto habitual: el 80 para HTTP, el 443 para HTTPS, el 22 para SSH y el *53 para DNS*. Los puertos menores de 1024 están reservados, y en un sistema Linux normal solo se pueden utilizar siendo root (el administrador del sistema). Android no deja utilizarlos a las aplicaciones y aquí no tenemos root, asique cuando creemos nuestro propio servidor tendremos que utilizar uno mayor de 1024.  
  
- *Paquete*: Cuando envías algo por una red (una petición, una imagen...) no se envía de golpe, se divide en trozos pequeños que se llaman paquetes. Cada paquete lleva la IP de destino, el puerto y una parte de los datos.  
  
- *TCP y UDP*: Son los dos protocolos que se encargan de transportar los paquetes entre dos dispositivos. Ambos funcionan por encima de IP, y la diferencia entre ellos es como lo hacen:  
    - *TCP* (Transmission Control Protocol, en español protocolo de control de transmisión) es el que ya utilizaste en el capítulo HTTP, el famoso tunel TCP/IP. Primero establece una conexión entre los dos extremos (el tunel), y luego se asegura de que todos los paquetes llegan, en orden y sin errores, volviendo a enviar los que se pierdan. Es como una llamada de teléfono: primero marcas, esperas a que respondan y después hablas con la seguridad de que te están escuchando. Es fiable pero tiene un coste, hay que establecer la conexión y confirmar los paquetes, y eso lleva tiempo.  
    - *UDP* (User Datagram Protocol, en español protocolo de datagramas de usuario) no establece ninguna conexión. Simplemente lanza el paquete hacia su destino y se olvida. No sabe si llegó, no lo vuelve a enviar si se pierde y no garantiza el orden. Es como enviar una postal. A cambio es mucho mas rápido y ligero. Es ideal cuando los mensajes son muy pequeños y se pueden repetir facilmente si no llegan, como las llamadas de voz, los videojuegos... y DNS.  
  
- *localhost*: Es un nombre especial que significa "este mismo dispositivo". Su IP es siempre 127.0.0.1. Si un servidor está escuchando en 127.0.0.1 solo se puede hablar con él desde el propio móvil, nadie mas desde fuera. Es lo que utilizamos en el capítulo HTTP con http://localhost:8080.  

##### Preparando el entorno
Para este capítulo vamos a necesitar algunos paquetes. Instálalos con el comando:  
```bash
pkg install dnsutils nmap curl python3 xxd
```  
  
Vamos a explicar para que sirve cada uno:  
- *dnsutils* trae tres comandos para hacer consultas DNS: *dig*, *host* y *nslookup*. El principal es dig (Domain Information Groper, en español algo así como buscador de información de dominios).  
- *nmap* ya sabes que trae *ncat*, la navaja suiza de las conexiones de red que utilizamos en el capítulo HTTP.  
- *curl* es el comando para hacer peticiones web desde la terminal.  
- *python3* es el lenguaje de programación con el que crearemos nuestro propio servidor DNS al final del capítulo.  
- *xxd* nos muestra en hexadecimal el contenido que le enviemos (lo vemos justo despues).  
  
Todo funciona sin root y directamente en Termux, igual que en el capítulo HTTP. Solo en el apartado del archivo hosts utilizaremos una distribución de [proot-distro](#cap%C3%ADtulo-11-proot-distro), la misma Alpine que usamos en el resto del libro.  

##### Cómo funciona DNS
Antes de ver como es una consulta DNS vamos a ver que pasa cuando intentas entrar en www.example.com desde el navegador:  
  
1. Tu dispositivo mira si ya conoce la IP de ese nombre. Puede que la tenga guardada en la _caché_ (una copia de algo que se guarda para no tener que volver a pedirlo cada vez) o en el archivo hosts, mas adelante los vemos.  
2. Si no la conoce, le pregunta a su _resolver_ (en español resolvedor). Es un servidor DNS que se encarga de buscar la respuesta por nosotros. Normalmente es el de tu operadora (la compañía de internet), pero puedes usar otros públicos como el de Google (8.8.8.8), el de Cloudflare (1.1.1.1) o el de Quad9 (9.9.9.9).  
3. Si el resolver tampoco lo sabe, le pregunta a un servidor raíz: "quien se encarga de los dominios .com?". Hay 13 direcciones de servidores raíz (de a.root-servers.net hasta m.root-servers.net) y cada una está repartida en cientos de máquinas por todo el mundo.  
4. El servidor raíz le responde con los servidores del TLD .com. _TLD (Top Level Domain) significa dominio de nivel superior, son las terminaciones como .com, .org, .es, etc._  
5. El resolver le pregunta a los servidores de .com: "quien se encarga de example.com?". Estos le responden con los servidores de ese dominio. Se les conoce como _servidores autoritativos_ y son los únicos que tienen la información oficial y actualizada de ese dominio.  
6. El resolver le pregunta al servidor autoritativo de example.com cual es la IP de www.example.com y este le responde con ella.  
7. El resolver nos devuelve la respuesta y además la guarda en su caché durante un tiempo para no tener que repetir todo el proceso si alguien vuelve a preguntar. Ese tiempo lo decide el dueño del dominio y se llama TTL, lo vemos mas adelante.  
  
Un nombre de dominio se lee de derecha a izquierda. En www.example.com la parte mas importante es la de la derecha:  
  
- *com* es el TLD.  
- *example* es el dominio.  
- *www* es un subdominio. Puedes tener todos los subdominios que quieras (blog.example.com, mail.example.com, etc.) y cada uno puede apuntar a una IP distinta.  
  
Si quieres ser estricto el nombre completo termina en un punto, www.example.com. (ese punto final representa al servidor raíz). El navegador lo añade automáticamente asique normalmente no lo escribimos, pero en las herramientas como dig lo verás aparecer.  
  
Mas adelante en este capítulo, cuando ya conozcas los tipos de registros DNS, ejecutaremos el comando `dig +trace example.com`, que te enseña este recorrido en directo y paso a paso.  

##### Consulta DNS
DNS por defecto utiliza UDP en el puerto 53 (si no recuerdas lo que es UDP o un puerto, mira el apartado de conceptos básicos del principio). Al contrario que HTTP, que es un protocolo de texto que podemos leer y escribir a mano, DNS es un protocolo *binario*. Esto quiere decir que los mensajes no son texto sino bytes, y para escribirlos a mano tenemos que escribirlos en hexadecimal. No te asustes, es mas sencillo de lo que parece. Vamos a explicar lo que necesitas:  
  
- Un *bit* es la unidad mínima de información, solo puede valer 0 o 1.  
- Un *byte* son 8 bits juntos. Con 8 bits se pueden formar 256 combinaciones distintas, es decir, un byte puede guardar un número del 0 al 255 (por eso las IPv4 tienen números hasta el 255, cada uno es un byte). Los archivos, las imágenes, los mensajes de red... todo son bytes.  
- *Hexadecimal* es una forma de escribir números en base 16 en lugar de base 10. Utiliza 16 símbolos: del 0 al 9 y de la a a la f (a=10, b=11, c=12, d=13, e=14, f=15). La ventaja es que un byte siempre se escribe con exactamente 2 dígitos hexadecimales, del 00 (0) al ff (255). Por ejemplo, 255 en hexadecimal es ff, 16 es 10 y 60 es 3c. Para distinguirlos de los números normales, en programación se les suele poner delante `0x` (0x3c) o `\x` (\x3c). Ya viste el comando xxd en el capítulo de comandos, es el que muestra cualquier cosa en hexadecimal.  
- *ASCII* es una tabla que asigna un número a cada letra, número y símbolo. Así es como un ordenador, que solo entiende de números, guarda el texto. Por ejemplo la letra `e` es el número 65 en hexadecimal (101 en decimal), la `x` es 78 y la `a` es 61. La tabla completa tiene 128 símbolos y es la que se utiliza para los nombres de dominio.  
  
Una consulta DNS se compone de una cabecera de 12 bytes seguida de la pregunta. Esta es la consulta que vamos a enviar para preguntar cual es la IP de example.com (el _registro A_, que explicamos justo después):  
  
```
1234 0100 0001 0000 0000 0000
07 6578616d706c65 03 636f6d 00
0001 0001
```
  
Cada grupo de 4 dígitos son 2 bytes. Vamos a explicar que es cada apartado. La primera línea es la cabecera y tiene 6 campos de 2 bytes cada uno:  
- El primer campo es el *ID*. Es un número que elige el cliente y el servidor nos lo devolverá igual en la respuesta. Sirve para saber a que pregunta corresponde cada respuesta, ya que podemos enviar varias a la vez. Hemos elegido 1234 pero puedes poner el que quieras.  
- El segundo campo son las *flags* (banderas). Son 16 bits y cada uno significa algo distinto, como un panel de 16 interruptores que están encendidos (1) o apagados (0). En una consulta normal casi todos están a 0 y solo se activa el bit *RD* (Recursion Desired, en español recursión deseada) que le dice al servidor "si no sabes la respuesta, búscala tu por mi". Por eso el valor es 0100.  
- El tercer campo es *QDCOUNT*, el número de preguntas que enviamos. Una.  
- El cuarto campo es *ANCOUNT*, el número de respuestas. En una consulta es 0.  
- El quinto campo es *NSCOUNT*, el número de registros de autoridad. También es 0.  
- El sexto campo es *ARCOUNT*, el número de registros adicionales. También es 0.  
  
La segunda y tercera línea son la pregunta:  
- El primer apartado es el _nombre_ que queremos consultar. Los nombres no se escriben como los conocemos sino dividiéndolos en partes (etiquetas). Cada parte va precedida de 1 byte que indica cuantos caracteres tiene, y todo termina con un byte a 00. Así example.com se convierte en: `07` (la siguiente parte mide 7), `6578616d706c65` (las letras de example en hexadecimal), `03` (la siguiente parte mide 3), `636f6d` (las letras de com) y `00` (fin del nombre).  
    Si te preguntas de donde sale 6578616d706c65, cada letra se escribe con su código ASCII: e=65, x=78, a=61, m=6d, p=70, l=6c, e=65. Puedes comprobarlo con `echo -n example | xxd`.  
- El segundo apartado es el _tipo_ de registro que queremos. 0001 es el tipo A (la IP de versión 4). Mas abajo vemos los demás.  
- El tercer apartado es la _clase_. 0001 es IN (Internet). Es la única que vas a usar, las demás casi no se usan.  
  
Los campos de 2 bytes se escriben con el byte mas importante primero, igual que escribimos los números normales con lo mas grande a la izquierda. El número 1 en 2 bytes es `00 01`, no `01 00`. Esto se conoce como _orden de red_ (big-endian).  
  
Aquí no hay "dos saltos de linea" para marcar el final como en HTTP. En UDP cada mensaje viaja en un paquete independiente y el servidor ya sabe donde acaba porque tiene la cabecera, que le dice cuantas preguntas vienen, y los nombres, que terminan con 00.  

###### Tipos de registros DNS
La información de un dominio se guarda en forma de _registros_ (records). Cada registro es una línea de información sobre el dominio, y hay de varios tipos. El conjunto de todos los registros de un dominio se llama _zona_. Los mas comunes son:  
  
- *A* (tipo 1): Devuelve la dirección IP versión 4 del dominio.  
  
- *NS* (tipo 2): Indica cuales son los servidores autoritativos del dominio (NS viene de Name Server, servidor de nombres).  
  
- *CNAME* (tipo 5): Es un alias. Dice que ese nombre en realidad es otro nombre y hay que preguntar por el otro. Es como en la agenda poner "Mamá" y que al marcar te lleve al contacto "Mari".  
  
- *SOA* (tipo 6): Información administrativa de la zona (servidor principal, correo del administrador, tiempos de actualización...).  
  
- *PTR* (tipo 12): Hace lo contrario que A, a partir de una IP devuelve un nombre. Se le conoce como DNS inverso.  
  
- *MX* (tipo 15): Indica los servidores de correo del dominio. Es lo que utilizan los demás servidores para saber a donde enviar un email.  
  
- *TXT* (tipo 16): Texto libre. Se utiliza para muchas cosas, por ejemplo para demostrar que eres el dueño de un dominio ante servicios externos o para configurar la seguridad del correo.  
  
- *AAAA* (tipo 28): Devuelve la dirección IP versión 6 del dominio. Se pronuncia "cuádruple A".  
  
- *SRV* (tipo 33): Indica el servidor y el puerto de un servicio concreto.  
  
- *CAA* (tipo 257): Indica que autoridades están autorizadas a emitir certificados HTTPS para el dominio (los certificados son los que utiliza HTTPS para demostrar que una web es quien dice ser, como vimos en el capítulo HTTP).  
  
Hay mas, pero con estos tienes de sobra para entender el 99% de lo que te vas a encontrar.  

###### Handcrafting (construcción manual)
Igual que hicimos con HTTP, vamos a ver primero las herramientas que lo hacen todo automático y luego como construir la petición a mano.  
  
La herramienta mas utilizada es *dig*. Con el paquete que ya instalamos puedes preguntar por la IP de example.com:  
```bash
dig example.com
```  
  
Si solo quieres el resultado sin toda la información extra, añade `+short`. Las opciones de dig que empiezan por + son interruptores que activan o desactivan cosas, en este caso el modo corto:  
```bash
dig example.com +short
```  
  
Para preguntar por otro tipo de registro lo escribes detrás del nombre (son los que acabamos de ver):  
```bash
dig example.com MX
dig example.com NS
dig example.com TXT
dig example.com AAAA
```  
  
Para el DNS inverso (de IP a nombre) utiliza el argumento -x y una IP. Por ejemplo la IP 8.8.8.8 es la del DNS de Google y debería devolverte dns.google:  
```bash
dig -x 8.8.8.8 +short
```  
  
Por defecto dig utiliza el servidor DNS que tengas configurado. Si quieres elegir tu a que servidor preguntar usa @ seguido de la IP del servidor:  
```bash
dig @1.1.1.1 example.com +short
```  
  
Esto último es importante en Termux. A diferencia del navegador o de curl, que utilizan el DNS que tiene configurado Android, dig lee su propio archivo de configuración, llamado *resolv.conf*, que es donde se apuntan los servidores DNS (resolvers) que debe utilizar el sistema. En Termux está en `$PREFIX/etc/resolv.conf`. Puedes ver que tiene con:  
```bash
cat $PREFIX/etc/resolv.conf
```  
Si dig te dice que no puede contactar con ningún servidor o ese archivo no existe, no pasa nada, simplemente indícale tu el servidor con @ y te olvidas de él. Dentro de proot-distro suele estar en /etc/resolv.conf.  
  
Otros dos programas que hacen lo mismo con una salida mas sencilla son host y nslookup:  
```bash
host example.com
nslookup example.com
```  
  
Todos estos programas construyen la consulta DNS automáticamente y la envían. Si queremos tener total control de lo enviado, volvemos a ncat. Para escribir los bytes de la consulta que explicamos antes podemos usar printf (el comando que vimos en el capítulo de Bash), que nos permite escribir cualquier byte con `\x` seguido de dos dígitos hexadecimales. Vamos a pasarle el resultado a xxd, que lo mostrará en hexadecimal. La barra vertical `|` (pipe o tubería) coge lo que imprime el comando de la izquierda y se lo entrega como entrada al comando de la derecha:  
```bash
printf '\x12\x34\x01\x00\x00\x01\x00\x00\x00\x00\x00\x00\x07example\x03com\x00\x00\x01\x00\x01' | xxd
```  
  
Fíjate que no hace falta pasar las letras a hexadecimal, podemos mezclar bytes con texto normal. La salida del comando anterior es:  
```
00000000: 1234 0100 0001 0000 0000 0000 0765 7861  .4...........exa
00000010: 6d70 6c65 0363 6f6d 0000 0100 01         mple.com.....
```  
  
Es exactamente el mensaje de antes, 29 bytes. En la columna de la izquierda xxd pone la posición (cuantos bytes lleva), en el centro los bytes en hexadecimal y a la derecha la misma información como texto, donde pone un punto para los bytes que no son letras. Ahí puedes leer example.com.  
  
Ahora en lugar de pasárselo a xxd se lo pasamos a ncat, y a su salida le ponemos xxd para poder leer la respuesta:  
```bash
printf '\x12\x34\x01\x00\x00\x01\x00\x00\x00\x00\x00\x00\x07example\x03com\x00\x00\x01\x00\x01' | ncat -u -i 1 8.8.8.8 53 | xxd
```  
  
Explicamos los argumentos de ncat. *-u* le indica que use UDP en lugar de TCP. *-i 1* le indica que si pasa 1 segundo sin recibir nada, termine. Sin esto ncat se quedaría esperando eternamente, ya que UDP no tiene una conexión que se cierre y ncat nunca sabe cuando acaba la comunicación. Y por último 8.8.8.8 es la IP del servidor DNS (el de Google) y 53 el puerto por defecto de DNS.  
  
Lo que recibes es la respuesta DNS en hexadecimal. En el siguiente apartado vemos como interpretarla.  
  
Con dig también puedes forzar el uso de TCP en lugar de UDP con el argumento +tcp. DNS usa UDP por ser mas rápido pero si la respuesta es demasiado grande para caber en un paquete, el servidor activa en la respuesta la flag *TC* (Truncated, en español truncado) y el cliente debe repetir la pregunta por TCP:  
```bash
dig +tcp example.com
```  
  
*IMPORTANTE*: Recuerda lo que hablamos en el capítulo de HTTP sobre las pruebas. Preguntar la IP de un dominio a un resolver público como el de Google es algo totalmente normal y legal, es para lo que existen. Pero igual que no debes enviar peticiones malformadas a servidores que no son tuyos, tampoco debes enviar consultas raras o en grandes cantidades a servidores DNS ajenos. Los resolvers públicos limitan y bloquean a quien abusa de ellos. Para pruebas de este tipo lo correcto es montar tu propio servidor DNS en local, y eso es justo lo que haremos mas adelante en este capítulo.  

##### Respuesta DNS
Cuando enviamos la consulta, el servidor nos responde también con DNS. La respuesta tiene la misma estructura que la consulta (la cabecera de 12 bytes y la pregunta, que nos devuelve copiada) a la que se le añaden las respuestas.  
  
Para ver una respuesta completa vamos a utilizar la de un servidor DNS que montaremos nosotros mismos al final del capítulo. La de un resolver público como 8.8.8.8 es igual, solo cambian algunos valores como las flags y los datos de la respuesta. Imagina que le preguntamos por el dominio ejemplo.test y nos responde (el .test es una terminación reservada para pruebas, nunca existirá en internet de verdad, asique nos sirve para inventarnos dominios sin molestar a nadie):  
  
```
1234 8500 0001 0001 0000 0000
07 ejemplo 04 test 00
0001 0001
c00c 0001 0001 0000003c 0004 0a000001
```  
  
(He dejado las letras en texto normal para que se lea mejor, en realidad son bytes.) La primera línea es la cabecera:  
- El *ID* es 1234, el mismo que enviamos nosotros.  
- Las *flags* ahora valen 8500. Vamos a verlas en detalle porque cada bit significa una cosa. Los 16 bits de las flags, de izquierda a derecha, son: *QR* (1 bit), *Opcode* (4 bits), *AA* (1 bit), *TC* (1 bit), *RD* (1 bit), *RA* (1 bit), *Z* (3 bits reservados, siempre a 0) y *RCODE* (4 bits). El valor 8500 escrito en binario es 1000 0101 0000 0000. Lo desglosamos:  
    - *QR* (Query/Response, consulta/respuesta) es el primer bit. Vale 0 en las consultas y 1 en las respuestas. Aquí vale 1.  
    - *Opcode* son los 4 bits siguientes e indican el tipo de operación. 0 es una consulta normal.  
    - *AA* (Authoritative Answer, en español respuesta autoritativa) está activo. Indica que quien responde es el servidor oficial de ese dominio y no una caché.  
    - *TC* (Truncated) está a 0, la respuesta cabe entera en el paquete.  
    - *RD* (Recursion Desired) está activo porque nos copió el valor de nuestra consulta.  
    - *RA* (Recursion Available, en español recursión disponible) está a 0. Se activa en los resolvers para indicar que saben buscar respuestas por nosotros. Por eso en las respuestas de un resolver público normalmente verás 8180: QR y RD activos, y en lugar de AA se activa RA.  
    - *RCODE* son los últimos 4 bits, el código de respuesta. Vale 0, que significa que todo ha ido bien.  
- Ahora *QDCOUNT* vale 1 (nos devuelve la pregunta) y *ANCOUNT* vale 1 (una respuesta). Los otros dos siguen a 0.  
  
La segunda y tercera línea es la pregunta, que nos la devuelve tal cual la enviamos.  
  
La cuarta línea es la respuesta (registro de recurso, RR) y tiene 6 campos:  
- *c00c*: El nombre al que corresponde esta respuesta. Para no repetir el nombre entero se utiliza un puntero, que se detecta porque sus dos primeros bits valen 1. Los demás bits indican en que posición del mensaje está el nombre. 00c es 12, la posición donde empieza la pregunta, justo después de la cabecera. Es decir, "el nombre es el de la pregunta".  
- *0001*: El tipo, en este caso A.  
- *0001*: La clase, IN.  
- *0000003c*: El *TTL* (Time To Live, en español tiempo de vida). Son los segundos que quien reciba la respuesta puede guardarla en su caché antes de tener que volver a preguntar. 3c en hexadecimal es 60, es decir, 1 minuto.  
- *0004*: La longitud de los datos, que son 4 bytes.  
- *0a000001*: Los datos, en este caso una IP versión 4, 4 bytes, 0a=10, 00=0, 00=0, 01=1. Es decir, 10.0.0.1.  
  
Si el servidor nos responde con varias IPs, tendremos varios registros con este formato uno detrás de otro y ANCOUNT valdrá el número de registros.  

###### Códigos de respuesta
El código de respuesta (RCODE) ocupa los últimos 4 bits de las flags. Los mas comunes son:  
  
- *0 NOERROR*: Todo ha ido bien. Ojo, esto no significa que haya respuestas. Si preguntas por un registro MX de un dominio que existe pero no tiene registros MX, te responderá NOERROR con 0 respuestas.  
  
- *1 FORMERR*: La consulta estaba mal formada y el servidor no la ha entendido.  
  
- *2 SERVFAIL*: El servidor ha tenido un fallo al intentar resolver la consulta. Suele ocurrir cuando el servidor autoritativo del dominio no responde o está mal configurado.  
  
- *3 NXDOMAIN*: Ese dominio no existe (Non-eXistent Domain). Es el equivalente DNS al 404 de HTTP.  
  
- *4 NOTIMP*: El servidor no ha implementado ese tipo de consulta (Not Implemented). Es como el 501 de HTTP.  
  
- *5 REFUSED*: El servidor se niega a responder, por ejemplo porque no atiende consultas de gente de fuera de su red.  
  
Con dig el código de respuesta aparece en la línea *status* de la cabecera. Prueba con un dominio que no exista:  
```bash
dig example.com.noexiste
```  
  
Y fíjate en que pone `status: NXDOMAIN`. Con la ayuda de dig vamos a ver la respuesta de nuestro servidor anterior de una forma mas legible (en cuanto lo tengamos en marcha):  
  
```
; <<>> DiG 9.18.19 <<>> +noedns @127.0.0.1 -p 5300 ejemplo.test
; (1 server found)
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 51522
;; flags: qr aa rd; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 0
;; WARNING: recursion requested but not available

;; QUESTION SECTION:
;ejemplo.test.			IN	A

;; ANSWER SECTION:
ejemplo.test.		60	IN	A	10.0.0.1

;; Query time: 0 msec
;; SERVER: 127.0.0.1#5300(127.0.0.1) (UDP)
;; WHEN: Tue Dec 01 12:00:00 CET 2026
;; MSG SIZE  rcvd: 46
```  
  
(El número de versión, el id y la fecha serán distintos en tu terminal.) Si comparas con lo que hemos visto en hexadecimal, todo cuadra: `qr aa rd` son las flags activas, `status: NOERROR` es el RCODE, `ANSWER: 1` es ANCOUNT, el 60 es el TTL y el 46 de MSG SIZE son los bytes que ocupa el mensaje. El aviso *recursion requested but not available* nos lo da porque nuestra consulta llevaba el bit RD activado y la respuesta no lleva el RA, es decir, le pedimos que buscara por nosotros pero nos avisa que no sabe hacerlo, y es normal en servidores autoritativos. Las otras dos opciones que utilizamos son `-p 5300`, que indica el puerto al que enviar la consulta (porque no es el 53 de siempre), y `+noedns`, que explicamos mas abajo cuando lo utilicemos.  

##### Siguiendo el recorrido con dig +trace
Ahora que conoces los registros DNS ya puedes ver en directo el recorrido de 7 pasos que explicamos al principio del capítulo. El argumento *+trace* le dice a dig que no le pregunte la respuesta a un resolver, sino que haga él mismo el trabajo de un resolver: empezar por los servidores raíz e ir preguntando de uno en uno hasta llegar al que sabe la respuesta.  
```bash
dig +trace example.com
```  
  
Esta es la salida de una ejecución real (la tuya será distinta en las IPs, los tiempos y las fechas):  
  
```
dig +trace example.com

; <<>> DiG 9.20.30-1~deb13u1-Debian <<>> +trace example.com
;; global options: +cmd
.                       518400  IN      NS      a.root-servers.net.
.                       518400  IN      NS      b.root-servers.net.
.                       518400  IN      NS      c.root-servers.net.
.                       518400  IN      NS      d.root-servers.net.
.                       518400  IN      NS      e.root-servers.net.
.                       518400  IN      NS      f.root-servers.net.
.                       518400  IN      NS      g.root-servers.net.
.                       518400  IN      NS      h.root-servers.net.
.                       518400  IN      NS      i.root-servers.net.
.                       518400  IN      NS      j.root-servers.net.
.                       518400  IN      NS      k.root-servers.net.
.                       518400  IN      NS      l.root-servers.net.
.                       518400  IN      NS      m.root-servers.net.
.                       518400  IN      RRSIG   NS 8 0 518400 20261213210000 20261130200000 8763 . gIZzP/BMDoo5JUxOKTs2ssRrstWmlOTXEIWwZqD3A+WIFsSM8nSkSyA2 DKYJpLKnidCqXLeQ2jbqzwCswvrb+6ZCk2z191y+RANTRRQ1IoB6DBRg rC98mWo2CpOPC0PXV3U65K4cIXWKzubsTdF6ZagT7IsM+7itTMes1M0B EPu92SUb+X768+cS/VPT+1z9C9mg/Bk9n5doAzzbh2UokKUA6DGu8+an DRwEy836VnxR2ctNHcxRat+z6mhrBfrln0xyLnmHioWD3i4BZQB2Ov7w cpRvNLBfopKSvs3mdUY17hn4f5X0s4df3/X6bVALY1PYgVoDnBdxAwvi RV5l+g==
;; Received 525 bytes from 1.1.1.1#53(1.1.1.1) in 140 ms

com.                    172800  IN      NS      a.gtld-servers.net.
com.                    172800  IN      NS      b.gtld-servers.net.
com.                    172800  IN      NS      c.gtld-servers.net.
com.                    172800  IN      NS      d.gtld-servers.net.
com.                    172800  IN      NS      e.gtld-servers.net.
com.                    172800  IN      NS      f.gtld-servers.net.
com.                    172800  IN      NS      g.gtld-servers.net.
com.                    172800  IN      NS      h.gtld-servers.net.
com.                    172800  IN      NS      i.gtld-servers.net.
com.                    172800  IN      NS      j.gtld-servers.net.
com.                    172800  IN      NS      k.gtld-servers.net.
com.                    172800  IN      NS      l.gtld-servers.net.
com.                    172800  IN      NS      m.gtld-servers.net.
com.                    86400   IN      DS      19718 13 2 8ACBB0CD28F41250A80A491389424D341522D946B0DA0C0291F2D3D7 71D7805A
com.                    86400   IN      RRSIG   DS 8 1 86400 20261213210000 20261130200000 8763 . UeSZUbczKv/Hw0g5rYELMhSCYcpmC0vSomhANjQAwbhr+qbsutcjyIon 3kR2I3NFq4kvsefZHwu9XPOOmf/SXjXMggCjk4h6Ea3I8wtTl96RJOoW r3WndeX5jhOoCrGXpNNstrsE3pQaW8fo1ZdweJn3RtUDt4wB2yrJhseO W0aTBIudzIeXRZrhy/7nC8ym5PCESPwYlCVhdQsVC//J57GKwgQW+vPL s4bFbf0vtoC557px9H8VVBohRN/ftNPfsI2E9fhO1ulbFBkQXh1gSDOz V7fZ7vUF1eNXjNlI33zHiK9MCpaqRHdTAvuv+MxyU8hilT4vvkmvys9R 6BXKXQ==
;; Received 1171 bytes from 193.0.14.129#53(k.root-servers.net) in 88 ms

;; UDP setup with 2001:503:d414::30#53(2001:503:d414::30) for example.com failed: network unreachable.
;; no servers could be reached
;; UDP setup with 2001:503:d414::30#53(2001:503:d414::30) for example.com failed: network unreachable.
;; no servers could be reached
;; UDP setup with 2001:503:d414::30#53(2001:503:d414::30) for example.com failed: network unreachable.
;; UDP setup with 2001:502:8cc::30#53(2001:502:8cc::30) for example.com failed: network unreachable.
example.com.            172800  IN      NS      hera.ns.cloudflare.com.
example.com.            172800  IN      NS      elliott.ns.cloudflare.com.
example.com.            86400   IN      DS      2371 13 2 C988EC423E3880EB8DD8A46FE06CA230EE23F35B578D64E78B29C3E1 C83D245A
example.com.            86400   IN      RRSIG   DS 13 2 86400 20261207013712 20261130002712 65344 com. /sntN0ef62xSuQE4FH5aN1SjforJ+WuwUFnzOteos3/+SlmOaD+9GOy7 AkJjSG6Eq34w8J57SfG+sSUZq5bmzA==
;; Received 506 bytes from 192.26.92.30#53(c.gtld-servers.net) in 100 ms

;; UDP setup with 2a06:98c1:50::ac40:20a2#53(2a06:98c1:50::ac40:20a2) for example.com failed: network unreachable.
;; UDP setup with 2606:4700:58::a29f:2ce4#53(2606:4700:58::a29f:2ce4) for example.com failed: network unreachable.
;; UDP setup with 2606:4700:50::adf5:3aa2#53(2606:4700:50::adf5:3aa2) for example.com failed: network unreachable.
example.com.            300     IN      A       172.66.147.243
example.com.            300     IN      A       104.20.23.154
example.com.            300     IN      RRSIG   A 13 2 300 20261202043643 20261130023643 34505 example.com. X/XaHOpXA1Ow5ouOA+fApuSy1dW57XH2W74QbjTrGu41EgHCt9m8W3av FpHXsw4bgjjqnmdZkndRFABLovsJTA==
;; Received 179 bytes from 162.159.44.228#53(elliott.ns.cloudflare.com) in 60 ms
```
  
Puede que alguna wifi o alguna operadora bloquee estas consultas, si no te funciona prueba con otra red. Parece muchísimo texto, pero en realidad son solo 4 bloques y cada uno es uno de los pasos que explicamos al principio del capítulo (del 3 al 6). En cada bloque dig le hace una pregunta a un servidor distinto y este le responde "yo no sé la IP, pero pregúntale a estos otros". Es justo lo que hace un resolver cuando le preguntas por un dominio que no tiene en caché, solo que esta vez lo hace dig delante de tus ojos.  
  
Vamos a explicar que es cada apartado. Primero las dos líneas del principio:  
- `; <<>> DiG 9.20.30-1~deb13u1-Debian <<>> +trace example.com`: La versión de dig que se ha utilizado (en este caso la de Debian 13, la tuya en Termux o en Alpine será otra) y el comando que le pasamos. Tu versión puede ser distinta.  
- `;; global options: +cmd`: Las opciones globales. +cmd significa que dig muestra el comando al principio. No tiene mas importancia.  
  
Todas las líneas que no empiezan por `;` son registros DNS y todos tienen el mismo formato, el que vimos en el apartado Respuesta DNS: nombre, TTL, clase, tipo y datos. Por ejemplo:  
```
example.com.            172800  IN      NS      hera.ns.cloudflare.com.
```  
Esta línea dice "los servidores de nombres (NS) del dominio example.com son hera.ns.cloudflare.com, y puedes guardar este dato en la caché durante 172800 segundos (2 días)". Las líneas que empiezan por `;; Received` no son DNS, las añade dig para contarnos de quien recibió el bloque, cuantos bytes ocupaba y cuanto tardó.  

###### Bloque 1: los servidores raíz
```
.                       518400  IN      NS      a.root-servers.net.
...
.                       518400  IN      NS      m.root-servers.net.
.                       518400  IN      RRSIG   NS 8 0 518400 ...
;; Received 525 bytes from 1.1.1.1#53(1.1.1.1) in 140 ms
```  
El nombre es simplemente un punto. Es la raíz de DNS de la que hablamos antes, el punto final de todos los dominios. Aquí dig pregunta "quienes son los servidores de nombres de la raíz?" y obtiene los 13 (de a.root-servers.net a m.root-servers.net) que ya conoces. El TTL es 518400, que son 6 días. Cambian tan poco que se pueden guardar mucho tiempo.  
  
Fíjate en que este primer bloque *no* lo responde un servidor raíz sino 1.1.1.1. Es el resolver que tenía configurado esa máquina en su resolv.conf. dig necesita saber por donde empezar y se lo pregunta a tu resolver normal. A partir de aquí ya no vuelve a utilizarlo, y empieza a preguntar él directamente a los servidores raíz, como un resolver.  

###### Bloque 2: los servidores del TLD .com
```
com.                    172800  IN      NS      a.gtld-servers.net.
...
com.                    172800  IN      NS      m.gtld-servers.net.
com.                    86400   IN      DS      19718 13 2 8ACBB0CD...
com.                    86400   IN      RRSIG   DS 8 1 86400 ...
;; Received 1171 bytes from 193.0.14.129#53(k.root-servers.net) in 88 ms
```  
Ahora dig ya está hablando con un servidor raíz, en concreto con k.root-servers.net (193.0.14.129). Eligió uno de los 13 que le dio el bloque anterior. Le pregunta por example.com y el servidor raíz *no sabe la IP*, no es su trabajo. Lo que hace es lo que se conoce como _delegación_ (referral): "yo no me encargo de example.com, pero sí se quien se encarga de .com, pregúntale a estos". Por eso la respuesta es la lista de servidores de .com (los gtld-servers) y no la IP. TTL 172800, 2 días.  
  
Las líneas DS y RRSIG son de seguridad (DNSSEC), las explicamos mas abajo.  

###### Bloque 3: los servidores de example.com
```
;; UDP setup with 2001:503:d414::30#53(...) for example.com failed: network unreachable.
;; no servers could be reached
...
example.com.            172800  IN      NS      hera.ns.cloudflare.com.
example.com.            172800  IN      NS      elliott.ns.cloudflare.com.
example.com.            86400   IN      DS      2371 13 2 C988EC42...
example.com.            86400   IN      RRSIG   DS 13 2 86400 ...
;; Received 506 bytes from 192.26.92.30#53(c.gtld-servers.net) in 100 ms
```  
Lo primero que ves son errores. No te asustes, no son un problema. Los servidores de .com tienen direcciones IPv4 y también IPv6 (esas que son como `2001:503:d414::30`, ya hablamos de ellas en los conceptos básicos) y dig intenta primero algunas de las IPv6. Si tu red (en este caso la wifi o los datos móviles) no tiene IPv6, el mensaje que te da es *network unreachable* (red inalcanzable) y *no servers could be reached* (no se pudo contactar con ningún servidor). Dig simplemente lo descarta y prueba con otra dirección. Si quieres que no te salga todo eso, puedes forzar a dig a utilizar solo IPv4 con el argumento -4:  
```bash
dig -4 +trace example.com
```  
  
Tras los errores, la respuesta viene de c.gtld-servers.net (192.26.92.30), uno de los servidores de .com del bloque anterior. Otra delegación: no sabe la IP pero sí quienes son los servidores de example.com, que son hera.ns.cloudflare.com y elliott.ns.cloudflare.com. Fíjate que tienen el mismo formato `nombre.ns.cloudflare.com` que te dan al añadir un dominio a Cloudflare en el [Capítulo 19: Cloudflared y Exponer Servicios](#cap%C3%ADtulo-19-cloudflared-y-exponer-servicios). Es decir, example.com tiene configurados los nameservers (servidores de nombres) de Cloudflare igual que hicimos nosotros con nuestro dominio. Estos son los _servidores autoritativos_ de example.com.  

###### Bloque 4: la respuesta final
```
;; UDP setup with 2a06:98c1:50::ac40:20a2#53(...) for example.com failed: network unreachable.
...
example.com.            300     IN      A       172.66.147.243
example.com.            300     IN      A       104.20.23.154
example.com.            300     IN      RRSIG   A 13 2 300 ...
;; Received 179 bytes from 162.159.44.228#53(elliott.ns.cloudflare.com) in 60 ms
```  
Mas errores de IPv6, esta vez con las direcciones de los servidores de Cloudflare, y por último dig le pregunta a elliott.ns.cloudflare.com (162.159.44.228). Este sí es el servidor autoritativo, el que tiene la información oficial, y nos da lo que buscábamos, los registros A de example.com: 172.66.147.243 y 104.20.23.154. Dos IPs distintas, ya que un dominio puede tener todas las IPs que quiera. Los programas utilizan normalmente la primera o van probando. Son IPs de Cloudflare, igual que los servidores de nombres, asique example.com está detrás de Cloudflare. Estas IPs pueden cambiar con el tiempo (o ser distintas según desde donde pregunte cada uno) asique las que te salgan a ti pueden no ser estas.  
  
Fíjate en el TTL: 300 segundos (5 minutos). Es el tiempo que se puede guardar en caché la IP, mucho menos que los 2 días de los NS o los 6 días de la raíz. Los registros que cambian mas a menudo llevan TTL bajos, y los que casi nunca cambian, altos. Y esto hace que se pueda cambiar la IP de un dominio y que se vea en poco tiempo, pero cambiar de servidores de nombres tarde mucho mas en verse.  
  
Si sumas los tiempos de las 4 líneas Received (140 + 88 + 100 + 60 ms) tienes unos 0,4 segundos, que es lo que costaría la resolución sin caché. Con caché es instantáneo, ya que solo se pregunta al resolver, y por eso funcionan tan bien.  

###### DNSSEC: los registros DS y RRSIG
Habrás visto que además de lo que preguntamos, salen unas líneas larguísimas de letras y números sin sentido. Son del sistema de seguridad *DNSSEC* (DNS Security Extensions, en español extensiones de seguridad de DNS). Dig +trace las pide automáticamente, por eso aparecen.  
  
Para entender para que sirve, primero hay que saber que el DNS normal se puede falsificar. Como vimos en el apartado Consulta DNS, una consulta viaja por UDP, sin cifrar y sin ningún tipo de firma. Quien pregunta solo comprueba que la respuesta que le llega tiene el mismo *ID* de 2 bytes (el 1234 que elegimos nosotros en las pruebas) y que viene del servidor al que preguntó. No hay nada mas que demuestre que esa respuesta es de verdad del servidor oficial. Si un atacante consigue enviar una respuesta falsa, con el ID correcto, antes de que llegue la real, quien preguntó se queda con la falsa, y si es un resolver la guarda en su caché durante el TTL y se la da a todos los que le pregunten. Imagina que preguntas por la IP de tu banco y te llevan a una web falsa idéntica a la real. Así funcionan los ataques de _DNS spoofing_ (suplantación) y _cache poisoning_ (envenenamiento de caché). El ID solo tiene 65536 posibilidades (2 bytes), asique los resolvers modernos añaden mas dificultad, como elegir un puerto de origen aleatorio, pero la respuesta en si sigue sin estar protegida. Al final del capítulo lo vemos en el apartado Seguridad en DNS.  
  
DNSSEC soluciona esto firmando digitalmente las respuestas, de forma que se pueda comprobar que son las oficiales y que no las ha modificado nadie por el camino. Una firma digital funciona con dos claves matemáticas relacionadas entre sí: una _clave privada_, que solo conoce el dueño y con la que firma, y una _clave pública_, que conoce todo el mundo y con la que cualquiera puede comprobar que la firma es auténtica, pero no crearla. Si alguien modifica un solo byte de lo firmado, la comprobación falla. Se compone de dos tipos de registros:  
  
- *RRSIG*: Es la _firma_ de un grupo de registros. Los campos de `RRSIG A 13 2 300 20261202043643 20261130023643 34505 example.com. X/XaHOp...` son:  
    - `A`: El tipo de registros que firma. Esta firma es de los registros A.  
    - `13`: El algoritmo de firma, es decir, el método matemático utilizado. 13 es ECDSA P-256 con SHA-256 y 8 es RSA con SHA-256 (son nombres de algoritmos matemáticos de firma, no necesitas conocerlos a fondo; la raíz firma con RSA, por eso en sus líneas ves el 8, mientras que .com y example.com firman con ECDSA, por eso ves el 13).  
    - `2`: El número de etiquetas (partes) del nombre firmado. example.com tiene 2, com tiene 1 y la raíz 0.  
    - `300`: El TTL original del registro.  
    - `20261202043643` y `20261130023643`: Hasta cuando y desde cuando es válida la firma (primero la fecha de caducidad y después la de inicio), en formato AñoMesDíaHoraMinutoSegundo y en hora UTC (hora universal, la misma en todo el mundo, sin zonas horarias). En este caso desde el 30 de noviembre de 2026 a las 02:36:43 hasta el 2 de diciembre de 2026 a las 04:36:43. Las firmas caducan y hay que renovarlas constantemente.  
    - `34505`: El _key tag_ (identificador de la clave) con la que se ha firmado. Un dominio puede tener varias claves y así se sabe cual hay que utilizar para comprobar la firma.  
    - `example.com.`: El dominio que ha firmado (el _signer_). Fíjate en que el DS de .com lo firma `.` y el de example.com lo firma `com.` (las líneas RRSIG DS), porque cada zona firma lo que delega a la zona de abajo.  
    - Lo último es la firma en sí, escrita en *base64*. Base64 es una forma de escribir bytes cualquiera utilizando solo letras, números y los símbolos + / =, para poder mostrarlos como texto (en el capítulo de comandos tienes el comando base64 para codificar y decodificar).  
  
- *DS* (Delegation Signer): Es el enlace entre una zona y la de abajo. Contiene un _hash_ de la clave pública de la zona hija. Un hash es un "resumen" de un dato: de cualquier cosa, grande o pequeña, sale siempre un código de longitud fija; si el dato cambia aunque sea un poco el código cambia por completo, y a partir del código es imposible recuperar el dato original (en el capítulo de comandos tienes los comandos para sacar el hash de un archivo). En `com. IN DS 19718 13 2 8ACBB0CD...` 19718 es el key tag de la clave de .com, 13 el algoritmo de esa clave, 2 indica que el hash se ha calculado con SHA-256 (uno de los algoritmos que calculan hashes, lo puedes calcular con el comando shasum -a 256 que viene en el capítulo de comandos) y lo último es el hash en hexadecimal. Es decir, la raíz dice "la clave legítima de .com es la que da este hash", y como además firma esa afirmación (RRSIG DS 8 1 ...), puedes confiar en ello si confías en la raíz. Lo mismo hace .com para example.com (`example.com. IN DS 2371 13 2 ...`) y por último example.com firma sus propios registros A.  
  
Eso se conoce como _cadena de confianza_: raíz → com → example.com. Un resolver que valida DNSSEC va comprobando eslabón por eslabón, y si algo no cuadra devuelve error en lugar de darte datos que podrían ser falsos. *Ojo*, dig no valida nada, solo te enseña las firmas. Es el resolver (por ejemplo 1.1.1.1) el que lo hace.  

###### Haciéndolo a mano
Ahora que sabes lo que hace dig +trace, puedes hacerlo tú paso a paso. Vamos a preguntarle a cada servidor por separado. El argumento +norecurse quita el bit RD (el que significa "búscalo tu por mi") para que el servidor solo nos diga lo que sabe, y -4 para evitar los errores de IPv6:  
```bash
dig -4 +norecurse @a.root-servers.net example.com
```  
Verás que `ANSWER: 0` y que en la sección `AUTHORITY` aparecen los servidores de .com (el bloque 2). Ahora le preguntamos a uno de esos:  
```bash
dig -4 +norecurse @a.gtld-servers.net example.com
```  
Otra vez sin respuesta pero con los servidores de example.com en AUTHORITY (el bloque 3). Y por último preguntamos a uno de esos:  
```bash
dig -4 +norecurse @elliott.ns.cloudflare.com example.com
```  
Esta vez sí tendrás `ANSWER: 2` y en las flags aparecerá `aa` (Authoritative Answer), que como vimos antes indica que quien responde es el servidor oficial. Esa es la IP de verdad.  
  
*IMPORTANTE*: Son 3 consultas normales a servidores públicos, sin problema. Pero igual que con lo anterior, no hagas bucles ni consultas masivas contra los servidores raíz ni los de TLD. No es tu servidor y no es para eso.  

##### Caché y TTL
Ya hemos hablado del TTL. Si le preguntas varias veces seguidas a un resolver público por el mismo dominio, verás como el número de la segunda columna (el TTL) va bajando, porque ese resolver tiene la respuesta guardada en su caché y te dice cuanto tiempo le queda de validez. Para verlo vamos a repetir la consulta 3 veces con una pausa de 5 segundos entre cada una:  
```bash
for i in 1 2 3; do dig @8.8.8.8 example.com +noall +answer; sleep 5; done
```  
  
Vamos a explicar el comando. `for i in 1 2 3; do ...; done` es un bucle de Bash, repite lo que hay entre `do` y `done` una vez por cada valor de la lista (1, 2 y 3). `sleep 5` hace que el terminal espere 5 segundos. Y *+noall +answer* le dice a dig que no muestre nada excepto la sección de respuestas (+noall apaga todo y +answer enciende solo las respuestas).  
  
Cuando el TTL llega a 0 el resolver vuelve a preguntar al servidor autoritativo y el contador vuelve a subir. Algunos resolvers públicos están formados por muchas máquinas y cada una tiene su caché, asique es posible que veas saltos raros en los números. Es normal.  
  
La caché es la razón de que cuando cambias la IP de tu dominio no se actualice en todo el mundo a la vez. Hasta que no caduque el TTL, cada resolver seguirá dando la IP antigua. Por eso antes de hacer una migración se suele bajar el TTL unas horas antes.  
  
Tu móvil también tiene su propia caché. Y el navegador la suya. Cuando algo en internet te sigue llevando a la IP antigua a pesar de que ya está cambiado, normalmente es un problema de caché.  

##### Archivo hosts
Antes de preguntarle a ningún servidor DNS, los sistemas Linux miran en un archivo llamado *hosts* donde podemos escribir nosotros nuestras propias traducciones nombre-IP, una por línea. Primero se mira en ese archivo y si el nombre no está, entonces se le pregunta al DNS. (En algunas distribuciones como Debian ese orden lo decide el archivo /etc/nsswitch.conf, pero en Alpine siempre es así).  
  
Android guarda su archivo hosts en /system/etc/hosts, que no se puede modificar sin root. Asique para probar esto vamos a utilizar una distribución de proot-distro, que tiene su propio sistema de ficheros donde podemos editar lo que queramos (si no la tienes instalada mira el [Capítulo 11: Proot-Distro](#cap%C3%ADtulo-11-proot-distro)). Entramos en Alpine con:  
```bash
proot-distro login alpine
```  
  
Dentro de Alpine ejecuta:  
```bash
echo '127.0.0.1 miweb.test' >> /etc/hosts
getent hosts miweb.test
```  
  
El `>>` añade el texto al final del archivo sin borrar lo que ya tenía (con un solo > se borraría todo el archivo y se escribiría solo lo nuevo, ten cuidado). Con eso hemos inventado un dominio, miweb.test, que ahora en nuestro sistema apunta a 127.0.0.1, es decir, a nuestro propio móvil (localhost). *getent* es un comando que le pregunta al sistema por un nombre, igual que lo haría cualquier programa, es decir, mirando primero el archivo hosts y luego el DNS. Debe devolverte una línea con 127.0.0.1 y miweb.test. Si te dice que no existe el comando getent instálalo con `apk add musl-utils`.  
  
Ahora haz la prueba con dig. En Alpine viene en el paquete bind-tools, asique instálalo primero:  
```bash
apk add bind-tools
dig miweb.test +short
```  
  
No devuelve nada. Esto es porque dig no mira el archivo hosts, el solo habla DNS. En cambio programas como curl, ping, navegadores, etc, si lo utilizan (en Alpine puedes instalar curl con `apk add curl` y probar `curl -I http://miweb.test:8080` con el servidor del capítulo HTTP funcionando). Esto tiene muchísima utilidad para testear cosas, por ejemplo para ver como se comporta tu servidor web con un nombre de dominio sin tener que comprar el dominio.  
  
Ten en cuenta que proot-distro puede restablecer el archivo hosts cuando vuelves a entrar en la distribución, asique no esperes que el cambio dure para siempre. Sal de Alpine con `exit` y vamos con otra forma de hacer lo mismo, que además funciona directamente en Termux.  

###### curl --resolve
Si no quieres tocar ningún archivo, curl te permite decirle tu a que IP tiene que ir un nombre, saltándose DNS. El formato es `--resolve dominio:puerto:IP`. Vamos a probarlo con el servidor web del [Capítulo 25: Protocolo HTTP](#cap%C3%ADtulo-25-protocolo-http). Arranca en una sesión de Termux (una ventana de terminal independiente, se abren nuevas desde el menú que sale al deslizar desde el borde izquierdo de la pantalla con el botón NEW SESSION) el servidor del final de ese capítulo:  
```bash
./servidor_web.sh
```  
  
Y desde otra sesión haz la petición a example.com, pero obligando a que en lugar de ir a la IP real vaya a la de nuestro móvil. El argumento -v (verbose, en español detallado) hace que curl nos enseñe todo lo que hace:  
```bash
curl -v --resolve example.com:8080:127.0.0.1 http://example.com:8080
```  
  
Verás como curl te dice `Added example.com:8080:127.0.0.1 to DNS cache` y `Connected to example.com (127.0.0.1) port 8080`. Ha conectado con nuestro servidor local, pero en la petición HTTP que ha enviado, la cabecera Host dice example.com:8080. Es decir, DNS (la IP) y HTTP (la cabecera Host) son cosas totalmente independientes. Puedes mandarle a un servidor cualquier nombre en la cabecera Host sin importar a que IP estés conectando. Si hay una página alojada en ese servidor para ese nombre te la enseñará, aunque el DNS de ese nombre apunte a otro sitio.  

##### DNS cifrado
Igual que HTTP tiene su versión segura HTTPS, DNS también la tiene. Recuerda que _cifrar_ es transformar un mensaje de forma que solo pueda leerlo quien tenga la clave para descifrarlo, y que el cifrado en la red se hace con el protocolo *TLS* (Transport Layer Security), el mismo que utiliza HTTPS. El problema del DNS normal es que viaja sin cifrar, en texto plano. Cualquiera que pueda ver tu tráfico (por ejemplo alguien en la misma wifi, o la operadora) puede ver todos los dominios que consultas, aunque luego la conexión con la web sea HTTPS y no pueda ver que haces dentro. Hay dos formas de cifrarlo:  
  
- *DoT* (DNS over TLS, en español DNS sobre TLS): El mismo mensaje DNS de siempre pero dentro de un tunel TLS, en el puerto 853. Android 9 y superiores lo traen integrado en los ajustes con el nombre de *DNS privado* (suele estar dentro de los ajustes de red e internet).  
- *DoH* (DNS over HTTPS, en español DNS sobre HTTPS): El mensaje DNS viaja dentro de una petición HTTPS normal, en el puerto 443. Es el que usan muchos navegadores. Al ser tráfico HTTPS normal es muy difícil bloquearlo.  
  
Podemos probar DoT con ncat y la flag --ssl que ya vimos en el capítulo de HTTP, que le dice que establezca el tunel cifrado. Hay dos diferencias con lo que hicimos con UDP. La primera es que ahora utilizamos TCP (que es lo que necesita TLS), asique ya no ponemos la flag -u. La segunda es que TCP no envía paquetes sueltos, sino un flujo continuo de bytes sin ninguna separación entre un mensaje y el siguiente, asique el mensaje DNS debe llevar delante 2 bytes que indican cuanto mide para que el servidor sepa donde acaba. Nuestra consulta mide 29 bytes, que en hexadecimal es 1d, asique le ponemos delante `\x00\x1d`:  
```bash
printf '\x00\x1d\x12\x34\x01\x00\x00\x01\x00\x00\x00\x00\x00\x00\x07example\x03com\x00\x00\x01\x00\x01' | ncat --ssl -i 2 1.1.1.1 853 | xxd
```  
  
La respuesta también empieza por 2 bytes con la longitud y tras ellos viene el mensaje DNS con la misma estructura que ya conoces. Si ves en el resultado el mismo ID 1234 y la flag 8180, ha funcionado.  
  
Para probar DoH lo mas sencillo es utilizar curl. Algunos servidores DNS tienen una API en formato JSON que nos devuelve la respuesta legible. Una API es una forma que tiene un servicio de ofrecer sus funciones a otros programas mediante peticiones, y JSON es un formato de texto para organizar datos, con pares de nombre y valor entre llaves:  
```bash
curl -s -H 'accept: application/dns-json' 'https://cloudflare-dns.com/dns-query?name=example.com&type=A'
```  
  
Con -s (silent) hacemos que curl no muestre su barra de progreso y con -H añadimos una cabecera HTTP a la petición, en este caso para indicarle al servidor que queremos la respuesta en formato JSON. Fíjate que esto es una petición HTTP normal con parámetros de consulta, tal como vimos en el capítulo anterior (name y type). Y el propio curl sabe utilizar DoH para resolver los dominios de lo que le pidas, con el argumento --doh-url:  
```bash
curl --doh-url https://cloudflare-dns.com/dns-query -I https://example.com
```  
  
Esto último primero pregunta la IP por DoH y luego hace la petición HTTPS a la IP que le han dado. El argumento -I hace que curl pida solo las cabeceras de la respuesta HTTP, sin el contenido de la web.  

##### Servidor DNS mínimo
Vamos a crear un servidor DNS mínimo. Con HTTP nos bastaba con ncat y un script de Bash porque los mensajes son texto. En DNS los mensajes son binarios y Bash no es buena herramienta para manejar bytes, asique vamos a utilizar Python (python3, que ya instalamos al principio del capítulo). No hace falta que sepas Python, vamos a explicar el código por partes justo después.  
  
Hay un detalle importante. El puerto oficial de DNS es el 53, pero como vimos en los conceptos básicos, Android no permite a las aplicaciones sin root utilizar puertos menores de 1024. Asique utilizaremos el 5300.  
  
```python
#!/usr/bin/env python3

import socket
import struct

# Puerto en el que escuchará el servidor DNS.
# El 53 es el puerto oficial pero Android no deja usar puertos menores de 1024 sin root
PUERTO = 5300

# Registros que conoce nuestro servidor: (nombre, tipo) -> valor
# Tipo 1 = A, tipo 16 = TXT
REGISTROS = {
    ("ejemplo.test", 1): "10.0.0.1",
    ("www.ejemplo.test", 1): "10.0.0.1",
    ("termux.test", 1): "10.0.0.2",
    ("termux.test", 16): "Hola desde mi servidor DNS"
}

def leer_nombre(datos, pos):
    # Los nombres van en etiquetas: 1 byte con la longitud y despues las letras
    # Se acaba con un byte a 0
    etiquetas = []
    while True:
        longitud = datos[pos]
        pos += 1
        if longitud == 0:
            break
        # Si la longitud es mayor de 63 no es una etiqueta valida (o es un puntero)
        if longitud > 63:
            raise ValueError("etiqueta no valida")
        etiquetas.append(datos[pos:pos + longitud].decode("ascii").lower())
        pos += longitud
    return ".".join(etiquetas), pos

def manejar_solicitud(datos):
    # La cabecera mide 12 bytes, si es mas corto no es una consulta DNS
    if len(datos) < 12:
        return None

    ident, flags, qd, an, ns, ar = struct.unpack("!6H", datos[:12])

    # Si el bit QR vale 1 es una respuesta, no una consulta. No contestamos a respuestas
    if flags & 0x8000:
        return None

    opcode = (flags >> 11) & 0xF
    rd = (flags >> 8) & 1

    # Solo atendemos consultas normales con 1 pregunta
    # Si no, respondemos NOTIMP (4)
    if opcode != 0 or qd != 1:
        return struct.pack("!6H", ident, 0x8000 | (opcode << 11) | (rd << 8) | 4, 0, 0, 0, 0)

    try:
        nombre, pos = leer_nombre(datos, 12)
        tipo, clase = struct.unpack("!2H", datos[pos:pos + 4])
    except (ValueError, IndexError, struct.error, UnicodeDecodeError):
        # FORMERR (1): la consulta esta mal formada
        return struct.pack("!6H", ident, 0x8000 | (rd << 8) | 1, 0, 0, 0, 0)

    pregunta = datos[12:pos + 4]
    print("Consulta: " + nombre + " tipo " + str(tipo))

    respuestas = b""
    cantidad = 0
    rcode = 0

    valor = REGISTROS.get((nombre, tipo))
    if valor is not None:
        if tipo == 1:
            rdata = socket.inet_aton(valor)
        else:
            texto = valor.encode()
            rdata = bytes([len(texto)]) + texto
        # 0xC00C es un puntero al nombre de la pregunta (byte 12 de la cabecera)
        respuestas = struct.pack("!HHHIH", 0xC00C, tipo, 1, 60, len(rdata)) + rdata
        cantidad = 1
    elif not any(n == nombre for (n, t) in REGISTROS):
        # NXDOMAIN (3): ese dominio no existe
        rcode = 3

    # QR=1 (respuesta), AA=1 (somos autoritativos), RD copiado de la consulta
    flags_resp = 0x8000 | 0x0400 | (rd << 8) | rcode
    cabecera = struct.pack("!6H", ident, flags_resp, 1, cantidad, 0, 0)
    return cabecera + pregunta + respuestas

sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
sock.bind(("127.0.0.1", PUERTO))
print("Servidor DNS escuchando en 127.0.0.1:" + str(PUERTO))

while True:
    datos, cliente = sock.recvfrom(512)
    try:
        respuesta = manejar_solicitud(datos)
    except Exception as e:
        print("Error: " + str(e))
        respuesta = None
    if respuesta:
        sock.sendto(respuesta, cliente)
```  
  
Guarda el código como servidor_dns.py y ejecútalo con el comando:  
```bash
python3 servidor_dns.py
```  
  
Te dirá que está escuchando en el puerto 5300. Déjalo abierto y abre otra sesión de Termux (desliza desde el borde izquierdo de la pantalla y pulsa NEW SESSION) para hacer las pruebas. Para detener el servidor pulsa Ctrl + C en su sesión.  

###### Explicación del código
Vamos a explicar que hace cada apartado. Las líneas que empiezan por # son comentarios, Python las ignora y sirven para explicar el código a quien lo lee.  
  
- `import socket` y `import struct`: Cargan dos módulos (conjuntos de herramientas ya hechas) que vienen con Python. *socket* sirve para comunicarse por la red y *struct* para convertir números a bytes y bytes a números, que es justo lo que necesitamos en DNS.  
  
- `PUERTO = 5300`: Guarda el número 5300 en una variable llamada PUERTO. Una variable es un nombre que guarda un valor para poder utilizarlo despues. Si quieres cambiar el puerto solo tienes que cambiar esto.  
  
- `REGISTROS = {...}`: Es un diccionario, una lista donde cada elemento tiene una clave y un valor, separados por dos puntos. Aquí la clave es una pareja entre paréntesis (nombre del dominio, tipo de registro) y el valor es el dato que responderemos. Por ejemplo `("ejemplo.test", 1): "10.0.0.1"` significa "si te preguntan por el registro tipo 1 (A) de ejemplo.test, responde 10.0.0.1". Tenemos 4 registros, entre ellos un TXT (tipo 16). Si quieres que tu servidor conozca mas dominios, añade mas líneas aquí.  
  
- `def leer_nombre(datos, pos):`: Define una función, un trozo de código con nombre que podemos utilizar cuando queramos. Esta recibe los bytes del mensaje (datos) y la posición donde empieza el nombre (pos), y se encarga de leer un nombre de dominio con el formato que explicamos en el apartado Consulta DNS. Dentro hay un bucle `while True`, que repite lo que tiene dentro hasta que se le diga que pare. En cada vuelta lee 1 byte con `datos[pos]` (la longitud de la etiqueta). Si es 0 es el final del nombre y sale del bucle con `break`. Si es mayor de 63 el nombre no es válido y lanza un error con `raise ValueError`. Si no, coge tantos bytes como indique la longitud con `datos[pos:pos + longitud]` (esto se llama cortar, o slicing, y significa "los bytes desde la posición pos hasta pos + longitud"), los convierte en texto con `.decode("ascii")` y los pasa a minúsculas con `.lower()` (en DNS las mayúsculas dan igual). Al final une todas las etiquetas con puntos con `".".join(etiquetas)` y devuelve el nombre y la posición donde acabó.  
  
- `def manejar_solicitud(datos):`: Es la función principal, recibe los bytes de una consulta y devuelve los bytes de la respuesta. Va paso a paso:  
    - `if len(datos) < 12: return None`: Si el mensaje mide menos de 12 bytes (la cabecera) no puede ser DNS. `None` significa "no hay nada que responder".  
    - `ident, flags, qd, an, ns, ar = struct.unpack("!6H", datos[:12])`: Lee la cabecera. `datos[:12]` son los primeros 12 bytes. `struct.unpack` los convierte en números según el formato que le damos entre comillas: `H` es un número de 2 bytes, `6H` son 6 números de 2 bytes seguidos, y la `!` indica que están en orden de red (el que explicamos antes, con el byte mas importante primero). Los 6 números se guardan en 6 variables, que son los 6 campos de la cabecera.  
    - `if flags & 0x8000: return None`: Aquí hay que explicar las operaciones con bits. El `0x` delante de un número significa que está escrito en hexadecimal. `&` compara dos números bit a bit y se queda solo con los bits que están activos en los dos. 0x8000 en binario es 1000 0000 0000 0000, es decir, solo el primer bit activo, que es el QR. Si ese bit está activo en flags el resultado no es 0 y el `if` se cumple: es una respuesta, no una consulta, y no contestamos a respuestas.  
    - `opcode = (flags >> 11) & 0xF` y `rd = (flags >> 8) & 1`: `>>` desplaza los bits hacia la derecha tantos puestos como indiquemos. Con `flags >> 11` el opcode (que está en los bits 11 al 14) queda al final del número, y con `& 0xF` (1111 en binario) nos quedamos solo con esos 4 bits. Con rd hacemos lo mismo para sacar el bit RD.  
    - `if opcode != 0 or qd != 1:`: Si no es una consulta normal o no trae exactamente 1 pregunta, respondemos con el código 4 (NOTIMP). Para construir las flags de la respuesta usamos `<<` (desplazar a la izquierda, lo contrario de >>) y `|`, que combina bits: el resultado tiene activo cualquier bit que esté activo en alguno de los dos. `struct.pack("!6H", ...)` hace lo contrario que unpack, convierte 6 números en los bytes de una cabecera.  
    - El bloque `try: ... except ...:`: Intenta ejecutar lo que hay en try, y si algo falla (el nombre es inválido, el mensaje está cortado...) salta al except en lugar de romper el programa. En ese caso responde FORMERR (código 1). Esto es lo que hace que nuestro servidor sea resistente a mensajes basura.  
    - `pregunta = datos[12:pos + 4]`: Guarda una copia de la pregunta (desde el byte 12 hasta el final del tipo y la clase) para devolverla en la respuesta.  
    - `valor = REGISTROS.get((nombre, tipo))`: Busca en el diccionario el nombre y el tipo que nos han pedido. Si no existe devuelve `None`.  
    - `if valor is not None:`: Si lo hemos encontrado, construimos el dato. Si es de tipo A (1) con `socket.inet_aton(valor)` convertimos el texto "10.0.0.1" en sus 4 bytes. Si es TXT, el dato es un byte con la longitud del texto seguido del texto. Después `struct.pack("!HHHIH", ...)` construye el registro de respuesta con los campos que vimos en el apartado Respuesta DNS: el puntero 0xC00C, el tipo, la clase 1 (IN), el TTL de 60 segundos (la `I` es un número de 4 bytes) y la longitud del dato.  
    - `elif not any(n == nombre for (n, t) in REGISTROS):`: Si no hemos encontrado ese registro, comprobamos si el *nombre* existe con algún otro tipo. Si no existe con ninguno el RCODE es 3 (NXDOMAIN, el dominio no existe). Si existe pero con otro tipo, el RCODE se queda a 0 y la respuesta no lleva registros. Es la diferencia entre NXDOMAIN y NOERROR sin respuestas que vimos antes.  
    - Las últimas líneas construyen las flags de la respuesta (QR=1, AA=1 y copiamos el RD) y la cabecera, y devuelven todo junto: cabecera + pregunta + respuestas.  
  
- `sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)`: Crea un socket, que es el "enchufe" por el que el programa envía y recibe datos de la red. AF_INET significa IPv4 y SOCK_DGRAM significa UDP (datagramas). Si fuese SOCK_STREAM sería TCP.  
  
- `sock.bind(("127.0.0.1", PUERTO))`: Le dice al sistema "este programa atiende los mensajes que lleguen a esta IP y este puerto". Utilizamos 127.0.0.1 (localhost), asique solo podremos hablar con él desde nuestro propio móvil, nadie desde fuera.  
  
- El último bucle `while True`: Es el que mantiene el servidor funcionando para siempre. `sock.recvfrom(512)` espera hasta que llegue un paquete (de 512 bytes como máximo, el tamaño clásico de un mensaje DNS por UDP) y nos da los datos y quien los envió (cliente). Llama a manejar_solicitud, y si hay respuesta la envía de vuelta con `sock.sendto(respuesta, cliente)`. Todo va dentro de otro try/except, para que si ocurre cualquier error imprima el aviso y siga funcionando en lugar de apagarse.  

###### Pruebas manuales
Primero con dig. Nuestro servidor es muy simple y no entiende las extensiones (EDNS, Extension Mechanisms for DNS) que dig añade por defecto a las consultas, que sirven para poder enviar respuestas mas grandes y datos extra. Asique las desactivamos con +noedns. Con -p indicamos el puerto:  
```bash
dig +noedns @127.0.0.1 -p 5300 ejemplo.test
dig +noedns @127.0.0.1 -p 5300 ejemplo.test +short
dig +noedns @127.0.0.1 -p 5300 termux.test TXT
```  
  
El segundo comando debe devolverte solo `10.0.0.1` y el tercero el texto "Hola desde mi servidor DNS". En la sesión donde está el servidor verás como va apareciendo `Consulta: ejemplo.test tipo 1` cada vez que le preguntas algo.  
  
Ahora con ncat, construyendo la consulta a mano. Primero para un dominio que sí conoce, ejemplo.test (esta es la que explicamos en el apartado de la respuesta):  
```bash
printf '\x12\x34\x01\x00\x00\x01\x00\x00\x00\x00\x00\x00\x07ejemplo\x04test\x00\x00\x01\x00\x01' | ncat -u -i 1 127.0.0.1 5300 | xxd
```  
  
La respuesta es:  
```
00000000: 1234 8500 0001 0001 0000 0000 0765 6a65  .4...........eje
00000010: 6d70 6c6f 0474 6573 7400 0001 0001 c00c  mplo.test.......
00000020: 0001 0001 0000 003c 0004 0a00 0001       .......<......
```  
  
Es exactamente lo que vimos en el apartado Respuesta DNS. Si en lugar de ejemplo.test preguntamos por un dominio que no conoce, noexiste.test (8 letras, por eso empieza por 08):  
```bash
printf '\x12\x34\x01\x00\x00\x01\x00\x00\x00\x00\x00\x00\x08noexiste\x04test\x00\x00\x01\x00\x01' | ncat -u -i 1 127.0.0.1 5300 | xxd
```  
  
Fíjate en la cabecera de la respuesta: `1234 8503 0001 0000 ...`. Las flags acaban en 3, que es NXDOMAIN, y el número de respuestas es 0.  
  
Y si preguntamos por un tipo que ese dominio no tiene, por ejemplo el registro MX (tipo 15, 000f en hexadecimal) de ejemplo.test:  
```bash
printf '\x12\x34\x01\x00\x00\x01\x00\x00\x00\x00\x00\x00\x07ejemplo\x04test\x00\x00\x0f\x00\x01' | ncat -u -i 1 127.0.0.1 5300 | xxd
```  
  
Aquí las flags son `8500`, el RCODE vale 0 (NOERROR) pero tampoco hay respuestas. Esta es la diferencia que hablamos antes: el dominio existe (NOERROR) pero no tiene ese tipo de registro. Con dig lo verás como `status: NOERROR` y `ANSWER: 0`.  
  
Para el tipo TXT (tipo 16, 0010 en hexadecimal) de termux.test:  
```bash
printf '\x12\x34\x01\x00\x00\x01\x00\x00\x00\x00\x00\x00\x06termux\x04test\x00\x00\x10\x00\x01' | ncat -u -i 1 127.0.0.1 5300 | xxd
```  
  
En la columna de la derecha de xxd verás el texto "Hola desde mi servidor DNS". Los registros TXT empiezan con un byte que indica la longitud del texto.  
  
Ahora vamos a hacer lo que se hace en las pruebas de seguridad (esto sí puedes hacerlo, porque es tu propio servidor). Se llama _fuzzing_ y consiste en enviar a un programa datos incorrectos, incompletos o aleatorios para ver si se rompe, se bloquea o se comporta de forma extraña. Vamos a enviarle un texto cualquiera, una consulta cortada a la mitad, una etiqueta con una longitud imposible (el byte `\xc8` es 200 y las etiquetas no pueden pasar de 63) y 40 bytes aleatorios. Para generarlos usamos `head -c 40 /dev/urandom`: /dev/urandom es un archivo especial de Linux que nunca se acaba y que da bytes aleatorios cada vez que lo lees, y `head -c 40` coge los 40 primeros:  
```bash
echo 'hola' | ncat -u -i 1 127.0.0.1 5300 | xxd
printf '\x12\x34\x01\x00\x00\x01\x00\x00\x00\x00\x00\x00\x07ejem' | ncat -u -i 1 127.0.0.1 5300 | xxd
printf '\x12\x34\x01\x00\x00\x01\x00\x00\x00\x00\x00\x00\xc8aaa' | ncat -u -i 1 127.0.0.1 5300 | xxd
head -c 40 /dev/urandom | ncat -u -i 1 127.0.0.1 5300 | xxd
```  
  
En el primero no obtienes ninguna respuesta, porque ni siquiera llega a los 12 bytes de una cabecera y el servidor lo ignora. En el segundo y el tercero responde con `1234 8101 ...` que es FORMERR (RCODE 1, consulta mal formada). En el último depende de los bytes que salgan, puede no responder o responder con un RCODE 4 (NOTIMP). Lo importante es que después de todo esto, el servidor sigue vivo y respondiendo a las consultas normales. Si no fuese así, alguien podría dejarlo fuera de servicio enviándole un solo paquete (eso se conoce como _denegación de servicio_, DoS). Compruébalo volviendo a preguntar por ejemplo.test con dig.  
  
Así es como se testean los servidores DNS, y hay programas que automatizan todo esto (fuzzers). Si algún día modificas el código del servidor y se te rompe con alguna de estas pruebas, ya sabes donde está el fallo.  

##### Seguridad en DNS
Para terminar, un resumen de por qué DNS importa tanto en seguridad. Mas adelante en el libro los veremos con calma:  
  
- *DNS spoofing/cache poisoning* (suplantación/envenenamiento de caché): Ya lo explicamos en el apartado de DNSSEC. Como DNS normal va por UDP y sin cifrar ni firmar, un atacante que consiga colar una respuesta falsa antes que la real puede hacer que un resolver (o tu móvil) guarde una IP falsa para un dominio y te lleve a una web que no es la verdadera. Por eso existen DNSSEC, DoT y DoH.  
- *Amplificación*: Una consulta DNS pequeña puede generar una respuesta enorme, y como UDP no comprueba quien envía el paquete, se pueden falsificar las consultas poniendo como remitente la IP de una víctima para que todas las respuestas vayan a ella. Con muchos servidores a la vez es un ataque de denegación de servicio distribuido (DDoS) que satura a la víctima de tráfico. Por eso los resolvers abiertos, que responden a cualquiera, se consideran un fallo de configuración.  
- *Secuestro de subdominios*: Si un subdominio apunta (con un CNAME por ejemplo) a un servicio externo que ya no existe, alguien podría crear ese servicio y quedarse con él. Lo veremos en el Capítulo 65: Subdomain/Domain Takeover.  
- *Privacidad*: Tus consultas DNS dicen a donde te conectas. Quien administra el resolver que utilizas (tu operadora, Google, Cloudflare...) puede ver todos los dominios que visitas aunque luego uses HTTPS. Es lo que solucionan DoT y DoH, aunque entonces es el servidor DNS que elijas quien los ve.  
  
En el Capítulo 74: Dig veremos mucho mas a fondo esta herramienta y como se utiliza en auditorías.  

[Tabla de Contenidos](#tabla-de-contenidos)

----

