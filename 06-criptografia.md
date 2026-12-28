### 6. Criptografía

--------------------------------------------------------------------------------

#### Conceptos básicos y cifrado
*   **Encryption (Cifrado)**: Proceso de transformar datos legibles (*plaintext*) en un formato ilegible (*ciphertext*) mediante un algoritmo y una clave para proteger su confidencialidad.
*   **Decryption (Descifrado)**: Proceso inverso al cifrado, que convierte el texto cifrado de vuelta en datos legibles usando la clave o el mecanismo autorizado.
*   **Symmetric Encryption (Cifrado simétrico)**: Esquema en el que se usa **la misma clave secreta** para cifrar y descifrar. Es muy rápido y eficiente para grandes volúmenes de datos, pero exige compartir esa clave de forma segura.
*   **Asymmetric Encryption (Cifrado asimétrico)**: Esquema basado en un **par de claves matemáticamente relacionadas** (pública y privada). Lo que se cifra con una clave solo puede descifrarse con la otra (y viceversa en firmas).
*   **Public Key (Clave pública)**: Clave que puede compartirse libremente para cifrar mensajes dirigidos al propietario o verificar sus firmas digitales.
*   **Private Key (Clave privada)**: Clave secreta que debe mantenerse protegida en el dispositivo o HSM del propietario para descifrar datos o generar firmas digitales.

--------------------------------------------------------------------------------

#### Integridad, autenticación y funciones hash
*   **Hashing (Función hash / Resumen criptográfico)**: Transformación matemática unidireccional que convierte una entrada de tamaño arbitrario en una salida de longitud fija (*digest*). Es irreversible en la práctica y sirve para verificar integridad o almacenar contraseñas.
*   **Salt**: Valor aleatorio y único añadido a cada contraseña antes de aplicar el *hash*. Evita que dos contraseñas iguales produzcan el mismo *hash* y neutraliza tablas arcoíris (*rainbow tables*).
*   **Pepper**: Secreto adicional (compartido o guardado aparte de la base de datos, idealmente en un HSM o bóveda) combinado con la contraseña o el *hash* para dificultar ataques si se filtra la base de datos.
*   **HMAC (Hash-based Message Authentication Code)**: Código de autenticación de mensajes que combina una función *hash* con una **clave secreta** para verificar tanto la integridad como la autenticidad del origen.
*   **Digital Signature (Firma digital)**: Mecanismo criptográfico (usualmente con cifrado asimétrico y *hash*) que garantiza autenticidad, integridad y **no repudio** de un documento, código o mensaje.

--------------------------------------------------------------------------------

#### Algoritmos criptográficos
*   **AES (Advanced Encryption Standard)**: Estándar de cifrado simétrico por bloques (claves de 128, 192 o 256 bits) ampliamente adoptado para datos en reposo y en tránsito.
*   **RSA**: Algoritmo de cifrado asimétrico y firma digital basado en la dificultad de factorizar números enteros grandes. Hoy suele usarse con tamaños de clave altos (por ejemplo, 2048 o 3072+ bits) o migrarse gradualmente.
*   **ECC (Elliptic Curve Cryptography)**: Criptografía asimétrica basada en curvas elípticas que ofrece niveles de seguridad comparables a RSA con claves mucho más cortas, reduciendo consumo de CPU, memoria y ancho de banda.
*   **SHA-256**: Miembro de la familia SHA-2 que produce un resumen de 256 bits; es uno de los estándares más usados para integridad, certificados y cadenas de bloques.
*   **SHA-3**: Estándar de *hash* criptográfico (basado en Keccak) con una arquitectura distinta a SHA-2, útil como alternativa o respaldo ante debilidades teóricas futuras.
*   **MD5**: Algoritmo de *hash* antiguo de 128 bits que está **criptográficamente roto** (vulnerable a colisiones); no debe usarse para firmas, certificados ni contraseñas, solo para comprobaciones no críticas o legado.

--------------------------------------------------------------------------------

#### Infraestructura de clave pública (PKI) y certificados
*   **PKI (Public Key Infrastructure)**: Conjunto de políticas, hardware, software, procedimientos y autoridades que gestionan el ciclo de vida de claves públicas y certificados digitales.
*   **Certificate Authority (CA / Autoridad de certificación)**: Entidad de confianza que valida identidades y emite, firma o revoca certificados digitales.
*   **Digital Certificate (Certificado digital)**: Documento electrónico firmado por una CA que vincula una clave pública con una identidad (dominio, organización o dispositivo).
*   **X.509**: Formato estándar más común para certificados digitales y listas de revocación, utilizado en HTTPS/TLS, correo firmado y VPNs.
*   **Certificate Pinning (Fijación de certificados)**: Técnica en la que una aplicación o cliente confía únicamente en un certificado o clave pública específica (en lugar de aceptar cualquier CA del almacén del sistema) para reducir riesgos de *man-in-the-middle*.

--------------------------------------------------------------------------------

#### Intercambio de claves, transporte y futuro cuántico
*   **Key Exchange (Intercambio de claves)**: Método por el cual dos partes acuerdan una clave compartida (usualmente de sesión) sobre un canal que puede ser observado.
*   **Diffie-Hellman**: Protocolo de intercambio de claves que permite a dos partes derivar un secreto compartido sin transmitir la clave en sí por la red (en la práctica se usan variantes efímeras como ECDHE).
*   **TLS Handshake (Apretón de manos TLS)**: Secuencia inicial entre cliente y servidor para negociar la versión de TLS, el conjunto criptográfico, autenticar mediante certificado y establecer las claves de sesión.
*   **Perfect Forward Secrecy (PFS)**: Propiedad por la que se generan claves de sesión efímeras e independientes para cada conexión; si la clave privada a largo plazo se compromete después, el tráfico pasado no puede descifrarse.
*   **Quantum Cryptography (Criptografía cuántica)**: Enfoque que aprovecha principios de la mecánica cuántica (por ejemplo, QKD, distribución cuántica de claves) para detectar escuchas o proteger el intercambio de claves.
*   **Post-Quantum Cryptography (PQC / Criptografía post-cuántica)**: Algoritmos criptográficos clásicos (diseñados para ejecutarse en hardware convencional) resistentes a ataques de computadoras cuánticas relevantes, estandarizados para proteger datos a largo plazo.

--------------------------------------------------------------------------------

#### 🔗 Referencias
1. [NIST – Cryptographic Standards and Guidelines](https://csrc.nist.gov/projects/cryptographic-standards-and-guidelines)
2. [NIST – Post-Quantum Cryptography](https://csrc.nist.gov/projects/post-quantum-cryptography)
3. [Cloudflare – What is Encryption?](https://www.cloudflare.com/learning/ssl/what-is-encryption/)
4. [Cloudflare – What is TLS Handshake?](https://www.cloudflare.com/learning/ssl/what-is-tls-handshake/)
5. [OWASP – Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)
6. [RFC 5280 – Internet X.509 Public Key Infrastructure Certificate and CRL Profile](https://datatracker.ietf.org/doc/html/rfc5280)
