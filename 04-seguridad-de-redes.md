### 4. Seguridad de redes

--------------------------------------------------------------------------------

#### Detección, prevención y control de acceso
*   **NAC / Network Access Control (Control de acceso a la red)**: Solución que verifica la identidad y el estado de salud (*compliance*, como parches o antivirus) de un dispositivo antes de permitirle conectarse a la red, pudiendo aislarlo o restringirlo si no cumple las políticas.
*   **IDS (Intrusion Detection System)**: Sistema que monitorea el tráfico o la actividad en busca de firmas o anomalías de ataque y genera **alertas**, sin bloquear el flujo por sí mismo.
*   **IPS (Intrusion Prevention System)**: Sistema en línea (*inline*) capaz de detectar y **bloquear o descartar** en tiempo real tráfico o acciones maliciosas antes de que alcancen su destino.
*   **NIDS (Network IDS)**: Variante de IDS desplegada en puntos clave de la red (como *SPAN/mirror ports*) para inspeccionar paquetes y detectar intrusiones a nivel de red.
*   **HIDS (Host-based IDS)**: Agente instalado en un equipo o servidor que vigila archivos críticos, registros, procesos y llamadas del sistema para alertar sobre cambios sospechosos.
*   **NIPS (Network IPS)**: Variante de IPS colocada en la ruta del tráfico de red para detener escaneos, exploits o conexiones maliciosas al vuelo.
*   **HIPS (Host-based IPS)**: Control residente en el host que no solo alerta, sino que bloquea comportamientos anómalos locales (como inyecciones de código o modificaciones no autorizadas).

--------------------------------------------------------------------------------

#### Perímetro, filtrado y plataformas integradas
*   **Firewall**: Dispositivo o software que controla el tráfico entrante y saliente entre zonas de red según reglas de seguridad (IP, puerto, protocolo o estado).
*   **WAF (Web Application Firewall)**: Firewall especializado en capa de aplicación (HTTP/HTTPS) que protege sitios y APIs frente a ataques web comunes (como inyecciones o XSS) y abuso de bots.
*   **NGFW (Next-Generation Firewall)**: Firewall avanzado que combina filtrado tradicional con inspección profunda de paquetes, control de aplicaciones, identidad de usuario y prevención de intrusiones integrada.
*   **UTM (Unified Threat Management)**: Plataforma *todo en uno* que agrupa múltiples funciones (firewall, IDS/IPS, antivirus, filtrado web, VPN) en un solo equipo, habitual en pymes o sucursales.
*   **SWG (Secure Web Gateway)**: Puerta de enlace que filtra el tráfico web saliente de los usuarios para aplicar políticas corporativas, bloquear sitios maliciosos y controlar descargas.
*   **DNS Filtering (Filtrado DNS)**: Control que bloquea o redirige consultas DNS hacia dominios maliciosos, de *phishing* o no permitidos antes de que se establezca la conexión IP.
*   **ZTNA (Zero Trust Network Access)**: Enfoque de acceso remoto que conecta usuarios a aplicaciones específicas (no a toda la red) tras verificar identidad, contexto y postura del dispositivo en cada sesión.

--------------------------------------------------------------------------------

#### Observabilidad, respuesta y protección de datos
*   **SIEM (Security Information and Event Management)**: Plataforma que centraliza, normaliza y correlaciona *logs* y eventos de seguridad de toda la organización para detectar incidentes y cumplir auditorías.
*   **SOAR (Security Orchestration, Automation, and Response)**: Conjunto de flujos y automatizaciones que integra herramientas de seguridad para enriquecer alertas, ejecutar *playbooks* y acelerar la respuesta.
*   **XDR (Extended Detection and Response)**: Solución que unifica telemetría y detección entre *endpoints*, red, nube y correo para correlacionar ataques multietapa con menor fragmentación.
*   **NDR (Network Detection and Response)**: Plataforma que analiza el tráfico de red (incluyendo metadatos y flujos cifrados) mediante analítica y ML para detectar movimientos laterales o exfiltración.
*   **EDR (Endpoint Detection and Response)**: Agente en equipos y servidores que registra telemetría continua, detecta comportamientos maliciosos y permite aislar hosts o revertir cambios.
*   **MDR (Managed Detection and Response)**: Servicio externalizado (típicamente 24/7) donde un equipo de analistas opera herramientas de detección, investiga alertas y coordina la contención.
*   **DLP (Data Loss Prevention)**: Conjunto de políticas y controles que identifican, clasifican y evitan la filtración, copia o salida no autorizada de datos sensibles (en red, nube o *endpoint*).
*   **Network Monitoring (Monitoreo de red)**: Supervisión continua de disponibilidad, latencia, ancho de banda y salud de enlaces y dispositivos para detectar fallos o cuellos de botella.

--------------------------------------------------------------------------------

#### Segmentación y engaño
*   **Network Segmentation (Segmentación de red)**: División de una red en subredes o zonas aisladas para limitar el alcance de un incidente y restringir el movimiento lateral.
*   **Microsegmentation (Microsegmentación)**: Granularidad avanzada de segmentación (a nivel de carga de trabajo, contenedor o interfaz) que aplica políticas de mínimo privilegio entre servicios muy específicos.
*   **Honeypot**: Sistema, servicio o archivo señuelo diseñado para atraer atacantes, observar sus tácticas y desviar atención de activos reales.
*   **Honeynet**: Red simulada o conjunto interconectado de *honeypots* que replica un entorno más amplio para estudiar campañas y comportamientos coordinados.

--------------------------------------------------------------------------------

#### 🔗 Referencias
1. [NIST SP 800-94 – Guide to Intrusion Detection and Prevention Systems (IDPS)](https://csrc.nist.gov/pubs/sp/800/94/final)
2. [OWASP – Web Application Firewall (WAF)](https://owasp.org/www-community/Web_Application_Firewall)
3. [NIST – Zero Trust Architecture (SP 800-207)](https://csrc.nist.gov/publications/detail/sp/800-207/final)
4. [CISA – Network Segmentation](https://www.cisa.gov/resources-tools/resources/network-segmentation)
5. [Gartner – Cybersecurity Glossary](https://www.gartner.com/en/cybersecurity/glossary)
