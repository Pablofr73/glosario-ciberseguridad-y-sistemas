### 5. Identidad y control de acceso

--------------------------------------------------------------------------------

#### Gestión de identidades, privilegios y autenticación
*   **IAM (Identity and Access Management)**: Marco de políticas, procesos y tecnologías para administrar identidades digitales y controlar qué recursos pueden usar (usuarios, roles, grupos y permisos).
*   **PAM (Privileged Access Management)**: Solución y prácticas enfocadas en proteger, auditar y rotar credenciales o sesiones de cuentas con altos privilegios (administradores, *root*, bases de datos).
*   **PIM (Privileged Identity Management)**: Enfoque de acceso privilegiado **justo a tiempo (JIT)** y bajo aprobación, donde los permisos elevados se activan temporalmente y expiran al terminar la tarea.
*   **Authentication (Autenticación)**: Verificación de quién afirma ser una identidad (mediante contraseñas, tokens, biometría o certificados).
*   **Authorization (Autorización)**: Determinación de qué acciones o recursos puede ejecutar una identidad ya autenticada.
*   **MFA (Multi-Factor Authentication)**: Exigencia de dos o más factores de verificación de distintas categorías (algo que sabes, algo que tienes, algo que eres).
*   **2FA (Two-Factor Authentication)**: Caso particular de MFA limitado exactamente a **dos** factores independientes.
*   **Passwordless Authentication (Autenticación sin contraseña)**: Métodos de inicio de sesión que reemplazan las contraseñas tradicionales por criptografía, biometría o dispositivos vinculados (reduciendo el riesgo de *phishing* y reutilización).
*   **FIDO2**: Estándar abierto (W3C/FIDO Alliance) para autenticación resistente al *phishing* mediante criptografía de clave pública, base de WebAuthn y CTAP.
*   **Passkeys**: Credenciales basadas en FIDO2/WebAuthn (claves públicas/privadas) que pueden sincronizarse entre dispositivos del usuario o residir en hardware, sin escribir contraseñas.

--------------------------------------------------------------------------------

#### Modelos de control de acceso
*   **RBAC (Role-Based Access Control)**: Asignación de permisos según el **rol** o puesto de la persona dentro de la organización.
*   **ABAC (Attribute-Based Access Control)**: Evaluación dinámica de permisos usando **atributos** (usuario, recurso, hora, ubicación, nivel de clasificación o postura del dispositivo).
*   **ACL (Access Control List)**: Lista asociada a un recurso, archivo o interfaz que especifica qué identidades o redes tienen permiso y qué operaciones pueden realizar.
*   **DAC (Discretionary Access Control)**: Modelo en el que el **propietario** del recurso decide quién puede acceder y puede delegar permisos (común en sistemas de archivos).
*   **MAC (Mandatory Access Control)**: Modelo centralizado donde el sistema o política impone etiquetas de seguridad (por ejemplo, confidencialidad) y el usuario no puede cambiarlas a voluntad.

--------------------------------------------------------------------------------

#### Federaciones, protocolos y directorios
*   **SSO (Single Sign-On)**: Mecanismo que permite iniciar sesión una vez y acceder a múltiples aplicaciones asociadas sin reingresar credenciales.
*   **Federation / Identity Federation (Federación de identidades)**: Acuerdo de confianza entre dominios o proveedores que permite usar una identidad emitida por un *Identity Provider* (IdP) para acceder a servicios externos (*Service Providers*).
*   **SAML (Security Assertion Markup Language)**: Estándar basado en XML muy usado en entornos corporativos y web para intercambiar aserciones de autenticación y autorización (SSO federado).
*   **OAuth 2.0**: Marco de **autorización** (no de autenticación por sí solo) que permite a una aplicación acceder a recursos en nombre de un usuario mediante *tokens* delegados.
*   **OpenID Connect (OIDC)**: Capa de **identidad** construida sobre OAuth 2.0 que añade un token de identidad (ID Token) para estandarizar el inicio de sesión moderno (web, móvil y APIs).
*   **SCIM (System for Cross-domain Identity Management)**: Estándar para **aprovisionar, actualizar y revocar** automáticamente cuentas y grupos entre un IdP y aplicaciones SaaS.
*   **Active Directory (AD)**: Servicio de directorio de Microsoft para centralizar identidades, equipos, grupos y políticas (*GPO*) en redes empresariales.
*   **Domain Controller (DC)**: Servidor que ejecuta los servicios de directorio (como AD) y gestiona autenticación, replicación y políticas del dominio.
*   **Kerberos**: Protocolo de autenticación en red basado en *tickets* y criptografía simétrica, predeterminado en dominios Active Directory para evitar enviar contraseñas por la red.
*   **NTLM (NT LAN Manager)**: Familia de protocolos heredados de autenticación challenge-response de Microsoft; se considera más débil que Kerberos y se procura restringir o reemplazar.
*   **LDAP (Lightweight Directory Access Protocol)**: Protocolo para consultar y modificar directorios compatibles con X.500 (usuarios, grupos, atributos) sobre TCP/IP.

--------------------------------------------------------------------------------

#### Cuentas, tokens y sesiones
*   **Privileged Account (Cuenta privilegiada)**: Cuenta con capacidades administrativas o sensibles capaces de alterar configuraciones críticas, accesos o datos de alto impacto.
*   **Service Account (Cuenta de servicio)**: Identidad no humana usada por aplicaciones, demonios o *pipelines* para autenticarse ante APIs, bases de datos o servicios.
*   **Access Token**: Credencial de corta duración que autoriza llamadas a una API o recurso específico con un alcance (*scope*) definido.
*   **Refresh Token**: Credencial de mayor duración (y manejo más estricto) usada para obtener un nuevo *Access Token* sin pedir de nuevo las credenciales al usuario.
*   **Session Management (Gestión de sesiones)**: Conjunto de controles para crear, mantener, rotar, validar y cerrar sesiones de forma segura (cookies seguras, *timeouts*, revocación y prevención de fijación o secuestro).

--------------------------------------------------------------------------------

#### 🔗 Referencias
1. [NIST SP 800-63 – Digital Identity Guidelines](https://pages.nist.gov/800-63-4/)
2. [OAuth.net – OAuth 2.0](https://oauth.net/2/)
3. [OpenID Foundation – OpenID Connect](https://openid.net/developers/specs/)
4. [FIDO Alliance – FIDO2 & Passkeys](https://fidoalliance.org/fido2/)
5. [Microsoft Learn – Active Directory Domain Services Overview](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/get-started/virtual-dc/active-directory-domain-services-overview)
6. [OWASP – Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html)
