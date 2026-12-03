# Fase 1 — Diagrama de Flujo de Datos (DFD de Contexto y Nivel 0)

**Asignatura:** Software Security (E2C8A4 · Ciclo 8) · Universidad Nacional de Loja  
**Docente:** Valeria Herrera Salazar  
**Práctica:** APE 03 · Semana 9 · Fase 1 · Sesión 1 — Jueves 03 de diciembre de 2026 (09h30 – 11h30)  
**Proyecto:** Sgt_Kallpa / Kallpa UNL  
**Integrantes:** Jostin Santiago Jimenez Ulloa; Jhostin Alexander Tapia Marquez; Elias Sebastian Poma Granda.

## Artefactos de la fase

- **Diagrama editable en draw.io (diagrams.net):** [dfd-kallpa-unl.drawio](dfd-kallpa-unl.drawio) — incluye dos pestañas: **DFD de Contexto** y **DFD Nivel 0**, listas para abrir en <https://app.diagrams.net/> o draw.io Desktop y exportar a PNG/PDF.
- **Plantilla de validación entre pares:** [validacion-entre-pares.md](validacion-entre-pares.md) — formato para el intercambio con otra pareja del aula y el registro de correcciones aplicadas.

---

## 1. Repaso de literatura: Modelado de amenazas, DFD y Seven Touchpoints

### 1.1 Modelado de amenazas (Threat Modeling)
El modelado de amenazas es la identificación **sistemática** de las amenazas sobre un diseño concreto, en el momento en que corregir es barato («diseñar la defensa antes del código»). Se estructura en torno a **las cuatro preguntas de Shostack (*Threat Modeling*, 2014)**:
1. **¿Qué estamos construyendo?** — Diagramar el sistema: componentes, datos y límites de confianza (objetivo central de esta Sesión 1).
2. **¿Qué puede salir mal?** — Aplicar un método estructurado: **STRIDE** sobre cada elemento del DFD (Sesión 2).
3. **¿Qué vamos a hacer al respecto?** — Diseñar controles y requisitos derivados, priorizando con **DREAD** y árboles de ataque.
4. **¿Lo hicimos bien?** — Verificar (validación entre pares), re-priorizar y repetir en cada cambio mayor.

El modelo es un **documento vivo** del repositorio: no se modela una sola vez, sino que se actualiza al diseñar una funcionalidad nueva, al integrar un componente externo (como el microservicio de personas) o antes de exponer endpoints públicos.

### 1.2 Elementos del Diagrama de Flujo de Datos (DFD) y vínculo con STRIDE
Un DFD enfocado en seguridad modela cómo ingresan, se transforman, viajan y se almacenan los datos dentro de la aplicación, usando cinco elementos fundamentales y preparando directamente el análisis **STRIDE** de la Sesión 2:

| Elemento | Notación estándar (draw.io) | Propósito en el DFD | Amenazas STRIDE típicas (preparación Sesión 2) |
|---|---|---|---|
| **Entidad externa (`E`)** | Rectángulo sólido | Actores humanos o sistemas externos fuera del control directo de la aplicación que originan o reciben datos. | **S** (Suplantación), **R** (Repudio) |
| **Proceso (`P`)** | Círculo / elipse | Módulo, API, controlador o servicio que recibe entradas, aplica lógica de negocio/validación y produce salidas. | **S, T, R, I, D, E** (las seis, foco en escalada de privilegios) |
| **Almacén de datos (`D`)** | Rectángulo abierto en los lados (líneas paralelas) | Persistencia o estado en reposo: bases de datos, caché en memoria, `localStorage`, archivos o variables de entorno. | **T** (Tampering), **I** (Divulgación), **R** (Negar escrituras), **D** |
| **Flujo de datos (`F`)** | Flecha direccional etiquetada | Movimiento de datos específicos entre elementos, indicando **qué dato viaja** y el protocolo/canal. | **T** (Manipulación), **I** (Interceptación), **D** |
| **Límite de confianza (`TB`)** | Recuadro o línea discontinua roja | Frontera donde cambia el nivel de privilegio o confianza (Internet ↔ red interna, cliente ↔ servidor, servidor ↔ BD/externos). | **Todo lo que cruza la frontera se valida**: es donde nacen la mayoría de los ataques. |

### 1.3 Relación con Seven Touchpoints (Gary McGraw, 2006)
La metodología **Seven Touchpoints** (*Software Security: Building Security In*, McGraw, 2006) ancla las prácticas de seguridad directamente sobre los artefactos que todo proyecto ya produce, adoptándose de forma incremental a lo largo del ciclo de vida. En la secuencia trabajada en clase, el DFD y el modelado de amenazas corresponden al **Touchpoint 3 (Diseño)** y se conectan con los demás puntos de contacto:

| Fase del SDLC | # | Touchpoint | Relación con el DFD de Kallpa UNL |
|---|---|---|---|
| **Requisitos** | 1 | Casos de abuso | Las entidades externas (`E1`, `E2`) y sus flujos permiten derivar escenarios de abuso (enumeración por DNI, abuso de roles `Intern`). |
| **Requisitos** | 2 | Requisitos de seguridad (basados en riesgos) | Los límites de confianza (`TB1–TB4`) traducen riesgos en requisitos concretos (TLS, RBAC server-side, aislamiento de puertos). |
| **Diseño** | **3** | **Análisis de riesgo arquitectónico (modelado de amenazas)** *(este tema)* | **Núcleo de la Fase 1:** el DFD de Contexto y Nivel 0 documenta la arquitectura real para aplicar STRIDE, priorización DREAD y árboles de ataque. |
| **Código** | 4 | Revisión de código asistida por herramientas (SAST) | Los procesos que cruzan fronteras (`P2–P7`) indican qué routers y clientes HTTP priorizar en auditoría estática (Bandit/Ruff). |
| **Pruebas** | 5 | Pruebas de seguridad basadas en riesgo | Cada flujo que cruza `TB2` o `TB4` orienta pruebas dirigidas (control de acceso, IDOR, inyección). |
| **Validación** | 6 | Pruebas de penetración externas | Las fronteras expuestas (`TB1`, `TB2`) delimitan la superficie real para pruebas de penetración. |
| **Operación** | 7 | Seguridad en operación y respuesta | Identifica activos y canales críticos (`D2`, `D5`, `E3`, `E4`) para monitoreo, logs inmutables y respuesta a incidentes. |

> **Criterio de logro de la Fase 1 (Sesiones 1 y 2):** *«El modelo cubre todos los elementos del DFD y cada amenaza tiene control asignado y prioridad justificada»*. Esta Sesión 1 completa la base arquitectónica (DFD + validación entre pares) para construir en la Sesión 2 la matriz STRIDE elemento por elemento con puntuación DREAD justificada con evidencia.

---

## 2. Arquitectura real de Kallpa UNL reflejada en el DFD

La descomposición se basa estrictamente en el código fuente y la configuración de despliegue del repositorio:

- **Despliegue y red:** [docker-compose.yml](../../../docker-compose.yml) (contenedores `kallpa-frontend`, `kallpa-backend`, `kallpa-postgres`, `springboot-app`, `mariadb-db` y tarea `kallpa-person-ms-init`).
- **Frontend SPA:** [AppRouter.jsx](../../../FrontendFutbol/src/app/router/AppRouter.jsx), [http.js](../../../FrontendFutbol/src/app/config/http.js), [roles.js](../../../FrontendFutbol/src/app/config/roles.js).
- **Backend FastAPI:** [main.py](../../../BackendFutbol/main.py), routers en [BackendFutbol/app/services/routers/](../../../BackendFutbol/app/services/routers/), seguridad JWT/bcrypt en [security.py](../../../BackendFutbol/app/utils/security.py).
- **Integraciones externas:** cliente HTTP al microservicio de personas en [person_client.py](../../../BackendFutbol/app/client/person_client.py) y [person_auth.py](../../../BackendFutbol/app/client/person_auth.py); cliente SMTP en [email_client.py](../../../BackendFutbol/app/utils/email_client.py).
- **Reportes:** [report_service.py](../../../BackendFutbol/app/services/report_service.py) (Jinja2 + WeasyPrint para PDF, Pandas para XLSX/CSV).

---

## 3. DFD de Contexto (Nivel de Contexto)

El DFD de Contexto presenta al sistema **Kallpa UNL (`P0`)** como un único proceso rodeado por sus entidades externas y los límites de confianza principales.

```mermaid
flowchart LR
    subgraph TB1["Límite de Confianza TB1: Internet / Usuarios Externos"]
        E1["E1: Usuario Público / Solicitante"]
        E2["E2: Personal Autenticado<br/>(Administrator, Coach, Intern)"]
    end

    subgraph TB_SYS["Sistema Kallpa UNL (Red Interna Docker)"]
        P0(("P0: Sistema Web<br/>Kallpa UNL<br/>(Frontend React + API FastAPI<br/>+ PostgreSQL)"))
    end

    subgraph TB4["Límite de Confianza TB4: Servicios Externos"]
        E3["E3: Microservicio de Personas<br/>(Spring Boot :8096 + MariaDB :3306)"]
        E4["E4: Servidor de Correo SMTP<br/>(STARTTLS / SSL)"]
    end

    E1 -- "F1: Formularios inscripción, DNI,<br/>login, solicitud reset" --> P0
    P0 -- "F2: Confirmación registro,<br/>datos representante, vistas públicas" --> E1

    E2 -- "F3: Credenciales, JWT Bearer,<br/>gestión usuarios/atletas/evaluaciones/filtros" --> P0
    P0 -- "F4: Tokens JWT, paneles por rol,<br/>estadísticas, reportes PDF/XLSX/CSV" --> E2

    P0 -- "F5: Login servicio + CRUD personas<br/>(HTTP REST :8096)" --> E3
    E3 -- "F6: Token servicio Bearer +<br/>datos de identidad de personas" --> P0

    P0 -- "F7: Correos con contraseña temporal<br/>y enlace/token de recuperación" --> E4
    E4 -- "F8: Estado de entrega SMTP" --> P0
```

---

## 4. DFD Nivel 0 (Descomposición por módulos, almacenes y límites de confianza)

### 4.1 Inventario explícito de elementos

#### Entidades externas
| ID | Entidad externa | Descripción y evidencia |
|---|---|---|
| `E1` | **Usuario Público / Solicitante** | Visitante no autenticado que consulta la portada, registra deportistas de club o menores de escuela, busca representante por DNI, inicia sesión o solicita recuperación de contraseña (`AppRouter.jsx`). |
| `E2` | **Personal Autenticado (`Administrator`, `Coach`, `Intern`)** | Usuarios con cuenta activa en `accounts` y rol asignado (`rol.py`). `Administrator` gestiona usuarios y representantes; `Coach` gestiona pasantes, seguimiento y reportes; `Intern` accede a seguimiento. |
| `E3` | **Microservicio de Personas (Spring Boot)** | Servicio externo (`joseguaman1/users-docker:v1`, puerto `8096`) con base de datos propia `MariaDB 11` (`sportDB`, puerto `3306`). Almacena y gestiona datos maestros de personas (`person_client.py`). |
| `E4` | **Servidor de Correo SMTP** | Servidor externo configurado vía `SMTP_HOST`/`SMTP_PORT` (`email_client.py`) encargado de enviar credenciales temporales y enlaces de recuperación de contraseña. |

#### Procesos
| ID | Proceso | Módulos / Routers reales |
|---|---|---|
| `P1` | **Frontend SPA (React 19 / Nginx)** | Contenedor `kallpa-frontend` (`5173 → 80`), `AppRouter.jsx`, `ProtectedRoute.jsx`, `RoleRoute.jsx`, cliente Axios `http.js` con interceptores JWT y refresh automático. |
| `P2` | **Módulo de Autenticación y Cuentas** | `account_router.py`, `account_controller.py`, `security.py` (`/api/v1/accounts/*`: login, bcrypt, emisión/validación JWT, refresh token, cambio y recuperación de contraseña). |
| `P3` | **Módulo de Usuarios y Pasantes** | `user_router.py`, `user_controller.py` (`/api/v1/users/*`: CRUD de usuarios, consulta `/me`, activación/desactivación, promoción de atleta a pasante). |
| `P4` | **Módulo de Deportistas y Representantes** | `athlete_router.py`, `representative_router.py` (`/api/v1/athletes/*`, `/api/v1/representatives/*`: inscripción pública club/escuela, búsqueda por DNI, actualización y estado). |
| `P5` | **Módulo de Seguimiento Deportivo** | `attendance_router.py`, `evaluation_router.py`, `sprint_test_router.py`, `endurance_test_router.py`, `yoyo_test_router.py`, `technical_assessment_router.py`, `statistic_router.py`. |
| `P6` | **Módulo de Reportes** | `report_router.py`, `report_controller.py`, `report_service.py`, `chart_generator.py` (generación de reportes de asistencia, pruebas y estadísticas en PDF/XLSX/CSV solo para `Administrator` y `Coach`). |
| `P7` | **Cliente de Integración de Personas** | `person_client.py`, `person_auth.py`, `person_ms_service.py`, `scripts/init_person_ms.py` (autenticación de servicio contra Spring Boot y operaciones REST sobre personas). |

#### Almacenes de datos
| ID | Almacén de datos | Tipo y contenido real |
|---|---|---|
| `D1` | **`localStorage` del Navegador** | Almacén en cliente: `access_token`, `refresh_token`, rol y datos de sesión del usuario (`http.js`, `RoleRoute.jsx`). |
| `D2` | **PostgreSQL 16 (`futbol_db`)** | Base de datos relacional principal (`:5432`): tablas `accounts`, `users`, `athletes`, `representatives`, `attendances`, `evaluations`, `tests` (sprint, endurance, yoyo, technical), `statistics`. |
| `D3` | **Plantillas HTML y Buffers de Reportes** | Sistema de archivos/memoria en backend: plantillas Jinja2 (`app/templates`) y buffers `BytesIO` generados por WeasyPrint/Pandas para PDF, XLSX y CSV (`report_service.py`). |
| `D4` | **Caché en Memoria de Token MS Personas** | Estado en memoria del proceso FastAPI (`PersonAuthService._token` en `person_auth.py`) que retiene el JWT Bearer del servicio de personas. |
| `D5` | **Variables de Entorno y Secretos (`.env`)** | Archivo de configuración (`BackendFutbol/.env`, `config.py`): `JWT_SECRET`, credenciales PostgreSQL, `SMTP_*`, `PERSON_MS_*`, `DEFAULT_ADMIN_*`. |
| `D6` | **MariaDB 11 (`sportDB`)** | Base de datos externa (`:3306`) exclusiva del microservicio Spring Boot de personas (`docker-compose.yml`). |

#### Límites de confianza (Trust Boundaries)
| ID | Frontera | Cambio de confianza | Riesgo principal asociado |
|---|---|---|---|
| `TB1` | **Internet / Usuario ↔ Navegador SPA (`:5173`)** | Red externa no confiable hacia el navegador del cliente (Nginx entrega SPA). | Intercepción en tránsito sin TLS, XSS, manipulación del cliente y `localStorage` (`D1`). |
| `TB2` | **Navegador SPA ↔ API Backend FastAPI (`:8001/api/v1`)** | Cliente no confiable hacia servidor de aplicación (zona autenticada JWT y endpoints públicos). | Bypass de RBAC (diferencias Frontend vs Backend), IDOR, fuerza bruta en login, enumeración por DNI (`/representatives/by-dni/{dni}`), inyección en parámetros. |
| `TB3` | **Backend FastAPI ↔ Capa de Datos Interna (`D2`, `D3`, `D5`)** | Servidor de aplicación hacia PostgreSQL (`:5432`), plantillas y secretos `.env`. | Exposición del puerto `5432` al host, fuga de secretos `.env`, consultas indebidas o modificación de registros. |
| `TB4` | **Backend FastAPI ↔ Servicios Externos (`E3` + `D6`, `E4`)** | Red interna de la aplicación hacia el microservicio externo de personas (`:8096`) y el servidor SMTP externo. | Credenciales de servicio comprometidas, comunicación HTTP sin TLS con `:8096`, código externo no auditable (`users-docker:v1`), fallo o abuso de correo SMTP. |

### 4.2 Tabla de flujos de datos (Nivel 0)

| ID | Origen | Destino | Dato que viaja | Protocolo / Canal | Cruza TB |
|---|---|---|---|---|---|
| `F1` | `E1` Usuario Público | `P1` Frontend SPA | Formularios de inscripción (atleta/menor/representante), DNI, correo/contraseña, solicitud de recuperación | HTTP (`:5173`) | `TB1` |
| `F2` | `E2` Personal Autenticado | `P1` Frontend SPA | Credenciales de acceso, acciones CRUD (usuarios, atletas, asistencia, evaluaciones, filtros de reportes) | HTTP (`:5173`) | `TB1` |
| `F3` | `P1` Frontend SPA | `D1` `localStorage` | Lectura/escritura de `access_token`, `refresh_token` y rol de usuario | DOM Web Storage | Interno cliente |
| `F4` | `P1` Frontend SPA | `P2` Autenticación y Cuentas | Credenciales (`email`, `password`), `refresh_token`, token de reset y nueva contraseña | HTTP REST JSON (`/api/v1/accounts/*`) | `TB2` |
| `F5` | `P2` Autenticación y Cuentas | `P1` Frontend SPA | Par de tokens JWT (`access_token`, `refresh_token`), perfil básico y estado de sesión | HTTP REST JSON | `TB2` |
| `F6` | `P1` Frontend SPA | `P3` Usuarios y Pasantes | JWT Bearer + datos de creación/edición de usuarios y promoción de pasantes | HTTP REST JSON (`/api/v1/users/*`) | `TB2` |
| `F7` | `P1` Frontend SPA | `P4` Deportistas y Representantes | Formularios públicos de inscripción, consulta `by-dni/{dni}`, o JWT Bearer + CRUD de deportistas/representantes | HTTP REST JSON (`/api/v1/athletes/*`, `/api/v1/representatives/*`) | `TB2` |
| `F8` | `P1` Frontend SPA | `P5` Seguimiento Deportivo | JWT Bearer + registros masivos de asistencia, evaluaciones, pruebas (sprint, resistencia, Yo-Yo, técnica) y filtros estadísticos | HTTP REST JSON (`/api/v1/attendances/*`, `/evaluations/*`, `/*-tests/*`, `/statistics/*`) | `TB2` |
| `F9` | `P1` Frontend SPA | `P6` Reportes | JWT Bearer (`Administrator`/`Coach`) + filtros (tipo, formato PDF/XLSX/CSV, fechas, atleta) | HTTP REST JSON (`/api/v1/reports/*`) | `TB2` |
| `F10` | `P6` Reportes | `P1` Frontend SPA | Archivo binario descargable del reporte (PDF, XLSX o CSV) | HTTP Binary Stream | `TB2` |
| `F11` | `P2` Autenticación y Cuentas | `E4` Servidor SMTP | Correo con contraseña temporal o enlace con token de recuperación de contraseña | SMTP (`STARTTLS`/`SSL`) | `TB4` |
| `F12` | `P2`, `P3`, `P4`, `P5`, `P6` | `D2` PostgreSQL (`futbol_db`) | Consultas SQL parametrizadas (SQLAlchemy): cuentas, hashes bcrypt, usuarios, atletas, representantes, asistencias, evaluaciones, pruebas y estadísticas | TCP/SQL (`:5432`) | `TB3` |
| `F13` | `P2`, `P7` | `D5` Variables `.env` | Lectura de `JWT_SECRET`, credenciales DB, `SMTP_*`, `PERSON_MS_ADMIN_*` | Lectura de entorno/archivo | `TB3` |
| `F14` | `P6` Reportes | `D3` Plantillas y Buffers | Lectura de plantillas HTML Jinja2 (`app/templates`) y renderizado en memoria (`BytesIO`) | Filesystem / Memoria | `TB3` |
| `F15` | `P3`, `P4` | `P7` Cliente MS Personas | Solicitud interna de creación, actualización o consulta de datos personales (DNI, nombres, contacto) | Llamada interna Python | Interno backend |
| `F16` | `P7` Cliente MS Personas | `D4` Caché Token MS Personas | Almacenamiento y lectura del token Bearer del microservicio (`PersonAuthService._token`) | Memoria proceso | Interno backend |
| `F17` | `P7` Cliente MS Personas | `E3` Microservicio Personas | Credenciales de servicio (`/api/person/login`) y peticiones REST CRUD de personas con token Bearer | HTTP REST (`http://app:8096`) | `TB4` |
| `F18` | `E3` Microservicio Personas | `D6` MariaDB (`sportDB`) | Persistencia y consulta JDBC/Hibernate de entidades de personas y cuentas del MS | TCP/JDBC (`:3306`) | Interno MS externo |

### 4.3 Vista Mermaid de referencia (Nivel 0)

> El diagrama principal entregable con simbología DFD completa y límites de confianza visuales está en [dfd-kallpa-unl.drawio](dfd-kallpa-unl.drawio).

```mermaid
flowchart TB
    subgraph TB1["TB1: Internet / Actores Externos"]
        E1["E1: Usuario Público"]
        E2["E2: Personal Autenticado<br/>(Admin / Coach / Intern)"]
    end

    subgraph CLIENT["Zona Cliente (Navegador)"]
        P1(("P1: Frontend SPA<br/>React 19 / Nginx :5173"))
        D1[("D1: localStorage<br/>JWT + Rol")]
    end

    subgraph TB2["TB2: Backend API FastAPI (:8001/api/v1)"]
        P2(("P2: Autenticación<br/>y Cuentas"))
        P3(("P3: Usuarios<br/>y Pasantes"))
        P4(("P4: Deportistas y<br/>Representantes"))
        P5(("P5: Seguimiento<br/>Deportivo"))
        P6(("P6: Generación<br/>de Reportes"))
        P7(("P7: Cliente MS<br/>Personas"))
        D4[("D4: Caché Memoria<br/>Token MS Personas")]
    end

    subgraph TB3["TB3: Almacenamiento Interno"]
        D2[("D2: PostgreSQL 16<br/>futbol_db :5432")]
        D3[("D3: Plantillas Jinja2<br/>y Buffers PDF/XLSX/CSV")]
        D5[("D5: Archivo .env<br/>Secretos y Config")]
    end

    subgraph TB4["TB4: Servicios Externos"]
        E3["E3: Microservicio Personas<br/>Spring Boot :8096"]
        D6[("D6: MariaDB 11<br/>sportDB :3306")]
        E4["E4: Servidor SMTP<br/>STARTTLS / SSL"]
    end

    E1 -- "F1: Inscripción, DNI, login" --> P1
    E2 -- "F2: Credenciales, gestión, filtros" --> P1
    P1 <-- "F3: JWT y rol" --> D1

    P1 <-- "F4/F5: Login, JWT, reset" --> P2
    P1 -- "F6: JWT + CRUD usuarios/pasantes" --> P3
    P1 -- "F7: Inscripción, DNI, CRUD atletas" --> P4
    P1 -- "F8: JWT + asistencia/pruebas/stats" --> P5
    P1 <-- "F9/F10: Filtros / PDF-XLSX-CSV" --> P6

    P2 <-- "F12: Cuentas/bcrypt" --> D2
    P3 <-- "F12: Usuarios/roles" --> D2
    P4 <-- "F12: Atletas/repres." --> D2
    P5 <-- "F12: Asistencia/evals/tests" --> D2
    P6 -- "F12: Consultas agregadas" --> D2

    P2 -. "F13: JWT_SECRET, SMTP" .- D5
    P7 -. "F13: PERSON_MS_*" .- D5
    P6 <-- "F14: Templates y BytesIO" --> D3

    P3 -- "F15: Datos persona" --> P7
    P4 -- "F15: Datos persona" --> P7
    P7 <-- "F16: Token Bearer MS" --> D4

    P2 -- "F11: Clave temp / reset token" --> E4
    P7 <-- "F17: REST + Bearer :8096" --> E3
    E3 <-- "F18: JDBC :3306" --> D6
```

---

## 5. Cómo abrir y exportar el diagrama en draw.io

1. Abre <https://app.diagrams.net/> (o draw.io Desktop).
2. Selecciona **Archivo → Abrir desde → Dispositivo** y carga [dfd-kallpa-unl.drawio](dfd-kallpa-unl.drawio).
3. Verás dos pestañas en la parte inferior:
   - **DFD de Contexto**
   - **DFD Nivel 0**
4. Tras la revisión con la otra pareja en clase, aplica los ajustes directamente en el archivo, guárdalo y exporta cada pestaña como PNG o PDF (**Archivo → Exportar como → PNG/PDF**) para adjuntar a la entrega si lo solicita el aula virtual.
5. Registra todas las observaciones y correcciones en [validacion-entre-pares.md](validacion-entre-pares.md).

---

## 6. Referencias

- McGraw, G. (2006). *Software Security: Building Security In*. Addison-Wesley.
- Shostack, A. (2014). *Threat Modeling: Designing for Security*. Wiley.
- OWASP. *Threat Modeling Cheat Sheet*.
- Microsoft. *STRIDE Threat Modeling Guidance*.
- Material de clase: *Seven Touchpoints y Modelado de Amenazas* (Software Security · E2C8A4 · Ciclo 8, Docente: Valeria Herrera Salazar, UNL).
