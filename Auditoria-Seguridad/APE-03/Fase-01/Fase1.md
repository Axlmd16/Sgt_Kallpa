
**Guía APE 03 — Fase 1: Modelado de Amenazas (DFD, STRIDE y DREAD)**

**1. Diagrama de Flujo de Datos (DFD)**

### 1.1 Diagrama de contexto

![Diagrama de contexto](./DFD_contexto.png)

### 1.2 Diagrama DFD Nivel 0

![Diagrama DFD Nivel 0](./DFD_nivel_0.png)

**2. Matriz de Amenazas STRIDE**

| **ID** | **Elemento del DFD**                                                      | **STRIDE** | **Amenaza concreta**                                                                                                                                                                                                                                                                                                         | **OWASP Top 10**                                                        | **Control de mitigación**                                                                                                                                                                                |
|--------|---------------------------------------------------------------------------|------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| AM-01  | P5: Seguimiento deportivo; E2: personal autenticado; F8                   | I / T / E  | **Hallazgo:** un usuario autenticado puede intentar acceder a evaluaciones ajenas cambiando su identificador. Las rutas GET, PUT y DELETE reciben la cuenta autenticada, pero no la utilizan para comprobar el propietario. Las evidencias anteriores documentan lectura, modificación y eliminación de evaluaciones ajenas. | A01: Control de acceso roto                                             | Comprobar en el servidor que el solicitante sea propietario del recurso o tenga un permiso explícito. Aplicar la autorización antes de consultar, modificar o eliminar evaluaciones y pruebas asociadas. |
| AM-02  | P2: Autenticación y cuentas; F4/F5                                        | S          | **Hallazgo:** get_current_account valida firma, expiración y sub, pero no exige que el JWT sea de acceso. El laboratorio anterior documentó que un refresh token funcionaba en una ruta protegida.                                                                                                                           | A07: Fallos de autenticación                                            | Añadir type=access al token de acceso y exigirlo en las rutas protegidas. Validar por separado tokens de acceso, renovación y recuperación.                                                              |
| AM-03  | P5: Creación de evaluaciones; F8                                          | S / T / R  | **Hallazgo en código:** create_evaluation guarda payload.user_id como evaluador. La identidad enviada por el cliente no se contrasta con la cuenta autenticada, lo que permite intentar atribuir una evaluación a otro usuario.                                                                                              | A01: Control de acceso roto                                             | Obtener el evaluador desde current_account.user_id. Las asignaciones a terceros deben requerir un permiso específico y quedar auditadas.                                                                 |
| AM-04  | P1: Frontend SPA; D1: almacenamiento del navegador; F3                    | I / S      | **Condición observada y escenario:** los tokens se guardan en localStorage. Si se ejecutara un script malicioso mediante XSS, podría leerlos y facilitar la suplantación de la sesión. No se demostró una explotación XSS.                                                                                                   | A05: Inyección; A07: Fallos de autenticación                            | Mantener el renderizado seguro de React y la CSP. Trasladar el refresh token a una cookie HttpOnly, Secure y SameSite, con protección CSRF cuando corresponda, y mantener el token de acceso en memoria. |
| AM-05  | P3: Usuarios y pasantes; P5: seguimiento; E2                              | E          | **Hallazgo de cobertura:** existen dependencias de autorización por rol, pero no se aplican de manera homogénea. Algunas operaciones de evaluaciones solo exigen autenticación, sin una comprobación adicional de permisos.                                                                                                  | A01: Control de acceso roto                                             | Definir una matriz de permisos para Administrator, Coach e Intern. Aplicar dependencias de autorización en el backend y comprobar también el acceso al objeto concreto.                                  |
| AM-06  | E1: Usuario público; P4: Deportistas y representantes; F1/F7              | I          | **Escenario:** una consulta pública por DNI o identificador podría permitir enumerar personas o revelar información de deportistas y representantes, incluidos menores, si devuelve campos excesivos.                                                                                                                        | A01: Control de acceso roto                                             | Revisar las respuestas públicas, devolver únicamente los datos necesarios, limitar consultas automatizadas y exigir autorización para información personal sensible.                                     |
| AM-07  | D2: PostgreSQL; F12: consultas SQL                                        | T / I      | **Escenario controlado:** concatenar entradas en una consulta SQL podría permitir modificar su lógica. Las búsquedas revisadas utilizan parámetros de SQLAlchemy y los ensayos existentes no demostraron SQLi.                                                                                                               | A05: Inyección                                                          | Conservar consultas parametrizadas, revisar cualquier SQL directo, validar tipos de entrada y utilizar una cuenta de base de datos con privilegios mínimos.                                              |
| AM-08  | P6: Reportes; D3: plantillas y buffers; F9/F10/F14                        | T / I      | **Escenario:** datos manipulados podrían interpretarse como contenido activo en reportes o incluir información fuera del alcance del solicitante. El proyecto utiliza plantillas Jinja y genera PDF, XLSX y CSV.                                                                                                             | A05: Inyección; A01: Control de acceso roto                             | Mantener el autoescape Jinja, evitar desactivar el escape con datos externos, comprobar permisos sobre los datos exportados y validar la salida según cada formato.                                      |
| AM-09  | P2: Renovación y recuperación; P1/D1: sesión                              | S          | **Hallazgo:** refresh_token devuelve el mismo refresh token. El cambio de contraseña revisado tampoco incorpora un mecanismo de revocación de los tokens emitidos. Una credencial comprometida podría seguir utilizándose mientras conserve su validez.                                                                      | A07: Fallos de autenticación                                            | Rotar refresh tokens, detectar reutilización y mantener un mecanismo de revocación o versión de sesión. Invalidar sesiones cuando cambie la contraseña o se detecte compromiso.                          |
| AM-10  | P7: Cliente del servicio de personas; D4: caché de token; E3; F15/F16/F17 | S / I / T  | **Escenario:** la exposición del token de integración permitiría actuar como la aplicación frente al servicio de personas. Una respuesta manipulada del servicio también podría introducir datos incorrectos en Kallpa.                                                                                                      | A07: Fallos de autenticación; A08: Fallos de integridad                 | Utilizar una cuenta de servicio con permisos mínimos, proteger y renovar el token, evitar registrarlo y validar la estructura y coherencia de las respuestas del microservicio.                          |
| AM-11  | D5: Variables de entorno y secretos; F13                                  | I / E      | **Escenario:** la exposición de archivos de configuración, imágenes o registros podría revelar credenciales o la clave JWT. No se afirma que exista una filtración confirmada.                                                                                                                                               | A02: Configuración de seguridad incorrecta; A04: Fallos criptográficos  | Excluir secretos del repositorio y de las imágenes, inyectarlos durante la ejecución, restringir su lectura y rotarlos si se exponen.                                                                    |
| AM-12  | E4: Servidor SMTP; F11: recuperación de contraseña                        | I / S      | **Escenario:** una cuenta de correo comprometida o la exposición de un enlace de recuperación podría facilitar el control de una cuenta de Kallpa. El código contempla SMTP SSL o STARTTLS.                                                                                                                                  | A07: Fallos de autenticación; A04: Fallos criptográficos                | Mantener transporte seguro y proteger las credenciales SMTP. Utilizar tokens de recuperación de un solo uso, con vencimiento y finalidad específica.                                                     |
| AM-13  | D6: MariaDB del servicio de personas; F18: JDBC                           | I / T      | **Escenario:** el acceso indebido a MariaDB permitiría consultar o alterar los datos maestros utilizados por el microservicio y, posteriormente, por Kallpa.                                                                                                                                                                 | A01: Control de acceso roto; A02: Configuración de seguridad incorrecta | Restringir el acceso de red y utilizar una cuenta de aplicación con privilegios mínimos. Separar credenciales administrativas y comprobar la recuperación de respaldos.                                  |
| AM-14  | Flujos HTTP del navegador, API y microservicio; límites TB1/TB2/TB4       | I / T / S  | **Condición de despliegue:** la configuración local utiliza HTTP. Si se expone así en una red no confiable, podrían interceptarse credenciales, tokens y datos personales.                                                                                                                                                   | A04: Fallos criptográficos                                              | Utilizar HTTPS en el acceso externo y proteger las comunicaciones entre servicios según el entorno. Restringir la exposición de los puertos internos.                                                    |
| AM-15  | P3/P4/P5: operaciones de modificación; E2                                 | R          | **Escenario apoyado por la revisión:** los registros técnicos no demuestran por sí solos una auditoría completa de quién modificó cada recurso. Un usuario podría negar una operación si no existe trazabilidad suficiente.                                                                                                  | A09: Fallos de registro y alertas de seguridad                          | Registrar identidad autenticada, acción, recurso, fecha, resultado e identificador de solicitud. Proteger los registros contra alteraciones y excluir tokens y contraseñas.                              |
| AM-16  | E1; P2: autenticación; P6: generación de reportes                         | D          | **Escenario:** solicitudes automatizadas de login, recuperación o reportes extensos podrían agotar capacidad del backend. No se realizó una prueba de carga para cuantificarlo.                                                                                                                                              | A06: Diseño inseguro                                                    | Limitar frecuencia, tamaño y concurrencia; establecer tiempos máximos; controlar intentos de autenticación y procesar reportes pesados mediante trabajos en segundo plano.                               |
| AM-17  | P1/P2/P7 y componentes de E3: dependencias e imágenes                     | T / E      | **Escenario:** una dependencia o imagen comprometida podría incorporar código malicioso a los componentes de Kallpa o a su integración.                                                                                                                                                                                      | A03: Fallos en la cadena de suministro de software                      | Mantener archivos de bloqueo, verificar procedencia, fijar versiones o digest, revisar actualizaciones y analizar dependencias e imágenes antes del despliegue.                                          |

**3. Priorización DREAD (3 amenazas principales)**


Escala adoptada: crítico, 9–10; alto, 7–\<9; medio, 4–\<7; bajo, 1–\<4.

<table style="width:96%;">
<colgroup>
<col style="width: 17%" />
<col style="width: 4%" />
<col style="width: 5%" />
<col style="width: 5%" />
<col style="width: 5%" />
<col style="width: 4%" />
<col style="width: 7%" />
<col style="width: 10%" />
<col style="width: 39%" />
</colgroup>
<thead>
<tr class="header">
<th><strong>Amenaza</strong></th>
<th><strong>D₁</strong></th>
<th><strong>R</strong></th>
<th><strong>E</strong></th>
<th><strong>A</strong></th>
<th><strong>D₂</strong></th>
<th><strong>Promedio</strong></th>
<th><strong>Nivel</strong></th>
<th><strong>Justificación</strong></th>
</tr>
<tr class="odd">
<th><strong>Top 1: AM-01 — IDOR en evaluaciones</strong></th>
<th>9</th>
<th>10</th>
<th>9</th>
<th>8</th>
<th>9</th>
<th>9,0</th>
<th>Crítico</th>
<th><p><strong>Daño 9:</strong> permite comprometer confidencialidad e
integridad y eliminar evaluaciones ajenas.</p>
<p><strong>Reproducibilidad 10:</strong> las evidencias anteriores
documentan lectura, modificación y eliminación con datos ficticios.</p>
<p><strong>Explotabilidad 9:</strong> requiere una cuenta válida y un
identificador, sin privilegios administrativos.</p>
<p><strong>Afectados 8:</strong> puede alcanzar evaluaciones de
distintos usuarios.</p>
<p><strong>Descubrimiento 9:</strong> los identificadores aparecen en
rutas y respuestas de la API.</p></th>
</tr>
<tr class="header">
<th><strong>Top 2: AM-02 — Confusión entre tokens de acceso y
renovación</strong></th>
<th>8</th>
<th>9</th>
<th>7</th>
<th>8</th>
<th>8</th>
<th>8,0</th>
<th>Alto</th>
<th><p><strong>Daño 8:</strong> permite utilizar una credencial de
renovación para operaciones protegidas.</p>
<p><strong>Reproducibilidad 9:</strong> el laboratorio anterior
documentó HTTP 200 usando un refresh token como acceso.</p>
<p><strong>Explotabilidad 7:</strong> exige obtener previamente un token
válido.</p>
<p><strong>Afectados 8:</strong> el defecto está en una dependencia
compartida por múltiples rutas.</p>
<p><strong>Descubrimiento 8:</strong> puede identificarse comparando
ambos tokens y revisando la autenticación.</p></th>
</tr>
<tr class="odd">
<th><strong>Top 3: AM-03 — Suplantación del evaluador</strong></th>
<th>7</th>
<th>9</th>
<th>8</th>
<th>6</th>
<th>8</th>
<th>7,6</th>
<th>Alto</th>
<th><p><strong>Daño 7:</strong> compromete la atribución y confiabilidad
de las evaluaciones.</p>
<p><strong>Reproducibilidad 9:</strong> el controlador utiliza
directamente payload.user_id; la comprobación dinámica específica
permanece pendiente.</p>
<p><strong>Explotabilidad 8:</strong> basta una sesión y enviar otro
identificador válido.</p>
<p><strong>Afectados 6:</strong> afecta principalmente a evaluadores y
registros que admiten esa asignación.</p>
<p><strong>Descubrimiento 8:</strong> el campo está visible en el
esquema de creación y en el controlador.</p></th>
</tr>
</thead>
<tbody>
</tbody>
</table>

**4. Preguntas de Control**

**1. ¿Por qué el modelado de amenazas debe realizarse sobre un diagrama
de flujo de datos (DFD) y no directamente sobre el código fuente? ¿Qué
papel cumplen los límites de confianza frente a amenazas de suplantación
y repudio?**

El DFD permite comprender la aplicación como un sistema completo:
identifica actores externos, procesos, almacenes de datos y
comunicaciones. Sobre esta representación se pueden analizar los
recorridos de la información y los puntos donde cambia su nivel de
confianza. La revisión del código complementa el modelo al comprobar si
los controles están implementados correctamente.

En Kallpa, el DFD permite seguir la información desde el navegador hasta
FastAPI, PostgreSQL, el servicio de personas y SMTP. Esto facilita
reconocer que una solicitud autenticada todavía necesita autorización
sobre el recurso solicitado. Por ejemplo, disponer de un JWT válido no
debería permitir modificar una evaluación de otro usuario.

Los límites de confianza indican dónde deben validarse nuevamente
identidad, permisos e integridad. Frente a la **suplantación**, el
servidor debe obtener la identidad desde una sesión validada y comprobar
la finalidad del token. En Kallpa esto también implica que el evaluador
no se acepte únicamente desde el user_id enviado por el navegador.

Frente al **repudio**, las operaciones deben dejar registros protegidos
que relacionen la identidad autenticada con la acción, el recurso, la
fecha y el resultado. Un identificador enviado por el cliente o un
registro técnico aislado no garantizan una atribución confiable. Por
ello, los límites de confianza orientan dónde aplicar autenticación,
autorización y auditoría.

**2. STRIDE clasifica las amenazas y DREAD las prioriza. ¿Qué aporta
cada metodología por separado y por qué es necesaria la priorización
cuando los recursos son limitados?**

STRIDE organiza las amenazas en seis categorías: suplantación,
manipulación, repudio, divulgación de información, denegación de
servicio y elevación de privilegios. Aplicarlo al DFD permite revisar
sistemáticamente los componentes y sus comunicaciones, identificar las
propiedades de seguridad comprometidas y proponer controles.

DREAD permite comparar las amenazas mediante daño, reproducibilidad,
explotabilidad, usuarios afectados y facilidad de descubrimiento. La
valoración ayuda a establecer un orden de atención, pero debe
justificarse con evidencias y revisarse cuando cambian la aplicación o
sus controles.

En Kallpa, el IDOR de evaluaciones recibe la mayor prioridad porque las
evidencias anteriores documentan acceso y modificaciones sobre registros
ajenos. Después se consideran la aceptación del refresh token como
acceso y la atribución del evaluador mediante un identificador enviado
por el cliente.

Cuando el tiempo y el personal son limitados, este orden permite dedicar
primero el esfuerzo a reducir los riesgos con mayor impacto y mejor
evidencia. Las amenazas restantes permanecen registradas para su
tratamiento posterior.
