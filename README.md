# Gestor de Turnos

![Java](https://img.shields.io/badge/Java-25_LTS-orange)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-4.2-6DB33F)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-18%20%7C%2019-4169E1)
![React](https://img.shields.io/badge/React-19.3-61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-Ready-3178C6)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED)

Aplicación web comercial para **empresas y comercios que ofrecen servicios o prestaciones por turnos**. Busca reemplazar y automatizar la gestión manual por WhatsApp, ofreciendo persistencia en base de datos relacional, control de acceso por roles y manejo seguro de la **competencia por el recurso compartido** para evitar turnos duplicados o solapados.

---

## Roles y Permisos

El sistema define tres perfiles con responsabilidades diferenciadas:

| Rol | Responsabilidades principales |
| --- | --- |
| **Usuario** (`ROLE_USUARIO`) | Consultar turnos disponibles, reservarlos y confirmarlos desde la aplicación web (y gestionar sus propias reservas). |
| **Empleado** (`ROLE_EMPLEADO`) | Cargar disponibilidades o turnos por única vez, revisar su cronograma y verificar la asistencia/finalización de cada turno. |
| **Administrador** (`ROLE_ADMIN`) | Gestionar la configuración global del sistema, crear horarios base de turnos, habilitar cuentas de empleados y consultar métricas de turnos y recaudación por empleado. |

---

## Stack Tecnológico

| Capa | Tecnología | Rol dentro del proyecto |
| --- | --- | --- |
| **Backend (API REST)** | **Java 25 (LTS)** + **Spring Boot 4.2** + **Maven** | Expone la API REST consumida por la web. Gestiona reglas de negocio, persistencia, roles, asignaciones y transacciones concurrentes sobre el recurso compartido (turnos). |
| **Base de datos** | **PostgreSQL** (`18.x` o `19.x`) | Motor relacional con soporte real de concurrencia, transacciones ACID, bloqueos a nivel de fila e índices únicos parciales / restricciones de rango. |
| **Migraciones de BD** | **Flyway** | Versiona la evolución del esquema en archivos SQL dentro del repositorio (`V1__...sql`, `V2__...sql`), evitando cambios manuales o conflictos de archivos binarios `.db` en Git. |
| **Seguridad y roles** | **Spring Security** + **JWT** + **BCrypt** | Autenticación *stateless* mediante tokens JWT y autorización basada en roles (`ROLE_USUARIO`, `ROLE_EMPLEADO`, `ROLE_ADMIN`) y propiedad del recurso. |
| **Documentación API** | **springdoc-openapi 3.2** (Swagger UI) | Genera documentación interactiva para explorar y probar los endpoints del backend de forma independiente al frontend. |
| **Frontend** | **React 19.3** + **TypeScript** + **Vite 8** + **Tailwind CSS v4.3** + **TanStack Query** | SPA desacoplada que consume la API REST. TypeScript alinea los tipos con los DTOs de Java, Tailwind agiliza los calendarios y paneles, y TanStack Query gestiona caché y estados de carga. |
| **Entorno local** | **Docker** + **Docker Compose** | Levanta PostgreSQL en un contenedor reproducible con un único comando, asegurando paridad entre desarrollo y despliegue. |
| **IDE y control de versiones** | **IntelliJ IDEA** + **Git / GitHub** | Entorno unificado para backend, frontend, integración con Docker y flujo de ramas/commits. |

---

## Competencia por el Recurso Compartido y Ciclo del Turno

Para garantizar que **dos usuarios no reserven el mismo turno al mismo tiempo**, la exclusión mutua no depende únicamente de validaciones en memoria, sino de una estrategia en tres capas:

1. **Restricción en PostgreSQL:** índice único parcial sobre turnos activos (o restricción `EXCLUDE USING gist` con rangos de tiempo si hay duraciones variables).
2. **Transacción y bloqueo en Spring:** operación `@Transactional` con bloqueo de fila (`@Lock(PESSIMISTIC_WRITE)` / optimista con `@Version`) que responde `409 Conflict` ante colisiones.
3. **Liberación automática:** tarea programada (`@Scheduled`) que libera reservas que exceden el tiempo límite sin confirmar.

```mermaid
stateDiagram-v2
    [*] --> Disponible
    Disponible --> Reservado: Usuario reserva
    Reservado --> Confirmado: Usuario confirma
    Reservado --> Disponible: Expiración sin confirmar
    Reservado --> Cancelado: Cancelación
    Confirmado --> Completado: Empleado verifica asistencia
    Confirmado --> Ausente: No asistió
    Confirmado --> Cancelado: Cancelación
    Completado --> [*]
    Ausente --> [*]
    Cancelado --> [*]
```

---

## Estructura Planificada del Repositorio

```text
Gestor_turnos/
├── .gitignore
├── README.md
├── docker-compose.yml   # Servicio local de PostgreSQL
├── backend/             # API REST (Spring Boot 4.2 + Maven + Flyway)
└── frontend/            # SPA (React 19.3 + TypeScript + Vite + Tailwind)
```

---

## Roadmap

- [ ] Diseño del modelo de datos (DER), reglas de negocio y `docker-compose.yml`
- [ ] Inicialización del backend Spring Boot, migración `V1__init.sql` en Flyway y Swagger UI
- [ ] Autenticación y autorización (`Spring Security` + `JWT` + `BCrypt` + habilitación de empleados)
- [ ] Módulo core: servicios, agenda base, excepciones únicas, reservas y test de concurrencia
- [ ] Verificación de turnos completados y endpoints de métricas y recaudación
- [ ] Frontend en React + TypeScript con vistas para Usuario, Empleado y Administrador
- [ ] Configuración de producción, variables de entorno y despliegue

---

## Puesta en Marcha Local *(prevista)*

> Esta sección se completará a medida que se inicialicen los módulos `/backend` y `/frontend`.

```bash
# 1. Clonar el repositorio
git clone [https://github.com/](https://github.com/)<tu-usuario>/Gestor_turnos.git
cd Gestor_turnos

# 2. Levantar PostgreSQL en Docker
docker compose up -d

# 3. Ejecutar el backend (cuando esté creado)
cd backend
./mvnw spring-boot:run

# 4. Ejecutar el frontend (cuando esté creado)
cd ../frontend
npm install
npm run dev
```

- **Swagger UI:** `http://localhost:8080/swagger-ui.html`
- **Aplicación web:** `http://localhost:5173`
