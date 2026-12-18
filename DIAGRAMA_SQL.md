## Modelo de Base de Datos

### Resumen de tablas

| Tabla | Descripción | Columnas clave |
| :--- | :--- | :--- |
| `empresas` *(opcional)* | Separa comercios si van con 1 sola BD multi-empresa. | `id`, `nombre`, `zona_horaria`, `activo` |
| `usuarios` | Datos de login y cuenta de cualquier persona. | `id`, `empresa_id`, `nombre`, `email`, `password_hash`, `rol` (`USUARIO`, `EMPLEADO`, `ADMIN`), `activo` |
| `empleados` | Perfil laboral del usuario habilitado por el Admin. | `id`, `usuario_id`, `empresa_id`, `especialidad`, `habilitado`, `creado_por` |
| `servicios` | Prestaciones que ofrece el comercio. | `id`, `empresa_id`, `nombre`, `duracion_minutos`, `precio_actual`, `activo` |
| `disponibilidad_semanal` | Horarios base recurrentes (los carga el Admin). | `id`, `empleado_id`, `dia_semana` (1–7), `hora_inicio`, `hora_fin`, `activo` |
| `excepcion_disponibilidad` | Turnos por única vez o bloqueos (los carga el Empleado). | `id`, `empleado_id`, `fecha`, `hora_inicio`, `hora_fin`, `tipo` (`EXTRA` / `BLOQUEO`), `motivo` |
| `turnos` | El núcleo del sistema (reservas, estados y precios congelados). | `id`, `empresa_id`, `cliente_id`, `empleado_id`, `servicio_id`, `inicio` (`TIMESTAMPTZ`), `fin` (`TIMESTAMPTZ`), `estado`, `precio_cobrado`, `duracion_minutos`, `expira_en` |

### Diagrama Entidad-Relación

```mermaid
erDiagram
    empresas ||--o{ usuarios : tiene
    empresas ||--o{ empleados : agrupa
    empresas ||--o{ servicios : ofrece
    empresas ||--o{ turnos : registra
    empresas ||--o{ pagos : registra

    usuarios ||--o| empleados : perfil_laboral
    usuarios ||--o{ empleados : habilita_creado_por
    usuarios ||--o{ turnos : reserva_cliente

    empleados ||--o{ disponibilidad_semanal : define
    empleados ||--o{ excepcion_disponibilidad : aplica
    empleados ||--o{ turnos : atiende

    servicios ||--o{ turnos : corresponde
    turnos ||--o{ pagos : tiene

    empresas {
        uuid id PK
        string nombre
        boolean activo
    }

    usuarios {
        uuid id PK
        uuid empresa_id FK
        string nombre
        string telefono
        string email
        string password_hash
        string rol
        boolean activo
    }

    empleados {
        uuid id PK
        uuid usuario_id FK
        uuid empresa_id FK
        string especialidad
        boolean habilitado
        uuid creado_por FK
    }

    servicios {
        uuid id PK
        uuid empresa_id FK
        string nombre
        int duracion_minutos
        decimal precio_actual
        boolean activo
    }

    disponibilidad_semanal {
        uuid id PK
        uuid empleado_id FK
        int dia_semana
        time hora_inicio
        time hora_fin
        boolean activo
    }

    excepcion_disponibilidad {
        uuid id PK
        uuid empleado_id FK
        date fecha
        time hora_inicio
        time hora_fin
        string tipo
        string motivo
    }

    turnos {
        uuid id PK
        uuid empresa_id FK
        uuid cliente_id FK
        uuid empleado_id FK
        uuid servicio_id FK
        timestamptz inicio
        timestamptz fin
        string estado
        decimal precio_cobrado
        int duracion_minutos
        timestamptz expira_en
    }

    pagos {
        uuid id PK
        uuid empresa_id FK
        uuid turno_id FK
        string concepto
        string tipo
        decimal monto
        string metodo
        timestamptz fecha_pago
    }
```
