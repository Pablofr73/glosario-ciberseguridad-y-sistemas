### 9. Ingeniería social

--------------------------------------------------------------------------------

#### Conceptos generales y manipulación psicológica
*   **Social Engineering (Ingeniería social)**: Arte de manipular psicológicamente a las personas para que divulguen información confidencial, otorguen acceso o realicen acciones que comprometen la seguridad, explotando la confianza, el miedo o la urgencia en lugar de fallos técnicos.
*   **Impersonation (Suplantación de identidad)**: Técnica en la que el atacante finge ser una figura de autoridad, un técnico de soporte, un compañero de trabajo o un proveedor de confianza para ganar credibilidad y engañar a la víctima.
*   **Pretexting (Pretexto)**: Creación de un escenario o historia inventada y plausible (por ejemplo, simular ser de auditoría o soporte técnico pidiendo verificar una cuenta) para persuadir a la víctima de entregar datos o ejecutar una acción.
*   **Quid Pro Quo**: Estrategia basada en ofrecer un supuesto beneficio o favor (como ayuda técnica gratuita o un regalo) a cambio de información sensible o acceso a un sistema.
*   **Baiting (Cebo)**: Uso de una recompensa o elemento atractivo (una descarga gratuita, un archivo con nombre llamativo o una memoria USB abandonada) para tentar a la víctima a interactuar y activar una infección o robo de datos.
*   **Scareware**: Técnica engañosa que genera alarma o pánico mediante falsas alertas de virus, fallos críticos o problemas legales para forzar al usuario a descargar malware o pagar por soluciones inútiles.

--------------------------------------------------------------------------------

#### Phishing y ataques por canales de comunicación
*   **Phishing**: Envío masivo de mensajes fraudulentos (generalmente por correo electrónico) que imitan a organizaciones legítimas para robar credenciales, datos bancarios o inducir la descarga de malware.
*   **Spear Phishing**: Variante de *phishing* dirigida y altamente personalizada hacia una persona, equipo u organización específica, utilizando información previa de la víctima para parecer mucho más creíble.
*   **Whaling (Caza de ballenas)**: Forma de *spear phishing* enfocada exclusivamente en objetivos de muy alto perfil o poder de decisión dentro de una empresa (como directivos, CEO, CFO o responsables legales).
*   **Smishing (SMS Phishing)**: Ataque de *phishing* realizado a través de mensajes de texto (SMS) o apps de mensajería instantánea, usualmente con enlaces maliciosos o números de contacto falsos.
*   **Vishing (Voice Phishing)**: Ataque de ingeniería social llevado a cabo mediante llamadas telefónicas (o notas de voz), aprovechando la presión en tiempo real y técnicas como suplantación de identificador de llamadas o clonación de voz.
*   **Quishing (QR Phishing)**: Variante de *phishing* que oculta enlaces maliciosos dentro de códigos QR para evadir filtros de correo que solo analizan texto o URLs visibles, redirigiendo al usuario desde su dispositivo móvil.
*   **Business Email Compromise (BEC)**: Estafa sofisticada en la que el atacante compromete o suplanta un correo corporativo real para engañar a empleados o socios y lograr transferencias de dinero o robo de datos sensibles.
*   **CEO Fraud (Fraude del CEO)**: Subtipo de BEC en el que el atacante se hace pasar por el director ejecutivo u otro alto mando para ordenar una transferencia urgente, confidencial o inusual, generalmente al departamento de finanzas.
*   **MFA Fatigue (Fatiga de MFA / Push Bombing)**: Ataque en el que, tras obtener la contraseña de una víctima, el atacante envía repetidamente notificaciones de aprobación de MFA (push) a su teléfono hasta que el usuario, por cansancio o confusión, acepta una de ellas.

--------------------------------------------------------------------------------

#### Ingeniería social física y de proximidad
*   **Tailgating (o Piggybacking)**: Técnica de acceso físico no autorizado en la que un atacante sigue de cerca a una persona autorizada para entrar por una puerta restringida antes de que se cierre. (*En el uso estricto, en **tailgating** la víctima no lo nota, y en **piggybacking** da permiso por cortesía*).
*   **Shoulder Surfing (Espionaje por encima del hombro)**: Observación directa (en persona o con cámaras) de la pantalla, teclado o dispositivo de una víctima para capturar contraseñas, PINs o información sensible en lugares públicos.
*   **Dumpster Diving (Rebuscar en la basura)**: Práctica de revisar contenedores de basura o reciclaje de una organización en busca de documentos desechados sin triturar (facturas, diagramas, contraseñas escritas, directorios) que ayuden a preparar un ataque.
*   **USB Drop Attack**: Ataque físico (variante de *baiting*) que consiste en dejar memorias USB infectadas en estacionamientos, recepciones o escritorios esperando que alguien las conecte por curiosidad a un equipo corporativo.
*   **Evil Twin (Gemelo malvado)**: Creación de un punto de acceso Wi-Fi falso con el mismo nombre (SSID) que una red legítima para engañar a los usuarios cercanos, hacer que se conecten e interceptar su tráfico o robar credenciales en un portal cautivo falso.

--------------------------------------------------------------------------------

#### 🔗 Referencias
1. [CISA – Recognizing and Reporting Phishing](https://www.cisa.gov/secure-our-world/recognize-and-report-phishing)
2. [OWASP – Social Engineering](https://owasp.org/www-community/attacks/Social_Engineering)
3. [Cloudflare – What is Phishing?](https://www.cloudflare.com/learning/access-management/phishing-attack/)
4. [FBI IC3 – Business Email Compromise (BEC)](https://www.ic3.gov/PSA/2023/PSA230609)
5. [Microsoft Security – What is MFA Fatigue?](https://www.microsoft.com/en-us/security/business/security-101/what-is-mfa-fatigue-attack)
6. [CrowdStrike – What is Social Engineering?](https://www.crowdstrike.com/en-us/cybersecurity-101/social-engineering/)
