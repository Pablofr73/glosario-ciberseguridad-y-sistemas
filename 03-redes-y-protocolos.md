### 3. Redes y protocolos

--------------------------------------------------------------------------------

#### Modelos de red y capa física / enlace
*   **OSI Model (Modelo OSI / Open Systems Interconnection)**: Modelo conceptual de referencia que divide el funcionamiento de una red en **7 capas** para estandarizar cómo se comunican los sistemas (de abajo hacia arriba: *Física, Enlace de datos, Red, Transporte, Sesión, Presentación y Aplicación*). Es muy útil para diagnosticar en qué nivel ocurre un fallo.
*   **TCP/IP**: Conjunto o *suite* de protocolos fundamental sobre el que funciona Internet. A diferencia del modelo OSI, suele resumirse en **4 capas** (*Acceso a la red, Internet, Transporte y Aplicación*) y define cómo se empaquetan, direccionan, transmiten y reciben los datos.
*   **Ethernet**: Tecnología estándar más usada para conectar dispositivos dentro de una red de área local (LAN) mediante cables (como par trenzado o fibra óptica), permitiendo el intercambio de datos en forma de tramas (*frames*).
*   **MAC Address (Dirección MAC / Media Access Control)**: Identificador físico único de 48 bits (escrito en hexadecimal, por ejemplo `00:1A:2B:3C:4D:5E`) asignado de fábrica a cada tarjeta o interfaz de red para identificarla dentro de una red local.
*   **MTU (Maximum Transmission Unit / Unidad Máxima de Transmisión)**: Tamaño máximo (en bytes) que puede tener un paquete de datos para viajar por una red sin necesidad de fragmentarse. En redes Ethernet estándar suele ser de **1500 bytes**.
*   **ARP (Address Resolution Protocol)**: Protocolo que funciona en la red local para descubrir qué **dirección MAC** corresponde a una **dirección IP** conocida, permitiendo que los paquetes lleguen al equipo físico correcto.
*   **VLAN (Virtual Local Area Network / Red de área local virtual)**: Técnica que permite dividir lógicamente una misma red física en varias redes independientes. Ayuda a mejorar el rendimiento y la seguridad al aislar el tráfico entre departamentos o dispositivos.

--------------------------------------------------------------------------------

#### Direccionamiento, enrutamiento y traducción de direcciones
*   **IP Address (Dirección IP)**: Etiqueta numérica que identifica de forma lógica a un dispositivo o interfaz dentro de una red (como una dirección postal para enviar y recibir paquetes).
*   **IPv4**: Cuarta versión del protocolo IP. Usa direcciones de **32 bits** (cuatro bloques numéricos separados por puntos, como `192.168.1.1`). Permite alrededor de 4,300 millones de direcciones, las cuales ya están agotadas a nivel global.
*   **IPv6**: Sucesor de IPv4 diseñado para resolver la escasez de direcciones. Usa direcciones de **128 bits** escritas en hexadecimal (por ejemplo `2001:0db8:85a3::8a2e:0370:7334`), ofreciendo una cantidad prácticamente inagotable de direcciones.
*   **Subnetting (Subredes)**: Práctica de dividir una red IP grande en subredes más pequeñas y manejables. Permite aprovechar mejor las direcciones disponibles, reducir el tráfico innecesario y segmentar la red por seguridad.
*   **CIDR (Classless Inter-Domain Routing)**: Método estándar para asignar direcciones IP y especificar el tamaño de una red mediante una barra y un número al final (por ejemplo `192.168.1.0/24`). El número indica cuántos bits pertenecen a la parte de red.
*   **NAT (Network Address Translation)**: Técnica utilizada por routers y firewalls para traducir direcciones IP privadas (de tu red interna) a una dirección IP pública (para salir a Internet), y viceversa.
*   **PAT (Port Address Translation)**: Variante más común de NAT (también llamada *NAT overload*) que permite que **muchos dispositivos internos compartan una sola IP pública**, diferenciando las conexiones mediante números de puerto distintos.
*   **BGP (Border Gateway Protocol)**: Protocolo principal de enrutamiento de Internet. Se encarga de intercambiar información entre grandes redes independientes (Sistemas Autónomos o AS, como proveedores de Internet) para decidir la mejor ruta que deben seguir los datos a nivel global.
*   **OSPF (Open Shortest Path First)**: Protocolo de enrutamiento interno utilizado dentro de una misma organización o red grande. Calcula la ruta más corta y eficiente hacia cada destino basándose en el estado de los enlaces y el ancho de banda.

--------------------------------------------------------------------------------

#### Transporte, sesiones y control
*   **TCP (Transmission Control Protocol)**: Protocolo de transporte **orientado a conexión** y confiable. Garantiza que los paquetes lleguen completos, en orden y sin errores (retransmitiendo lo que se pierda), ideal para web, correo o transferencia de archivos.
*   **UDP (User Datagram Protocol)**: Protocolo de transporte **no orientado a conexión**. Envía paquetes lo más rápido posible sin verificar si llegaron ni en qué orden. Es ideal para transmisiones en vivo, videojuegos o consultas DNS donde importa más la velocidad que la perfección.
*   **Three-Way Handshake (Apretón de manos de tres vías)**: Proceso con el que **TCP** establece una conexión confiable antes de enviar datos. Consta de 3 pasos:
1.  **SYN**: El cliente solicita iniciar conexión.
2.  **SYN-ACK**: El servidor responde confirmando la solicitud y pidiendo confirmación.
3.  **ACK**: El cliente confirma y la conexión queda establecida.
*   **Socket**: Combinación de una **dirección IP y un número de puerto** (por ejemplo `192.168.1.10:443`). Funciona como el punto final exacto de una comunicación entre dos programas o equipos a través de la red.
*   **ICMP (Internet Control Message Protocol)**: Protocolo de control usado por los dispositivos de red para enviar mensajes de error o estado operativo (no datos de usuario). Es la base de herramientas de diagnóstico como **`ping`** y **`traceroute`**.

--------------------------------------------------------------------------------

#### Servicios de red, web y acceso remoto
*   **DNS (Domain Name System)**: El "directorio telefónico" de Internet. Traduce nombres de dominio fáciles de recordar (como `ejemplo.com`) a las direcciones IP numéricas que usan las computadoras para conectarse.
*   **DHCP (Dynamic Host Configuration Protocol)**: Protocolo que asigna automáticamente direcciones IP y otros parámetros de red (máscara, puerta de enlace, DNS) a los dispositivos cuando se conectan, evitando configurarlos uno por uno.
*   **HTTP (Hypertext Transfer Protocol)**: Protocolo base para transferir páginas web y datos entre un navegador (cliente) y un servidor. Viaja en **texto plano** (sin cifrar) y suele usar el puerto **80**.
*   **HTTPS (HTTP Secure)**: Versión segura de HTTP que cifra toda la comunicación mediante **TLS/SSL** para proteger contraseñas, datos personales y evitar intercepciones. Usa habitualmente el puerto **443**.
*   **TLS/SSL (Transport Layer Security / Secure Sockets Layer)**: Protocolos criptográficos que cifran y autentican las comunicaciones en Internet (no solo en web, también en correo o VPNs). *SSL* está obsoleto; hoy se utiliza **TLS**.
*   **SSH (Secure Shell)**: Protocolo que permite acceder y administrar servidores o equipos de forma remota a través de una terminal completamente cifrada. Usa por defecto el puerto **22**.
*   **FTP (File Transfer Protocol)**: Protocolo antiguo para subir y descargar archivos entre equipos. **No cifra los datos ni las contraseñas**, por lo que hoy se considera inseguro en redes no confiables (puertos **20/21**).
*   **SFTP (SSH File Transfer Protocol)**: Alternativa segura para transferir archivos que funciona sobre **SSH** (puerto **22**), cifrando tanto las credenciales como el contenido de los archivos.
*   **RDP (Remote Desktop Protocol)**: Protocolo desarrollado por Microsoft para conectarse remotamente a la interfaz gráfica (escritorio) de un equipo con Windows. Usa por defecto el puerto **3389**.
*   **SMB (Server Message Block)**: Protocolo usado principalmente en redes Windows (y mediante Samba en Linux) para compartir archivos, carpetas e impresoras en una red local (puerto **445**).

--------------------------------------------------------------------------------

#### Correo, directorio, monitoreo y sincronización
*   **SMTP (Simple Mail Transfer Protocol)**: Protocolo estándar utilizado para **enviar** correos electrónicos desde un cliente hacia un servidor, o entre servidores de correo (puertos **25**, **465** o **587**).
*   **POP3 (Post Office Protocol v3)**: Protocolo para **recibir** correos que normalmente descarga los mensajes al dispositivo y los borra del servidor, pensándose para consultar el correo desde un solo equipo (puertos **110 / 995**).
*   **IMAP (Internet Message Access Protocol)**: Protocolo moderno para **recibir** correos que mantiene los mensajes sincronizados en el servidor, permitiendo leer y organizar la misma bandeja desde varios dispositivos (puertos **143 / 993**).
*   **SNMP (Simple Network Management Protocol)**: Protocolo usado por administradores para **monitorear y gestionar** dispositivos de red (routers, switches, servidores, impresoras), recibiendo métricas de estado o alertas de fallos (puertos **161 / 162**).
*   **LDAP (Lightweight Directory Access Protocol)**: Protocolo para consultar y gestionar servicios de directorio (como *Active Directory*), donde se centralizan usuarios, contraseñas, grupos y permisos dentro de una organización (puertos **389 / 636**).
*   **NTP (Network Time Protocol)**: Protocolo encargado de **sincronizar el reloj** de todos los dispositivos de una red con una referencia horaria precisa. En ciberseguridad es clave para que los registros (*logs*) coincidan al investigar incidentes (puerto **123 UDP**).

--------------------------------------------------------------------------------

#### Seguridad, intermediarios y análisis de tráfico
*   **VPN (Virtual Private Network / Red Privada Virtual)**: Tecnología que crea un **túnel cifrado** sobre una red pública (como Internet), protegiendo la privacidad del tráfico y permitiendo conectarse de forma segura a una red privada remota.
*   **Proxy (Forward Proxy)**: Servidor intermediario que se coloca entre los **usuarios internos e Internet**. Envía las peticiones en nombre del cliente para filtrar contenidos, guardar caché, aplicar políticas u ocultar la IP real del usuario.
*   **Reverse Proxy (Proxy inverso)**: Servidor intermediario colocado **delante de los servidores web internos**. Recibe las peticiones de Internet y las redirige al servidor adecuado, ayudando a ocultar la infraestructura real, gestionar certificados TLS y mejorar la seguridad.
*   **Load Balancer (Balanceador de carga)**: Componente que distribuye el tráfico entrante entre varios servidores para evitar que alguno se sature, garantizando alta disponibilidad y mejor rendimiento.
*   **Port Forwarding (Redirección de puertos)**: Regla configurada en un router o firewall que redirige el tráfico que llega a un puerto específico de la IP pública hacia una IP y puerto concretos de un dispositivo dentro de la red privada.
*   **Port Scanning (Escaneo de puertos)**: Técnica utilizada para sondear un equipo o red e identificar qué **puertos TCP/UDP están abiertos**, qué servicios corren en ellos y posibles puntos de entrada (tanto para auditorías defensivas como por atacantes).
*   **Packet Sniffing (Captura / Husmeo de paquetes)**: Proceso de interceptar y registrar el tráfico de red que pasa por un enlace o interfaz (por ejemplo con herramientas como Wireshark) para analizar problemas, diagnosticar o, de forma maliciosa, robar datos sin cifrar.
*   **Deep Packet Inspection (DPI / Inspección profunda de paquetes)**: Técnica avanzada de filtrado que no solo revisa la cabecera de un paquete (IP y puerto), sino también su **contenido interno (payload)** para identificar aplicaciones específicas, bloquear tráfico no autorizado o detectar amenazas.

--------------------------------------------------------------------------------

#### 🔗 Referencias
1. [Cloudflare - What is the OSI Model?](https://www.cloudflare.com/learning/ddos/glossary/open-systems-interconnection-model-osi/)
2. [Cloudflare - What is TCP/IP?](https://www.cloudflare.com/learning/ddos/glossary/tcp-ip/)
3. [Cloudflare - What is DNS?](https://www.cloudflare.com/learning/dns/what-is-dns/)
4. [Cloudflare - What is BGP?](https://www.cloudflare.com/learning/security/glossary/what-is-bgp/)
5. [Cloudflare - What is a Reverse Proxy?](https://www.cloudflare.com/learning/cdn/glossary/reverse-proxy/)
6. [Cloudflare - What is a Load Balancer?](https://www.cloudflare.com/learning/performance/what-is-a-load-balancer/)
7. [Cisco - What is a VLAN?](https://www.cisco.com/site/us/en/learn/topics/small-business/what-is-a-vlan.html)
8. [Cisco - What is DHCP?](https://www.cisco.com/site/us/en/learn/topics/networking/what-is-dhcp.html)
9. [Cisco - What is Subnetting?](https://www.cisco.com/site/us/en/learn/topics/networking/what-is-subnetting.html)
10. [Fortinet - What is Deep Packet Inspection (DPI)?](https://www.fortinet.com/resources/cyberglossary/deep-packet-inspection)
11. [IBM - TCP vs UDP](https://www.ibm.com/think/topics/tcp-vs-udp)
12. [MDN Web Docs - An overview of HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP/Overview)
13. [AWS - What is NAT?](https://aws.amazon.com/what-is/nat/)
14. [Geektastic / GeeksforGeeks - TCP 3-Way Handshake Process](https://www.geeksforgeeks.org/tcp-3-way-handshake-process/)
