erDiagram
    empresas ||--o{ usuarios : tiene
    empresas ||--o{ empleados : agrupa
    empresas ||--o{ servicios : ofrece
    empresas ||--o{ turnos : registra

    usuarios ||--o| empleados : "perfil laboral (usuario_id)"
    usuarios ||--o{ empleados : "habilita (creado_por)"
    usuarios ||--o{ turnos : "reserva (cliente_id)"

    empleados ||--o{ disponibilidad_semanal : define
    empleados ||--o{ excepcion_disponibilidad : aplica
    empleados ||--o{ turnos : atiende

    servicios ||--o{ turnos : corresponde

    empresas {
        uuid id PK
        string nombre
        string zona_horaria
        boolean activo
    }

    usuarios {
        uuid id PK
        uuid empresa_id FK
        string nombre
        string email
        string password_hash
        enum rol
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
        enum tipo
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
