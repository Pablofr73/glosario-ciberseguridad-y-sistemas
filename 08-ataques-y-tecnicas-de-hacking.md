### 8. Ataques y técnicas de hacking

--------------------------------------------------------------------------------

#### Denegación de servicio e intercepción de red
*   **DoS (Denial of Service / Denegación de servicio)**: Ataque dirigido a saturar o agotar los recursos de un sistema, servicio o red (ancho de banda, CPU, memoria o conexiones) para volverlo lento o no disponible para usuarios legítimos.
*   **DDoS (Distributed Denial of Service)**: Variante de DoS ejecutada de forma coordinada desde múltiples orígenes o *botnets*, dificultando el bloqueo por IP y aumentando el volumen del ataque.
*   **Man-in-the-Middle (MitM)**: Ataque en el que un tercero se interpone de forma encubierta entre dos partes que se comunican para espiar, alterar o inyectar tráfico sin que lo noten.
*   **Man-in-the-Browser (MitB)**: Variante de MitM que opera dentro del navegador (a menudo mediante malware o extensiones maliciosas) para leer o modificar transacciones y datos antes de cifrarse o tras descifrarse.
*   **ARP Spoofing (Envenenamiento ARP)**: Técnica en redes locales donde se envían respuestas ARP falsas para asociar la dirección MAC del atacante a la IP de otro equipo (como el *gateway*), habilitando intercepción o denegación de servicio.
*   **DNS Spoofing (Suplantación DNS)**: Manipulación de respuestas o cachés DNS para redirigir un dominio legítimo hacia una IP controlada por el atacante.
*   **IP Spoofing**: Falsificación de la dirección IP de origen en paquetes de red para ocultar el emisor real, evadir filtros o participar en ataques de amplificación.
*   **MAC Spoofing**: Modificación temporal de la dirección MAC de una interfaz de red para eludir controles de acceso basados en hardware o suplantar un dispositivo autorizado.
*   **IP Hijacking (Secuestro de IP)**: Toma de control de bloques de direcciones IP o rutas (por ejemplo, mediante anuncios BGP anómalos) para desviar o interceptar tráfico destinado a una red.

--------------------------------------------------------------------------------

#### Sesiones, repetición y credenciales
*   **Session Hijacking (Secuestro de sesión)**: Robo o uso indebido de un identificador o *cookie* de sesión válido para asumir la identidad de un usuario ya autenticado.
*   **Session Fixation (Fijación de sesión)**: Ataque en el que se fuerza o predice un identificador de sesión antes de que el usuario inicie sesión, de modo que el atacante reutilice esa misma sesión tras la autenticación.
*   **Replay Attack (Ataque de repetición)**: Captura y retransmisión maliciosa de una comunicación o token válido previamente observado para repetir una acción o autenticarse sin conocer el secreto.
*   **Brute Force (Fuerza bruta)**: Intento sistemático y exhaustivo de múltiples combinaciones de contraseñas o claves hasta encontrar la válida.
*   **Dictionary Attack (Ataque de diccionario)**: Variante de prueba de credenciales que usa listas de palabras, frases comunes y reglas de mutación en lugar de combinaciones aleatorias puras.
*   **Credential Stuffing**: Prueba automatizada de pares usuario/contraseña filtrados en una brecha sobre otros servicios, aprovechando la reutilización de contraseñas.
*   **Password Spraying**: Intento de acceso probando unas pocas contraseñas frecuentes (como ` Primavera2026!`) contra muchas cuentas distintas para evitar bloqueos por intentos fallidos.
*   **Rainbow Table Attack**: Uso de tablas precalculadas de *hashes* para revertir contraseñas rápidas sin *salt* (mitigado con *salt* y funciones lentas como Argon2, bcrypt o PBKDF2).

--------------------------------------------------------------------------------

#### Inyección y explotación web
*   **SQL Injection (SQLi)**: Inserción de entradas no saneadas en consultas SQL para alterar su lógica, leer datos sensibles, modificar registros o escalar acceso en la base de datos.
*   **Cross-Site Scripting (XSS)**: Inyección de scripts maliciosos (habitualmente JavaScript) en contenido web que se ejecuta en el navegador de otras víctimas, permitiendo robo de sesiones o acciones en su nombre.
*   **Cross-Site Request Forgery (CSRF)**: Inducción a que el navegador de un usuario autenticado envíe una petición no deseada a un sitio donde ya tiene sesión activa (por ejemplo, mediante cookies enviadas automáticamente).
*   **Server-Side Request Forgery (SSRF)**: Abuso de un servidor para que realice peticiones HTTP o de red hacia destinos internos o externos no previstos (como metadatos en la nube o servicios locales).
*   **XML External Entity (XXE)**: Vulnerabilidad en parsers XML que procesan entidades externas, permitiendo leer archivos locales, realizar SSRF o provocar denegación de servicio.
*   **Directory Traversal**: Técnica para navegar fuera del directorio raíz permitido (por ejemplo, usando `../`) y acceder a archivos o carpetas no autorizadas.
*   **Path Traversal**: Término equivalente o ligeramente más amplio a *directory traversal* referido a la manipulación de rutas de archivo para alcanzar recursos fuera del contexto esperado.
*   **Local File Inclusion (LFI)**: Fallo que permite incluir o leer archivos ya presentes en el servidor de aplicaciones mediante parámetros de entrada inseguros.
*   **Remote File Inclusion (RFI)**: Fallo que permite que el servidor cargue y ejecute archivos alojados en un servidor remoto controlado por el atacante.
*   **Remote Code Execution (RCE)**: Capacidad de ejecutar código arbitrario en un sistema remoto, representando uno de los impactos más críticos al comprometer el host.
*   **Command Injection**: Inyección de comandos del sistema operativo a través de entradas de una aplicación que se pasan a una *shell* sin validación adecuada.
*   **LDAP Injection**: Manipulación de consultas LDAP construidas con datos no confiables para eludir autenticación, alterar filtros o extraer información del directorio.
*   **Clickjacking**: Técnica que superpone capas o *iframes* transparentes/ocultos sobre una página legítima para engañar al usuario y que haga clic en controles distintos a los que cree.

--------------------------------------------------------------------------------

#### Memoria, concurrencia y binarios
*   **Buffer Overflow (Desbordamiento de búfer)**: Escritura de datos más allá del límite asignado en memoria, sobrescribiendo datos adyacentes y pudiendo alterar el flujo de ejecución.
*   **Heap Overflow**: Desbordamiento de memoria en el segmento dinámico (*heap*), usado para corromper estructuras de asignación o punteros de función.
*   **Race Condition (Condición de carrera)**: Fallo cuyo resultado depende del orden o sincronización temporal de hilos o procesos concurrentes, abriendo ventanas explotables.
*   **TOCTOU (Time-of-Check to Time-of-Use)**: Tipo de *race condition* donde el estado de un recurso cambia entre el momento en que se verifica (permisos/existencia) y el momento en que se utiliza.
*   **DLL Hijacking**: Explotación del orden de búsqueda de librerías dinámicas para que una aplicación cargue una DLL maliciosa en lugar de la legítima.
*   **DLL Injection**: Inserción forzada de código o una DLL en el espacio de direcciones de otro proceso en ejecución para heredar su contexto o evadir controles.
*   **DLL Side-Loading**: Abuso de un ejecutable firmado y legítimo para cargar una DLL maliciosa colocada en su misma ruta o directorio esperado, aprovechando la confianza del binario.
*   **Deserialization Attack**: Explotación de la deserialización insegura de objetos serializados provenientes de fuentes no confiables, pudiendo llevar a RCE, denegación de servicio o alteración de lógica.

--------------------------------------------------------------------------------

#### Cadena de suministro, suplantación y túneles
*   **Supply Chain Attack (Ataque a la cadena de suministro)**: Compromiso de proveedores, dependencias, *pipelines* o software de terceros para propagar accesos o código malicioso hacia múltiples clientes finales.
*   **Watering Hole Attack**: Compromiso de un sitio web o recurso legítimo frecuentado por un grupo objetivo específico para infectar a sus visitantes.
*   **DNS Tunneling**: Encapsulación de tráfico arbitrario (como comandos C2 o exfiltración) dentro de consultas y respuestas DNS para evadir controles perimetrales.
*   **Typosquatting**: Registro de dominios con errores tipográficos comunes de marcas populares para interceptar tráfico, *phishing* o distribución de malware.
*   **Dependency Confusion**: Ataque a gestores de paquetes donde se publica un paquete malicioso con el mismo nombre que una dependencia privada interna para que el sistema descargue la versión pública.

--------------------------------------------------------------------------------

#### 🔗 Referencias
1. [OWASP – Top Ten Web Application Security Risks](https://owasp.org/www-project-top-ten/)
2. [CISA – Denial-of-Service Attacks](https://www.cisa.gov/topics/cyber-threats-and-advisories/denial-service-attacks)
3. [MITRE ATT&CK – Enterprise Matrix](https://attack.mitre.org/)
4. [PortSwigger – Web Security Academy](https://portswigger.net/web-security)
5. [OWASP – Deserialization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Deserialization_Cheat_Sheet.html)
