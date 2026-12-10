# 2. Vulnerabilidades y gestión de riesgos

---

## Estándares, catálogos y bases de datos

* **CVE (*Common Vulnerabilities and Exposures*)**: Es un identificador único y estandarizado (por ejemplo, `CVE-2021-44228`) que se asigna a una vulnerabilidad conocida para que todos los equipos, herramientas y reportes hablen exactamente del mismo fallo.
* Puedes consultar información y guías oficiales en [CVE.org](https://www.cve.org/CVERecord/UserGuide).
* **CVSS (*Common Vulnerability Scoring System*)**: Es una puntuación de **0.0 a 10.0** que mide la gravedad técnica de una vulnerabilidad. Evalúa factores como qué tan fácil es explotarla, si requiere interacción del usuario o privilegios y cuál sería el impacto en confidencialidad, integridad y disponibilidad.
* **CWE (*Common Weakness Enumeration*)**: Es un catálogo estandarizado de **tipos de debilidades o errores** en el diseño o código del software (por ejemplo, inyección SQL o validación insuficiente de entradas). Es muy útil mientras programas para prevenir fallos desde la raíz.
* **CPE (*Common Platform Enumeration*)**: Es un formato estándar para identificar productos concretos (sistemas operativos, aplicaciones, hardware y versiones) y relacionarlos con las vulnerabilidades que les afectan.
* Puedes buscar productos y CPEs en el buscador del [NIST NVD](https://nvd.nist.gov/products/cpe/search).
* **NVD (*National Vulnerability Database*)**: Es la base de datos oficial y gratuita del gobierno de Estados Unidos (administrada por el NIST) que centraliza información detallada sobre CVEs, puntuaciones CVSS, referencias técnicas y productos afectados.
* **EPSS (*Exploit Prediction Scoring System*)**: Es un modelo estadístico que estima la **probabilidad** (en porcentaje) de que una vulnerabilidad sea explotada en ataques reales durante los próximos **30 días**. Sirve para priorizar más allá de la gravedad teórica.
* **KEV (*Known Exploited Vulnerabilities*)**: Es un catálogo mantenido por **CISA** que reúne vulnerabilidades conocidas de las que existe evidencia de que **ya están siendo explotadas activamente**. Ayuda a los equipos a enfocar esfuerzos en lo que ya se está usando para atacar.

---

## Estado y ciclo de vida de una vulnerabilidad

* **Zero-Day (Día cero)**: Es una vulnerabilidad en software, hardware o *firmware* que **aún no es conocida por el fabricante** (o creador) y que **no tiene un parche disponible** cuando se descubre o se explota. El nombre viene de que el equipo tiene "cero días" de ventaja para haberlo corregido antes de su exposición.
* **One-Day Vulnerability (Día uno)**: Es una vulnerabilidad ya conocida y divulgada públicamente (muchas veces con un parche recién publicado o en camino), pero que **todavía no se ha aplicado** en muchos sistemas que la necesitan. *(En la práctica, cuando pasan más días desde que se hizo pública y sigue sin parchearse en ciertos equipos, también se suele hablar de vulnerabilidades **N-day**).*
* **Proof of Concept (PoC / Prueba de concepto)**: Es una demostración práctica y controlada (un script, comando o serie de pasos) que comprueba que una vulnerabilidad es realmente explotable y bajo qué condiciones ocurre, sin buscar causar daño malicioso.

---

## Gestión, evaluación y pruebas de seguridad

* **Vulnerability Management (Gestión de vulnerabilidades)**: Es el proceso continuo dentro de la gestión de riesgos para **descubrir, evaluar, priorizar, remediar (parchar o mitigar) y monitorear** vulnerabilidades en sistemas, redes o aplicaciones a lo largo del tiempo.
* **Vulnerability Assessment (Evaluación de vulnerabilidades)**: Es el proceso de revisar un sistema o entorno (frecuentemente con herramientas de escaneo) para detectar vulnerabilidades conocidas y debilidades antes de que un atacante las encuentre.
* **Patch Management (Gestión de parches)**: Es el proceso de probar y aplicar actualizaciones o parches de seguridad en software, sistemas operativos o *firmware* para corregir fallos conocidos. Suele formar parte clave de la gestión de vulnerabilidades.
* **Penetration Testing (*Pentesting* / Pruebas de penetración)**: Es una simulación autorizada de un ataque real para comprobar qué tan expuesta está una organización y qué podría lograr un atacante (como acceder a datos, escalar privilegios o mantener persistencia), para luego corregir los fallos. Suele dividirse en tres niveles según la información disponible:
* **Caja negra (*Black box*)**: Se realiza sin información interna previa del sistema, simulando a un atacante externo sin contexto.
* **Caja gris (*Grey box*)**: El evaluador recibe información parcial (por ejemplo, arquitectura general, algunos roles o credenciales limitadas).
* **Caja blanca (*White box*)**: Se cuenta con información o acceso amplio (código fuente, diagramas de arquitectura, permisos o configuraciones internas).
* **Security Audit (Auditoría de seguridad)**: Es una revisión formal (interna o externa) que evalúa si una organización cumple con políticas, normativas, controles y buenas prácticas de seguridad, abarcando procesos y gestión además de aspectos técnicos.
* **Fuzzing (*Fuzz testing*)**: Es una técnica de prueba automatizada que envía entradas aleatorias, inesperadas o malformadas a un programa, API, archivo o protocolo para provocar errores, bloqueos (*crashes*) o comportamientos anómalos que revelen fallos ocultos.

---

## Seguridad en código y cadena de suministro de software

* **SAST (*Static Application Security Testing*)**: Análisis automatizado del **código fuente** (sin ejecutar la aplicación) para detectar patrones inseguros o debilidades comunes, apoyándose en referencias como CWE y guías como OWASP.
* **DAST (*Dynamic Application Security Testing*)**: Pruebas automatizadas sobre la **aplicación ya desplegada y en ejecución** (por ejemplo, una aplicación web), enviando peticiones externas para detectar vulnerabilidades visibles en tiempo de ejecución.
* **IAST (*Interactive Application Security Testing*)**: Análisis que combina elementos de pruebas estáticas y dinámicas **mientras la aplicación está en ejecución**, observando el comportamiento interno del código y cómo fluyen los datos en tiempo real.
* **SCA (*Software Composition Analysis*)**: Práctica enfocada en revisar las **librerías, paquetes y dependencias de terceros / código abierto** que usa un proyecto para detectar versiones vulnerables, obsoletas o con riesgos asociados.
* **SBOM (*Software Bill of Materials*)**: Es un inventario detallado (como una "lista de ingredientes") de todos los componentes, librerías, módulos y dependencias que integran un software. Es fundamental para auditar y proteger la cadena de suministro (*supply chain*) del software.

---

## Divulgación y recompensas

* **Responsible Disclosure (Divulgación responsable)**: Proceso en el que quien encuentra una vulnerabilidad la reporta de forma privada al fabricante o responsable y le da un plazo razonable para corregirla antes de hacer públicos los detalles, reduciendo el riesgo de abuso malicioso.
* **Bug Bounty**: Programas organizados por empresas o plataformas donde se ofrecen recompensas (económicas, puntos o reconocimiento público) a investigadores éticos que reportan vulnerabilidades válidas dentro del alcance y las reglas establecidas.

---

## 🔗 Referencias

1. [CVE – Common Vulnerabilities and Exposures](https://www.cve.org/)
2. [TuxCare – CVE and CVSS](https://tuxcare.com/es/blog/cve-and-cvss/)
3. [MITRE – CWE](https://cwe.mitre.org/)
4. [Xygeni – What is CWE](https://xygeni.io/es/sscs-glossary/what-is-cwe-common-weakness-enumeration/)
5. [CrowdStrike – EPSS](https://www.crowdstrike.com/en-us/cybersecurity-101/exposure-management/exploit-prediction-scoring-system-epss/)
6. [CISA – Known Exploited Vulnerabilities Catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog)
7. [IBM – Zero-Day](https://www.ibm.com/mx-es/think/topics/zero-day)
8. [IBM – Patch Management](https://www.ibm.com/mx-es/think/topics/patch-management)
9. [IBM – Vulnerability Management](https://www.ibm.com/mx-es/think/topics/vulnerability-management)
10. [Fortinet – Vulnerability Assessment](https://www.fortinet.com/lat/resources/cyberglossary/vulnerability-assessment)
11. [Fortinet – Security Audit](https://www.fortinet.com/lat/resources/cyberglossary/security-audit)
12. [Fortra – Fuzzing in Cybersecurity](https://www.fortra.com/resources/guides/fuzzing-in-cybersecurity)
13. [CrowdStrike – IAST](https://www.crowdstrike.com/en-us/cybersecurity-101/cloud-security/interactive-application-security-testing-iast/)
14. [Black Duck – What is IAST](https://www.blackduck.com/glossary/what-is-iast.html)
15. [IBM – Software Composition Analysis](https://www.ibm.com/mx-es/think/topics/software-composition-analysis)
16. [Red Hat – What is SBOM](https://www.redhat.com/es/topics/security/what-is-sbom)
