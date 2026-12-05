# 🛡️ Fundamentos de Ciberseguridad

---

## 1. Pilares y Conceptos Base

* **CIA Triad (Tríada CIA):** Modelo fundamental de la seguridad de la información utilizado para proteger datos y sistemas. Se basa en 3 pilares:
  * **Confidencialidad:** Garantiza que los datos sean accesibles únicamente para las personas autorizadas.
  * **Integridad:** Asegura que los datos no sean alterados, corrompidos, perdidos o duplicados durante su almacenamiento y transmisión.
  * **Disponibilidad:** Garantiza que los sistemas, datos y redes estén accesibles para los usuarios autorizados en todo momento, evitando interrupciones.
* **Non-repudiation (No repudio):** Garantía de que, al realizarse una acción o comunicación, el autor no puede negar su autenticidad. Se respalda mediante firmas o certificados digitales para asegurar la evidencia del origen de una transacción o mensaje.
* **Risk (Riesgo):** Posibilidad de sufrir algún tipo de inconveniente, pérdida, interrupción operativa o daño que afecte un resultado u objetivo de la organización.
* **Vulnerability (Vulnerabilidad):** Debilidad o fallo en un sistema, software, red o dispositivo (causado por un error de código o mala configuración) que puede ser explotado para obtener acceso no autorizado.
* **Security Misconfiguration (Configuración incorrecta de seguridad):** Fallos derivados de dejar configuraciones predeterminadas (como contraseñas por defecto) o ajustes mal aplicados por falta de revisión y pruebas internas.
* **Threat (Amenaza):** Cualquier actor, evento o circunstancia capaz de explotar una vulnerabilidad para dañar o comprometer datos, sistemas u operaciones.

---

## 2. Anatomía de un Ataque

* **Attack Surface (Superficie de ataque):** Suma de todos los puntos vulnerables que existen en una infraestructura y que podrían ser aprovechados por un atacante. Muchas veces existen vulnerabilidades de las que la empresa aún no tiene conocimiento.
* **Attack Vector (Vector de ataque):** La vía, camino o método específico a través del cual un atacante logra obtener acceso no autorizado a un sistema.
* **Exploit:** Programa, fragmento de código o técnica diseñada para aprovecharse de una vulnerabilidad; es la herramienta con la que se activa el fallo.
* **Payload (Carga útil):** La operación, datos o instrucciones maliciosas que ejecuta un ciberataque una vez que logra acceder al sistema.

---

## 3. Estrategias y Principios de Defensa

* **Zero Trust (Confianza Cero):** Modelo de seguridad basado en la premisa de **"nunca confiar, siempre verificar"**, tanto dentro como fuera de la red. Exige verificación estricta para cada acceso, segmentación de redes en zonas y asumir que estar dentro de una red privada no garantiza seguridad.
* **Least Privilege (Mínimo Privilegio):** Consiste en otorgar a los usuarios únicamente los permisos o roles estrictamente necesarios para realizar su trabajo. Si requieren permisos extra, se conceden de forma temporal. Esto reduce drásticamente la superficie de ataque.
* **AAA (Authentication, Authorization, Accounting):** Modelo de control de identidad y acceso dividido en tres fases:
  * **Autenticación:** Verifica la identidad del usuario para saber quién intenta acceder (contraseñas, biometría, certificados).
  * **Autorización:** Determina si el usuario autenticado tiene permisos para acceder a un recurso específico (basado en roles, grupos o ubicación).
  * **Contabilidad (Accounting):** Seguimiento y registro (*logs*) de las actividades del usuario: consumo de recursos, horarios de acceso, comandos ejecutados y conexiones.
* **Defense in Depth (DiD / Defensa en profundidad):** Estrategia de defensa por capas; si una barrera falla, otras capas toman el relevo para frenar o retrasar el ataque. Aunque el orden exacto varía según el marco o fabricante, las capas más habituales son:
  * **Seguridad física:** Protege edificios, salas de servidores y hardware contra accesos no autorizados, robos o daños físicos (cámaras, alarmas, tarjetas de acceso, biometría).
  * **Seguridad perimetral:** Filtra el tráfico en el borde entre la red externa (como internet) y la red interna (firewalls, gateways de correo o web, filtros y antivirus/EDR perimetral).
  * **Seguridad en la red:** Protege el tráfico interno y divide la red en zonas para limitar movimientos laterales (segmentación/VLANs, VPN, sistemas de detección o prevención de intrusos como IDS/IPS).
  * **Seguridad en el host / endpoint:** Asegura cada equipo individual, servidor o dispositivo móvil (sistema operativo actualizado, *hardening*, EDR/antivirus local, cifrado de disco, firewall de host).
  * **Seguridad de aplicaciones:** Protege el código y los servicios que usan los usuarios (validación de entradas, autenticación/sesiones seguras, pruebas de seguridad y corrección de fallos).
  * **Seguridad de datos:** Protege la información sensible en sí misma, esté en reposo o en tránsito (clasificación de datos, cifrado, control de accesos a archivos/bases de datos y respaldos).
  * **Identidad y acceso (IAM):** Verifica quién pide acceso y qué puede hacer (autenticación multifactor/MFA, gestión de identidades, control de accesos basado en roles o mínimo privilegio).
* **Hardening (Endurecimiento):** Proceso de reforzar sistemas (red, aplicaciones o servidores) para reducir su superficie de ataque, eliminando servicios innecesarios y dejando solo lo indispensable para operar.

---

## 4. Gestión, Prevención y Respuesta

* **Security Posture (Postura de seguridad):** Nivel de preparación de una organización para identificar, detectar y proteger sus activos. Se apoya en 4 puntos: inventario de activos, controles y políticas (cifrado, accesos), monitoreo/detección de anomalías y planes de respuesta y recuperación.
* **Security Policy (Política de seguridad):** Conjunto de procesos, reglas, roles y responsabilidades que protegen la información frente a amenazas, generalmente estandarizados bajo marcos como la norma ISO.
* **Security Awareness (Concientización de seguridad):** Proceso continuo de educar y capacitar a los empleados sobre buenas prácticas de ciberseguridad y cumplimiento de normas para evitar errores humanos.
* **Threat Intelligence (Inteligencia de amenazas):** Proceso de recopilar, analizar e interpretar información sobre amenazas, actores maliciosos y métodos de ataque para convertirla en conocimiento práctico que permita anticipar y mitigar riesgos.
* **Threat Modeling (Modelado de amenazas):** Proceso para identificar y corregir puntos débiles durante el desarrollo de un software antes de que salga al público. Consta de 4 pasos:
  1. **Evaluar:** Identificar todos los componentes de la aplicación (bases de datos, servidores, APIs, protocolos).
  2. **Identificar:** Detectar posibles fallos de seguridad en comunicaciones, cifrado o verificación de identidad.
  3. **Realizar cambios:** Corregir los fallos e implementar soluciones durante el desarrollo para mitigar las amenazas.
  4. **Comprobar cambios:** Validar mediante pruebas que las correcciones realmente mitigaron el riesgo.
* **Incident Response (Respuesta a incidentes):** Conjunto de procedimientos y herramientas que usa una organización para gestionar un ciberataque. Consta de 5 fases:
  1. **Preparación:** Definir políticas, planes y herramientas antes de que ocurra un incidente.
  2. **Detección y análisis:** Investigar alertas sospechosas para determinar su alcance y confirmar si es una amenaza real.
  3. **Contención:** Aplicar medidas inmediatas para frenar la amenaza, evitar que se propague y limitar el daño.
  4. **Erradicación y recuperación:** Aislar el sistema, eliminar la raíz del problema, corregir vulnerabilidades y restaurar los servicios o datos afectados.
  5. **Actividad posterior (Post-mortem):** Documentar lo ocurrido, evaluar la eficacia de la respuesta y actualizar las políticas para futuros eventos.
* **Disaster Recovery (DR / Recuperación ante desastres):** Plan y procesos definidos por una organización para restaurar sistemas críticos y datos tras una interrupción grave o ciberataque.
* **Business Continuity (BC / Continuidad del negocio):** Procedimientos utilizados para mantener las operaciones críticas activas durante una crisis sin que la empresa se detenga. Abarca tanto ciberataques como desastres naturales (sismos, incendios) o pandemias.

---

## 🔗 Referencias

1. [GeeksforGeeks - The CIA Triad in Cryptography](https://www.geeksforgeeks.org/cybersecurity/the-cia-triad-in-cryptography/)
2. [Cloudflare - What is Zero Trust?](https://www.cloudflare.com/learning/security/glossary/what-is-zero-trust/)
3. [Cisco - What is an Exploit?](https://www.cisco.com/site/us/en/learn/topics/security/what-is-an-exploit.html)
4. [Splunk - Cybersecurity Policies](https://www.splunk.com/en_us/blog/learn/cybersecurity-policies.html)
5. [Safe Security - What is Cyber Security Posture?](https://safe.security/resources/insights/what-is-cyber-security-posture/)
6. [Bitsight - Non-Repudiation in Cyber Security](https://www.bitsight.com/glossary/non-repudiation-cyber-security)
7. [DataGuard - Security Awareness](https://www.dataguard.com/cyber-security/awareness/)
8. [Duo - Authentication, Authorization, Accounting](https://duo.com/learn/authentication-authorization-accounting)
9. [Cloudflare - ¿Qué es la defensa en profundidad?](https://www.cloudflare.com/es-es/learning/security/glossary/what-is-defense-in-depth/)
10. [SentinelOne - Security Misconfiguration](https://www.sentinelone.com/cybersecurity-101/cybersecurity/security-misconfiguration/)
11. [Palo Alto Networks - What is Defense in Depth?](https://www.paloaltonetworks.com/cyberpedia/what-is-defense-in-depth)
12. [Cloudflare - What is an Attack Surface?](https://www.cloudflare.com/learning/security/what-is-an-attack-surface/)
13. [Cisco - What is Disaster Recovery?](https://www.cisco.com/site/us/en/learn/topics/security/what-is-disaster-recovery.html)
14. [OpenWebinars - ¿Qué es Payload?](https://openwebinars.net/blog/que-es-payload/)
15. [EC-Council - Threat Modeling](https://www.eccouncil.org/threat-modeling/)
