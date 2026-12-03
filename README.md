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


## abajo de esto pones tu parte Daniel y despues borras este mensaje 