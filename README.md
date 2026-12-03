# Proyecto ResiliEd: Nexo Académico Autónomo

**Subtítulo:** Plataforma de Contingencia y Continuidad Académica Local

| Dato | Información |
| :--- | :--- |
| **Institución** | Tecnológico de Software |
| **Materia** | Fundamentos de Computación |
| **Grupo** | 1°A TSU DSW |
| **Docente** | Ubaldo Narvaez Montoya |
| **Equipo** | Equipo 3 |
| **Integrantes** | 1. Poot Vázquez Emmanuel Alexander<br>2. Romero Laynas Daniel |
| **Repositorio** | `https://github.com/GuitarLove9800/ResiliEd-Nexo-Acad-mico-Aut-nomo.git` |

> **Nota sobre la integración del equipo:** Derivado de la reestructuración oficial reportada en la Actividad 11 (tras la baja de Aaron Diaz Alonzo), el Equipo 3 opera con dos integrantes activos que cubren de forma equilibrada todas las capas del proyecto.

---

## 1. Introducción

El presente repositorio concentra el desarrollo y la documentación técnica del proyecto integrador **Proyecto ResiliEd: Nexo Académico Autónomo** (*Plataforma de Contingencia y Continuidad Académica Local*), elaborado por el Equipo 3 en el Tecnológico de Software. Este trabajo integra la propuesta inicial (Actividad 09), el análisis y especificación de requerimientos (Actividad 11), el diseño y planificación de la solución (Actividad 12) y la entrega final (Actividad 14).

El proyecto responde a la vulnerabilidad operativa que enfrentan las instituciones educativas al depender exclusivamente de plataformas propietarias en la nube para sus procesos cotidianos de comunicación y recepción de evidencias. A través de una aplicación web ligera desplegada en red de área local (LAN), **ResiliEd** garantiza la continuidad académica básica sin dependencia de servidores externos.

---

## 2. Descripción de la Problemática

### Situación actual
Las instituciones educativas mantienen una dependencia total hacia plataformas centralizadas en la nube como Microsoft Teams o Google Classroom para emitir avisos, gestionar clases y recibir tareas. Aunque son herramientas completas en condiciones normales, carecen de un mecanismo local de respaldo controlado por el plantel cuando el servicio externo falla.

### Problema principal
Cuando los servicios en la nube sufren caídas globales, fallas en servidores de autenticación (como Azure Active Directory) o interrupciones imprevistas —como la caída de Outlook que inhabilitó Microsoft Teams—, el flujo de trabajo académico se detiene de manera inmediata, dejando a docentes y alumnos sin un canal institucional alternativo.

### Causas y consecuencias
* **Causas principales:**
  1. Dependencia exclusiva de infraestructuras en la nube administradas por terceros fuera del control técnico de la escuela.
  2. Centralización del inicio de sesión en servidores externos que bloquean el acceso aun cuando existe red local.
  3. Inexistencia de una plataforma web ligera de contingencia capaz de operar en `localhost` o en la red escolar (LAN).
* **Consecuencias en el entorno académico:**
  1. Incomunicación inmediata ante avisos urgentes o cambios de última hora.
  2. Imposibilidad de consultar instrucciones y fechas límite vigentes.
  3. Incapacidad técnica para entregar tareas críticas dentro del plazo establecido.
  4. Desorganización administrativa, saturación de medios informales y pérdida de trazabilidad horaria (*timestamp*).

### Justificación de la solución de software
Desarrollar una plataforma web propia, ligera y autónoma en servidor local (Node.js) con base de datos relacional (MySQL) permite conservar un tablero oficial de avisos prioritarios y un módulo de recepción de tareas con marca de tiempo y comprobante digital, sin costos de licencias ni dependencia de internet externo.

---

## 3. Objetivo del Proyecto

### Objetivo general
Desarrollar una plataforma web de contingencia ligera, autónoma y de despliegue local (**ResiliEd: Nexo Académico Autónomo**), dirigida a los docentes y estudiantes del Tecnológico de Software, que asegure la comunicación esencial y la entrega oportuna de actividades académicas ante caídas de las plataformas centrales en la nube, ofreciendo control de acceso por roles, tablero cronológico de avisos prioritarios y módulo de recepción de archivos con comprobante digital y marca de tiempo en base de datos.

### Resultado esperado
Un prototipo funcional desplegado y operativo en entorno local (`localhost` / LAN) donde docentes y estudiantes se autentican según su rol, se publican avisos y asignaciones con fecha límite, y se reciben archivos ligeros (`.pdf` o `.zip`) respaldados con *timestamp* en MySQL y acuse digital en pantalla.

---

## 4. Identificación de Usuarios y Necesidades

| Tipo de Usuario | Rol y Nivel de Acceso | Actividades Principales | Necesidades que Satisface el Sistema |
| :--- | :--- | :--- | :--- |
| **Profesor (Docente)** | Usuario principal con funciones administrativas académicas (Panel Docente). | Iniciar sesión, publicar avisos de contingencia, crear asignaciones con fecha/hora límite, consultar entregas y archivos recibidos, cerrar sesión. | Canal oficial inmediato sin dependencia de la nube; recepción centralizada de archivos; certeza auditable de la hora exacta de entrega (*timestamp*). |
| **Estudiante (Alumno)** | Usuario principal operativo de consulta y entrega (Panel Estudiantil). | Iniciar sesión, leer avisos en orden cronológico, consultar asignaciones activas, subir archivos (`.pdf` o `.zip`), visualizar comprobante digital, cerrar sesión. | Acceso rápido desde PC o móvil en red local; claridad en fechas límite; comprobante digital verificable de entrega puntual. |
| **Administrador Local (Equipo Técnico)** | Administración técnica de servidor y base de datos LAN. | Inicializar Node.js y MySQL, configurar IP en red LAN/`localhost`, ejecutar scripts de tablas y cuentas iniciales. | Despliegue ágil sin costos de alojamiento externo; integridad referencial y persistencia de datos. |

---

## 5. Requerimientos Funcionales

| Código | Nombre | Acción Concreta del Sistema | Resultado Esperado |
| :--- | :--- | :--- | :--- |
| **RF-01** | Autenticación de usuarios | Captura usuario y contraseña en el formulario de login y valida contra MySQL mediante consulta parametrizada. | Concede acceso si coinciden las credenciales o muestra mensaje de error en caso contrario. |
| **RF-02** | Redirección por rol | Identifica el rol del usuario autenticado (Profesor o Estudiante) y redirige a su panel correspondiente. | Restringe vistas exclusivas de cada perfil. |
| **RF-03** | Publicación de avisos prioritarios | Provee en el Panel Docente un formulario (título y descripción) que guarda el aviso en MySQL con fecha/hora del servidor. | El comunicado queda almacenado y visible de inmediato en el tablero. |
| **RF-04** | Visualización cronológica de avisos | Consulta los avisos en MySQL y los muestra en el Panel Estudiantil del más reciente al más antiguo. | Los alumnos visualizan los comunicados oficiales actualizados y ordenados. |
| **RF-05** | Registro de asignaciones académicas | Permite al docente crear tareas con título, instrucciones y fecha/hora límite en MySQL. | La asignación aparece activa en el módulo de entregas del estudiante. |
| **RF-06** | Validación de formato de archivos | Valida en cliente (JavaScript) y servidor (Node.js) que el archivo sea `.pdf` o `.zip` y no esté vacío. | Permite archivos válidos y rechaza extensiones no permitidas con una alerta clara. |
| **RF-07** | Almacenamiento local y Timestamp | Guarda el archivo físico en el directorio local `/uploads/` e inserta en MySQL la ruta y el *timestamp* del servidor. | Archivo resguardado y registro relacional inalterable con hora exacta de recepción. |
| **RF-08** | Emisión de comprobante digital | Despliega en pantalla un acuse con ID de entrega, nombre de tarea, archivo subido y *timestamp* oficial. | El estudiante obtiene confirmación visual verificable de su envío. |
| **RF-09** | Consulta docente de entregas | Lista en el Panel Docente los archivos recibidos por asignación, mostrando alumno, *timestamp*, estatus y enlace. | El profesor audita puntualidad y accede a los archivos para calificar. |
| **RF-10** | Cierre de sesión (Logout) | Finaliza la sesión activa desde cualquier panel y redirige al login. | Invalida la sesión y bloquea el acceso mediante retroceso del navegador. |

---

## 6. Requerimientos No Funcionales

| Código | Atributo de Calidad | Descripción | Criterio Medible de Cumplimiento |
| :--- | :--- | :--- | :--- |
| **RNF-01** | Disponibilidad y Autonomía Local | Operación autónoma en `localhost` o red LAN sin internet ni nube. | 100% de los módulos operativos con WAN desconectada mediante IP local o `127.0.0.1`. |
| **RNF-02** | Rendimiento y Latencia | Procesamiento ágil de vistas, consultas SQL y carga de archivos en LAN. | Vistas y consultas < 1.5 s (< 1500 ms); carga de archivos de hasta 10 MB < 3 s. |
| **RNF-03** | Seguridad de Datos | Protección de contraseñas y prevención de inyección SQL. | 100% de contraseñas con *hashing* y 100% de consultas parametrizadas (*prepared statements*). |
| **RNF-04** | Usabilidad y Diseño Responsivo | Maquetación con HTML5 semántico y CSS3 adaptable. | Sin desbordamiento horizontal desde 360 px (móvil) hasta 1920 px (escritorio). |
| **RNF-05** | Compatibilidad Multi-navegador | Uso de estándares nativos web (HTML5, CSS3, ES6+). | Operación verificada al 100% en Google Chrome, Mozilla Firefox y Microsoft Edge. |
| **RNF-06** | Control de Almacenamiento | Límite de peso por archivo para proteger el servidor local. | Restricción programada solo para `.pdf` y `.zip` de máximo 10 MB por entrega. |
| **RNF-07** | Confiabilidad y Precisión Horaria | Integridad referencial y reloj centralizado del servidor. | 100% de tablas transaccionales con `FOREIGN KEY` y `TIMESTAMP` (`YYYY-MM-DD HH:MM:SS`). |
| **RNF-08** | Mantenibilidad y Control de Versiones | Separación modular y versionado en GitHub. | 3 directorios (`frontend`, `backend`, `database`) e integración por ramas hacia `main`. |

## 7. Alcance y Limitaciones

### Dentro del alcance
* Despliegue de prototipo funcional en entorno local (`localhost`) y red de área local (LAN) sin costos de *hosting* ni licencias.
* Autenticación básica contra MySQL con distinción estricta entre roles **Profesor** y **Estudiante**.
* Tablero de avisos prioritarios con orden cronológico inverso.
* Módulo de asignaciones y entrega de archivos ligeros (`.pdf` o `.zip`, máx. 10 MB) con *timestamp* del servidor y comprobante digital.
* Interfaz web responsiva adaptable a computadoras y dispositivos móviles conectados a la red escolar.

### Fuera del alcance (Limitaciones)
1. **Infraestructura física y servidores dedicados:** Excluido por falta de presupuesto e instalaciones para hardware empresarial (rack, UPS, climatización y enlace dedicado).
2. **Acceso desde internet público (desde casa):** La plataforma opera estrictamente en la red LAN del plantel; exponerla a internet requeriría certificados SSL dedicados, WAF, protección anti-DDoS e inversión fuera del alcance.
3. **Streaming de video y videoconferencias:** Excluido por saturación de hardware local y complejidad de protocolos WebRTC/UDP.
4. **Chat instantáneo y mensajería síncrona:** Excluido por limitación curricular de primer cuatrimestre y plazo de 4 semanas.

---

## 8. Descripción General de la Solución

**ResiliEd** es una aplicación web responsiva de arquitectura **cliente-servidor ligera**. Los dispositivos de docentes y estudiantes (clientes) se conectan mediante navegador web a través de peticiones HTTP hacia la IP local del servidor **Node.js**.

El sistema se organiza en cuatro módulos principales:
1. **Autenticación y Control de Acceso:** Validación de credenciales con *hashing* y redirección por rol.
2. **Avisos Prioritarios:** Publicación docente y consulta cronológica estudiantil.
3. **Gestión y Entrega de Tareas:** Alta de asignaciones, doble validación de archivos (cliente y servidor) y resguardo físico en `/uploads/`.
4. **Certificación y Comprobantes:** Registro de marca de tiempo oficial en MySQL y emisión del acuse digital verificable.

---

## 9. Organización de Actividades y Responsabilidades

### Cronograma priorizado (4 semanas)

| N.° | Actividad | Prioridad | Dependencia | Fechas Estimadas |
| :---: | :--- | :---: | :--- | :--- |
| 1 | Configuración del repositorio GitHub (ramas) y estructura modular (`frontend`, `backend`, `database`). | Alta | Ninguna | 24 nov – 25 nov 2026 |
| 2 | Modelado relacional e implementación de scripts de tablas en MySQL. | Alta | Act. 1 | 26 nov – 28 nov 2026 |
| 3 | Montaje del servidor web local (Node.js) y pruebas de direccionamiento en LAN. | Alta | Act. 1 | 26 nov – 29 nov 2026 |
| 4 | Endpoints de autenticación (*hashing*), control de roles y cierre de sesión. | Alta | Act. 2, 3 | 30 nov – 03 dic 2026 |
| 5 | Maquetación responsiva (HTML5/CSS3) del Login, Panel Docente y Panel Estudiantil. | Alta | Act. 1 | 30 nov – 04 dic 2026 |
| 6 | Módulo de avisos prioritarios (publicación y listado cronológico). | Media | Act. 4, 5 | 05 dic – 08 dic 2026 |
| 7 | Módulo de asignaciones y carga de archivos (`.pdf`/`.zip`, máx. 10 MB) con *timestamp*. | Alta | Act. 4, 5 | 09 dic – 13 dic 2026 |
| 8 | Comprobante digital para el alumno y consulta de entregas para el docente. | Media | Act. 7 | 14 dic – 16 dic 2026 |
| 9 | Pruebas integrales en red LAN sin internet (Chrome, Firefox, Edge y móviles). | Baja | Act. 6, 8 | 17 dic – 19 dic 2026 |
| 10 | Corrección de errores finales, documentación y cierre del prototipo. | Baja | Act. 9 | 20 dic – 21 dic 2026 |

### Distribución de responsabilidades

| Integrante | Rol Principal | Responsabilidades |
| :--- | :--- | :--- |
| **Poot Vázquez Emmanuel Alexander** | Frontend Developer / UI & Local Infrastructure | Diseño responsivo (HTML5/CSS3), maquetación de paneles y formularios, validaciones en cliente (JS), configuración del servidor local y direccionamiento en red LAN, pruebas multi-navegador. |
| **Romero Laynas Daniel** | Backend Developer & Database Integration | Modelado relacional en MySQL con llaves foráneas, lógica de servidor en Node.js y endpoints HTTP, *hashing* de contraseñas, consultas SQL parametrizadas, gestión de archivos físicos y *timestamps*. |

---

## 10. Tecnologías Utilizadas, Ciclo de Vida y Metodología

* **Frontend:** HTML5 semántico, CSS3 adaptable (`@media`) y JavaScript (ES6+).
* **Backend:** Node.js (unificando JavaScript entre cliente y servidor).
* **Base de Datos:** MySQL con llaves foráneas y consultas parametrizadas.
* **Control de Versiones:** Git y GitHub.
* **Ciclo de Vida del Software:** Aplicado de forma estructurada en cinco fases: Análisis de requerimientos (Act. 11), Diseño y planificación (Act. 12), Implementación modular, Pruebas locales y Documentación final (Act. 14).
* **Metodología de Trabajo:** Enfoque **iterativo e incremental** apoyado en entregas parciales por módulo, reuniones de sincronización de 15 minutos dos veces por semana y gestión de ramas en GitHub (`main`, `feature/emmanuel`, `feature/daniel`) integradas mediante **Pull Requests**.

---

## 11. Pruebas y Estado del Proyecto

* **Funcionalidades verificadas:** Inicio de sesión con distinción de roles, visualización cronológica de avisos, validación de extensiones (`.pdf`/`.zip`) y rechazo de formatos inválidos, control de peso máximo de 10 MB, generación de marca de tiempo oficial y emisión de comprobante digital.
* **Errores detectados y corregidos:** Ajuste de diseño responsivo para evitar desbordamiento horizontal en pantallas móviles de 360 px y validación doble (cliente y servidor) para impedir envíos vacíos.
* **Posibles mejoras futuras:** Incorporación de descarga masiva de entregas para el docente, respaldo automático programado de la base de datos local y notificaciones en tiempo real dentro de la LAN.

---

## 12. Conclusión

El desarrollo de **ResiliEd: Nexo Académico Autónomo** demuestra que es posible mitigar la dependencia hacia plataformas propietarias en la nube mediante una solución de software ligera, acotada a las capacidades de primer cuatrimestre y completamente operativa en la red local del plantel.

A lo largo de las actividades 09, 11, 12 y 14 se consolidó la aplicación práctica del ciclo de vida del software, el diseño modular cliente-servidor, las pruebas funcionales y el trabajo colaborativo en GitHub con ramas y Pull Requests, sentando una base técnica sólida para continuar escalando el prototipo en futuros cuatrimestres.