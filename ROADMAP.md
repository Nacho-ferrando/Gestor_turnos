# Organización Cronológica del Proyecto — Gestor de Turnos

La regla principal para avanzar sin trabarse es **construir de adentro hacia afuera**: primero se diseña la base de datos y las reglas del negocio, después se asegura que no se puedan reservar turnos duplicados y **recién al final se arman las pantallas web**.

```mermaid
flowchart LR
    E1[1. Base y diseño] --> E2[2. Esqueleto Back + BD]
    E2 --> E3[3. Login y Roles]
    E3 --> E4[4. Turnos y Concurrencia]
    E4 --> E5[5. Cierre y Métricas]
    E5 --> E6[6. Pantallas Web]
    E6 --> E7[7. Pruebas y Deploy]
```

---

## Etapa 1 — Preparar la base y diseñar las tablas

**Objetivo:** dejar el proyecto ordenado y saber exactamente qué datos se van a guardar antes de escribir código.

**Qué hay que hacer:**
- [ ] Decidir si el sistema va a ser para **un solo comercio** o para **varias empresas** (si querés venderlo a distintos locales, conviene sumar la tabla `empresas` desde el primer día).
- [ ] Crear el repositorio único (monorepo) con dos carpetas principales: `backend/` y `frontend/`, más un `.gitignore` que ignore `.idea/`, `target/`, `node_modules/` y `.env`.
- [ ] Configurar `docker-compose.yml` para levantar **PostgreSQL** en tu compu con un solo comando.
- [ ] Dibujar el diagrama de tablas (DER): `usuarios`, `empleados`, `servicios`, `disponibilidad_semanal`, `excepcion_disponibilidad` y `turnos`.
- [ ] Definir reglas básicas en papel: cuánto dura una reserva sin confirmar antes de liberarse (ej. 10 minutos), hasta cuándo se puede cancelar y qué estados tiene un turno (`DISPONIBLE`, `RESERVADO`, `CONFIRMADO`, `COMPLETADO`, `AUSENTE`, `CANCELADO`).

**Responsabilidad en esta etapa:**
- **Vos / Equipo:** tomar las decisiones del negocio y dejar claro cómo se conectan las tablas.
- **Docker:** encargarse de que PostgreSQL funcione igual en tu PC y el día que lo subas a internet.
- **IntelliJ IDEA / Git:** tener un solo lugar para controlar versiones de todo el proyecto.

**Qué tener en cuenta:**
- **Separar horarios fijos de excepciones:** los horarios que se repiten todas las semanas (los carga el Administrador) van en una tabla aparte de los turnos únicos o bloqueos puntuales (los carga el Empleado). Esto te ahorra un lío enorme con feriados y reemplazos.
- **Multi-empresa desde el inicio:** si pensás vender el sistema a más de un comercio, agregar `empresa_id` ahora es fácil; agregarlo cuando el sistema ya está hecho obliga a reescribir casi todo.
- **No guardar bases de datos binarias en Git:** con PostgreSQL en Docker y Flyway evitás los clásicos conflictos de merge con archivos `.db`.

---

## Etapa 2 — Esqueleto del Backend y conexión a la Base de Datos

**Objetivo:** tener el servidor Spring Boot funcionando, conectado a PostgreSQL y creando las tablas de forma automática y ordenada.

**Qué hay que hacer:**
- [ ] Crear el proyecto en `backend/` con **Java 25 (LTS)**, **Spring Boot 4.2** y **Maven** (usando `spring-boot-starter-webmvc`, JPA, validación, driver de PostgreSQL y Flyway).
- [ ] Configurar los datos de conexión usando **variables de entorno** (no escribir contraseñas fijas en el código).
- [ ] Poner `ddl-auto: validate` para que Hibernate solo *revise* que las tablas coincidan con el código, sin modificarlas por su cuenta.
- [ ] Escribir la primera migración de **Flyway** (`V1__init.sql`) con todas las tablas, claves foráneas y reglas para impedir turnos duplicados.
- [ ] Sumar **springdoc-openapi 3.2 (Swagger UI)** para poder probar las rutas del backend desde el navegador sin tener listo el frontend.
- [ ] Armar un manejador general de errores (`@RestControllerAdvice`) para que cuando algo falle el servidor responda siempre con mensajes claros y ordenados.

**Responsabilidad en esta etapa:**
- **Backend (Spring Boot):** atender peticiones HTTP, validar los datos que llegan y responder con errores prolijos si algo está mal.
- **Flyway:** ser el único dueño de crear y cambiar las tablas de la base de datos.
- **Swagger UI:** servir de panel de prueba y documentación viva de la API.

**Qué tener en cuenta:**
- **Particularidad de Spring Boot 4:** la dependencia web se llama `spring-boot-starter-webmvc` (no `spring-boot-starter-web`), y para que Flyway se ejecute al arrancar hace falta incluir `spring-boot-starter-flyway` junto con `flyway-database-postgresql`.
- **No editar migraciones viejas:** una vez que `V1__init.sql` ya se corrió, si necesitás agregar una columna creás `V2__agregar_columna.sql`. Si editás un archivo viejo, Flyway frena el arranque por seguridad.
- **Fechas con zona horaria:** guardar fechas y horas en formato `TIMESTAMPTZ` (UTC en la base) y fijar la zona horaria del comercio (ej. `America/Argentina/Buenos_Aires`) para evitar turnos corridos de hora al desplegar.

---

## Etapa 3 — Usuarios, Login y Permisos por Rol

**Objetivo:** que cada persona pueda entrar con su cuenta y solo pueda ver o hacer lo que su rol le permite.

**Qué hay que hacer:**
- [ ] Configurar **Spring Security** con contraseñas encriptadas (**BCrypt**) y tokens **JWT** (el "pase" que identifica al usuario en cada consulta).
- [ ] Armar el registro y login público solo para el rol **Usuario**.
- [ ] Crear el primer **Administrador** de forma segura (por carga inicial o variables de entorno).
- [ ] Crear el endpoint para que el **Administrador** dé de alta y habilite cuentas de **Empleado**.
- [ ] Configurar **CORS** para que más adelante el frontend (en otro puerto) pueda hablar con el backend sin que el navegador lo bloquee.

**Responsabilidad por rol:**
- **Usuario (`ROLE_USUARIO`):** puede crear su propia cuenta y acceder únicamente a *sus* turnos.
- **Empleado (`ROLE_EMPLEADO`):** entra con una cuenta habilitada por el Admin y solo gestiona *su* propia agenda.
- **Administrador (`ROLE_ADMIN`):** controla quién trabaja en el sistema y puede ver y administrar todo.

**Qué tener en cuenta:**
- **Nunca abrir un registro público de Admin:** nadie debería poder registrarse como administrador mandando `"rol": "ADMIN"` desde la web.
- **Rol no es lo mismo que dueño del dato:** no alcanza con revisar que alguien sea `ROLE_USUARIO`; también hay que comprobar que no esté intentando confirmar o cancelar el turno de *otra* persona. Lo mismo entre empleados.
- **Secretos afuera de Git:** la clave que firma los JWT y las claves de PostgreSQL van solo en variables locales (`.env`), nunca en el repositorio.

---

## Etapa 4 — Servicios, Horarios y Reserva sin Turnos Duplicados (El corazón del proyecto)

**Objetivo:** que todo el ciclo de armar horarios y reservar turnos funcione perfecto, incluso si dos personas tocan "Reservar" al mismo milisegundo.

**Qué hay que hacer:**
- [ ] **Servicios y horarios base (Admin):** crear, editar o pausar los servicios (nombre, duración, precio) y definir la agenda semanal de cada empleado.
- [ ] **Turnos únicos y bloqueos (Empleado):** permitir que el empleado agregue un turno disponible por única vez o bloquee un día/hora puntual.
- [ ] **Cálculo de disponibilidad:** hacer la consulta que cruza los horarios base + los turnos únicos − los turnos ya ocupados para devolverle al Usuario la lista real de huecos libres.
- [ ] **Reserva y confirmación (Usuario):** programar las operaciones dentro de una transacción (`@Transactional`) usando bloqueo de fila en la base de datos y devolviendo error `409 Conflict` si alguien ganó ese turno un instante antes.
- [ ] **Liberación automática:** crear una tarea programada (`@Scheduled`) que pase a disponibles los turnos que quedaron en `RESERVADO` sin confirmarse después del tiempo límite.
- [ ] **Prueba real de competencia:** escribir un test automático que simule 10 o 20 usuarios intentando reservar el mismo turno exacto a la vez (usando PostgreSQL real en contenedor con Testcontainers) y comprobar que **solo 1 gana** y el resto recibe `409`.

**Responsabilidad en esta etapa:**
- **Administrador:** define qué servicios se ofrecen y cuándo trabaja cada empleado normalmente.
- **Empleado:** ajusta su agenda con disponibilidades puntuales.
- **Usuario:** consulta horarios libres, reserva y confirma.
- **PostgreSQL + Spring Boot:** garantizan juntos que dos personas jamás se lleven el mismo turno ni se pisen horarios.

**Qué tener en cuenta:**
- **Por qué no alcanza con `synchronized` en Java:** sirve para entender el problema, pero en una web real la traba tiene que vivir en **PostgreSQL** (bloqueos de fila e índice único parcial sobre turnos activos, o restricción `EXCLUDE USING gist` si los servicios tienen duraciones distintas). Así funciona aunque reinicies el servidor o algún día tengas dos copias del backend andando.
- **Qué hacer ante el error `409`:** no es un bug, es el sistema funcionando bien. El backend tiene que responder con un mensaje claro ("Ese turno acaba de ser reservado").
- **Probar con PostgreSQL real:** no uses bases en memoria simples (como H2) para probar concurrencia, porque no se comportan igual que Postgres con los bloqueos e índices parciales.

---

## Etapa 5 — Cierre del turno, Métricas y Recaudación

**Objetivo:** completar todo el funcionamiento del negocio desde el backend y probarlo de punta a punta antes de empezar con el diseño visual.

**Qué hay que hacer:**
- [ ] Permitir que el **Empleado** revise su cronograma del día y marque cada turno confirmado como `COMPLETADO` o `AUSENTE`.
- [ ] Al reservar o completar el servicio, guardar el **precio cobrado** y la **duración** fijos dentro de la fila del turno.
- [ ] Crear los endpoints de **métricas y recaudación** para el Administrador: total de turnos por estado, ocupación y plata recaudada por empleado filtrada por fechas.
- [ ] Probar el recorrido completo desde **Swagger UI**: Admin crea servicio y habilita Empleado → Empleado agrega turno único → Usuario reserva y confirma → Empleado marca completado → Admin consulta recaudación.

**Responsabilidad en esta etapa:**
- **Empleado:** confirma si el cliente fue o faltó (de él depende que los datos de recaudación sean reales).
- **Administrador:** consulta estadísticas ya resumidas por período.
- **PostgreSQL:** hace las sumas y conteos (`SUM`, `COUNT`, `GROUP BY`) para que sea rápido y no cargue toda la tabla en memoria de Java.

**Qué tener en cuenta:**
- **No cambiar el pasado:** si un servicio hoy sale $10.000 y el mes que viene sube a $15.000, el resumen del mes pasado tiene que seguir mostrando $10.000. Por eso se guarda una copia del precio en cada turno.
- **No borrar datos definitivamente:** en vez de eliminar turnos, empleados o servicios con `DELETE`, cambiarles el estado (`CANCELADO`, `INACTIVO`) para no perder el historial.

---

## Etapa 6 — Pantallas Web (Frontend en React)

**Objetivo:** crear una interfaz simple, clara y usable tanto desde la computadora como desde el celular, consumiendo la API ya probada.

**Qué hay que hacer:**
- [ ] Inicializar `frontend/` con **React 19.3**, **TypeScript**, **Vite 8**, **Tailwind CSS v4.3** y **TanStack Query**.
- [ ] Armar la capa de conexión al backend (envía el token JWT automáticamente, manda al login si vence la sesión `401` y avisa claro si recibe un `409`).
- [ ] **Pantallas de acceso:** Login, registro de Usuario y protección de rutas (que un Usuario no pueda entrar a las pantallas del Admin aunque escriba la URL a mano).
- [ ] **Vista Usuario (priorizar diseño para celular):** elegir servicio, empleado y día → ver horarios libres → reservar → confirmar → sección "Mis turnos" para ver o cancelar.
- [ ] **Vista Empleado:** calendario/lista del día, botón para cargar un turno por única vez y botones rápidos para marcar `Completado` o `Ausente`.
- [ ] **Vista Administrador:** gestión de servicios y horarios base, panel para habilitar empleados y tablero con métricas y recaudación por empleado.

**Responsabilidad en esta etapa:**
- **Frontend (React + TypeScript):** mostrar los datos de forma clara, validar formularios rápido para buena experiencia y asegurar que los tipos coincidan con los DTOs de Java.
- **TanStack Query:** guardar temporalmente los datos, mostrar indicadores de carga y **refrescar la lista de horarios** automáticamente cuando cambia algo.
- **Backend:** sigue siendo la verdadera autoridad (aunque el frontend oculte un botón, el backend siempre vuelve a verificar el permiso).

**Qué tener en cuenta:**
- **Cuando salta un `409 Conflict`:** mostrar un aviso amable y volver a pedir la lista de horarios disponibles automáticamente para que el cliente elija otro sin recargar la página.
- **Construir de lo simple a lo complejo:** primero Login, después Vista Usuario, luego Empleado y al final el panel de gráficos del Administrador.
- **Pensar en el celular para el Usuario:** la mayoría de la gente que reemplaza WhatsApp va a sacar el turno desde el teléfono; el Empleado y el Admin suelen usar más la compu.

---

## Etapa 7 — Pruebas finales, orden y puesta en marcha (Deploy)

**Objetivo:** dejar la aplicación lista para usar por gente real y prolija para mostrar en GitHub.

**Qué hay que hacer:**
- [ ] Probar todo el flujo real con los tres roles usando la aplicación web completa (incluyendo casos raros: cancelar sobre la hora, sesión vencida, intentar reservar un turno ya tomado).
- [ ] Agregar **paginación** en los listados que puedan crecer mucho (historial de turnos) e **índices** en PostgreSQL para acelerar las consultas de fechas y métricas.
- [ ] Crear un archivo `.env.example` que muestre qué variables se necesitan (sin valores reales) para levantar el proyecto.
- [ ] Subir el sistema a la nube: PostgreSQL gestionado + Backend en contenedor + Frontend estático.
- [ ] Actualizar el `README.md` con capturas de pantalla reales y los pasos finales para correrlo.

**Responsabilidad en esta etapa:**
- **Vos / Equipo:** revisar que el proyecto se entienda desde afuera, no tenga errores visibles y no exponga claves.

**Qué tener en cuenta:**
- **Dejar un proyecto limpio:** sacar datos de prueba duros, contraseñas temporales y `console.log` olvidados antes de considerar cerrada la v1.

---

## Resumen rápido: qué se encarga de qué

| Parte | En palabras simples, su responsabilidad es... |
| --- | --- |
| **PostgreSQL** | Guardar los datos de forma segura, hacer las sumas de recaudación y poner el freno final para que no existan turnos duplicados. |
| **Flyway** | Llevar el historial de cambios en las tablas mediante archivos `.sql` versionados en Git. |
| **Docker Compose** | Encender la base de datos en tu PC sin tener que instalar y configurar PostgreSQL a mano en Windows. |
| **Backend (Spring Boot)** | Hacer cumplir las reglas del negocio, calcular horarios libres, manejar transacciones y responder a la web. |
| **Spring Security + JWT** | Verificar quién sos (login) y qué cosas tenés permiso de tocar según tu rol y si sos el dueño del turno. |
| **Swagger UI** | Permitirte probar todas las funciones del Backend mientras todavía no existe la pantalla web. |
| **Frontend (React + TS)** | Ser la cara visible para el Usuario, el Empleado y el Administrador. |
| **IntelliJ IDEA + Git** | Escribir todo el código en una sola ventana y guardar el avance en ramas ordenadas. |

---

## Reglas de oro para tener presentes todo el tiempo

1. **Ramas cortas en Git:** creá una rama por cada cosa chica (`feat/login-jwt`, `feat/reservas`, `feat/vista-empleado`) y pasala a `main` recién cuando ande y compile bien. Evitá hacer un solo commit gigante con todo mezclado.
2. **Probar el Backend antes de la web:** si una función no anda perfecta en Swagger, no la pases todavía a React (vas a perder el doble de tiempo buscando de qué lado está el error).
3. **No agrandar demasiado la versión 1 (MVP):** dejá para una **versión 2** las cosas más complejas y caras, como:
   - Cobros online (Mercado Pago).
   - Mensajes automáticos pagos por WhatsApp API (en la v1 alcanza con un botón simple que abra un link `wa.me/...` prearmado, gratis).
   - Múltiples sucursales y comisiones complejas.
4. **Cuidar siempre los 3 "nunca":** nunca subir contraseñas a Git, nunca editar un archivo viejo de Flyway ya corrido y nunca confiar únicamente en validaciones del frontend o en memoria de Java para evitar turnos duplicados.
