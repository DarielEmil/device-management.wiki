<!-- obsidian --><h1 data-heading="Diagrama ER — Base de datos">Diagrama ER — Base de datos</h1>
<blockquote>
<p><strong>Relacionado:</strong> <a class="internal-link" href="Arquitectura" data-href="Arquitectura">Arquitectura</a> (casos de uso, autenticación por sesión) · <a class="internal-link" href="UI-UX" data-href="UI-UX">UI-UX</a></p>
</blockquote>
<hr>
<h2 data-heading="1. Diagrama">1. Diagrama</h2>
<pre><code class="language-mermaid">erDiagram
    employees ||--o{ loans    : "recibe"
    devices   ||--o{ loans    : "se presta en"
    users     ||--o{ loans    : "registra"
    employees |o--o| users    : "tiene cuenta"
    users     ||--o{ sessions : "abre"

    employees {
        uuid id PK
        varchar first_name
        varchar last_name
        varchar national_id UK
        varchar department
        varchar phone
        boolean is_active
        timestamp created_at
    }
    devices {
        uuid id PK
        varchar code UK
        varchar name
        varchar type
        varchar brand
        varchar model
        varchar status "Disponible | Prestado"
        timestamp created_at
    }
    loans {
        uuid id PK
        uuid employee_id FK
        uuid device_id FK
        uuid registered_by_id FK "users"
        uuid returned_by_id FK "users, null"
        date loan_date
        date expected_return_date
        date actual_return_date "null hasta devolver"
        varchar status "Activo | Devuelto"
        varchar notes
    }
    users {
        uuid id PK
        uuid employee_id FK "null, UK"
        varchar email UK
        varchar password_hash
        varchar role "Encargado | Empleado"
        boolean is_active
        timestamp created_at
    }
    sessions {
        varchar id PK "hash del ID de la cookie"
        uuid user_id FK
        timestamp created_at
        timestamp last_activity_at
        timestamp expires_at
    }
</code></pre>
<hr>
<h2 data-heading="2. Entidades">2. Entidades</h2>
<blockquote>
<p>Todas las PK son <strong>UUID</strong> (regla 6), salvo <code>sessions.id</code>, que es el hash del token de sesión.</p>
</blockquote>
<h3 data-heading="employees">employees</h3>
<p>Persona que puede recibir equipos en préstamo (CU-02).</p>

Campo | Tipo | Restricción
-- | -- | --
id | UUID | PK
first_name | VARCHAR(80) | NOT NULL
last_name | VARCHAR(80) | NOT NULL
national_id | VARCHAR(20) | NOT NULL, UNIQUE
department | VARCHAR(80) |  
phone | VARCHAR(20) |  
is_active | BOOLEAN | NOT NULL, DEFAULT TRUE
created_at | TIMESTAMP | NOT NULL, DEFAULT now


<hr>
<h2 data-heading="Pendientes">Pendientes</h2>
<ul class="contains-task-list">
<li class="task-list-item" data-task=" "><input class="task-list-item-checkbox" type="checkbox">Elegir motor de DB</li>
<li class="task-list-item is-checked" data-task="x"><input class="task-list-item-checkbox" type="checkbox" checked><code>type</code> de equipo → <strong>texto libre</strong>, normalizado en la capa de lógica (regla 5)</li>
<li class="task-list-item" data-task=" "><input class="task-list-item-checkbox" type="checkbox">Confirmar la relación <code>employees</code> ↔ <code>users</code> 1 : 0..1</li>
<li class="task-list-item is-checked" data-task="x"><input class="task-list-item-checkbox" type="checkbox" checked>Un préstamo incluye <strong>un solo equipo</strong>, por ahora (ver <code>loans</code>)</li>
<li class="task-list-item is-checked" data-task="x"><input class="task-list-item-checkbox" type="checkbox" checked>PK → <strong>UUID v7</strong> (regla 6)</li>
</ul># Diagrama ER — Base de datos

> **Relacionado:** [[[Arquitectura](https://github.com/DarielEmil/device-management/wiki/Arquitectura)]] (casos de uso, autenticación por sesión) · [[[UI-UX](https://github.com/DarielEmil/device-management/wiki/UI-UX)]]

---

## 1. Diagrama

```mermaid
erDiagram
    employees ||--o{ loans    : "recibe"
    devices   ||--o{ loans    : "se presta en"
    users     ||--o{ loans    : "registra"
    employees |o--o| users    : "tiene cuenta"
    users     ||--o{ sessions : "abre"

    employees {
        uuid id PK
        varchar first_name
        varchar last_name
        varchar national_id UK
        varchar department
        varchar phone
        boolean is_active
        timestamp created_at
    }
    devices {
        uuid id PK
        varchar code UK
        varchar name
        varchar type
        varchar brand
        varchar model
        varchar status "Disponible | Prestado"
        timestamp created_at
    }
    loans {
        uuid id PK
        uuid employee_id FK
        uuid device_id FK
        uuid registered_by_id FK "users"
        uuid returned_by_id FK "users, null"
        date loan_date
        date expected_return_date
        date actual_return_date "null hasta devolver"
        varchar status "Activo | Devuelto"
        varchar notes
    }
    users {
        uuid id PK
        uuid employee_id FK "null, UK"
        varchar email UK
        varchar password_hash
        varchar role "Encargado | Empleado"
        boolean is_active
        timestamp created_at
    }
    sessions {
        varchar id PK "hash del ID de la cookie"
        uuid user_id FK
        timestamp created_at
        timestamp last_activity_at
        timestamp expires_at
    }
```

---

## 2. Entidades

> Todas las PK son **UUID** (regla 6), salvo `sessions.id`, que es el hash del token de sesión.

### employees
Persona que puede recibir equipos en préstamo (CU-02).

| Campo | Tipo | Restricción |
|---|---|---|
| id | UUID | PK |
| first_name | VARCHAR(80) | NOT NULL |
| last_name | VARCHAR(80) | NOT NULL |
| national_id | VARCHAR(20) | NOT NULL, **UNIQUE** |
| department | VARCHAR(80) | |
| phone | VARCHAR(20) | |
| is_active | BOOLEAN | NOT NULL, DEFAULT TRUE |
| created_at | TIMESTAMP | NOT NULL, DEFAULT now |

### devices
Equipo del inventario (CU-01, CU-05).

| Campo | Tipo | Restricción |
|---|---|---|
| id | UUID | PK |
| code | VARCHAR(30) | NOT NULL, **UNIQUE** |
| name | VARCHAR(100) | NOT NULL |
| type | VARCHAR(40) | NOT NULL. Texto libre, normalizado antes de guardar (regla 5) |
| brand | VARCHAR(60) | |
| model | VARCHAR(60) | |
| status | VARCHAR(20) | NOT NULL, DEFAULT `'Disponible'`, CHECK IN (`Disponible`, `Prestado`) |
| created_at | TIMESTAMP | NOT NULL, DEFAULT now |

### loans
Préstamo de **un** equipo a **un** empleado (CU-03, CU-04, CU-06). Si algún día un préstamo incluye varios equipos, hará falta una tabla `loan_items`.

| Campo | Tipo | Restricción |
|---|---|---|
| id | UUID | PK |
| employee_id | UUID | NOT NULL, FK → employees |
| device_id | UUID | NOT NULL, FK → devices |
| registered_by_id | UUID | NOT NULL, FK → users |
| returned_by_id | UUID | NULL, FK → users |
| loan_date | DATE | NOT NULL, DEFAULT hoy |
| expected_return_date | DATE | NOT NULL, CHECK ≥ loan_date |
| actual_return_date | DATE | NULL, CHECK ≥ loan_date |
| status | VARCHAR(20) | NOT NULL, DEFAULT `'Activo'`, CHECK IN (`Activo`, `Devuelto`) |
| notes | VARCHAR(500) | NULL |

### users
Cuenta para iniciar sesión, con su rol.

| Campo | Tipo | Restricción |
|---|---|---|
| id | UUID | PK |
| employee_id | UUID | NULL, **UNIQUE**, FK → employees |
| email | VARCHAR(255) | NOT NULL, **UNIQUE** |
| password_hash | VARCHAR(255) | NOT NULL (bcrypt/argon2) |
| role | VARCHAR(20) | NOT NULL, CHECK IN (`Encargado`, `Empleado`) |
| is_active | BOOLEAN | NOT NULL, DEFAULT TRUE |
| created_at | TIMESTAMP | NOT NULL, DEFAULT now |

### sessions
Sesión del servidor ([[Arquitectura#4. Autenticación — por sesión|[Arquitectura §4](https://github.com/DarielEmil/device-management/wiki/Arquitectura#4.%20Autenticaci%C3%B3n%20%E2%80%94%20por%20sesi%C3%B3n)]]).

| Campo | Tipo | Restricción |
|---|---|---|
| id | VARCHAR(64) | PK. Se guarda el **hash** del ID que va en la cookie, nunca el valor en claro. No es UUID: el token debe ser aleatorio criptográficamente (≥ 128 bits) |
| user_id | UUID | NOT NULL, FK → users, ON DELETE CASCADE |
| created_at | TIMESTAMP | NOT NULL |
| last_activity_at | TIMESTAMP | NOT NULL |
| expires_at | TIMESTAMP | NOT NULL, con índice para limpiar las vencidas |

---

## 3. Relaciones

| Relación | Cardinalidad | FK | Significado |
|---|---|---|---|
| employees → loans | 1 : N | `loans.employee_id` | Un empleado puede tener muchos préstamos en el tiempo |
| devices → loans | 1 : N | `loans.device_id` | Un equipo se presta muchas veces, pero solo tiene **un préstamo activo** a la vez |
| users → loans | 1 : N | `registered_by_id`, `returned_by_id` | Qué encargado registró el préstamo y la devolución (actividad reciente del Dashboard) |
| employees ↔ users | 1 : 0..1 | `users.employee_id` (UNIQUE, NULL) | Un empleado puede tener una cuenta. Un encargado puede no ser empleado |
| users → sessions | 1 : N | `sessions.user_id` | Un usuario puede tener varias sesiones abiertas (varios dispositivos) |

**Borrado:** `employees`, `devices` y `users` **no se borran**, se desactivan (`is_active = FALSE`), para no perder el historial de préstamos. Por eso las FK de `loans` no tienen CASCADE.

---

## 4. Reglas de integridad

1. **Un solo préstamo activo por equipo**, con un índice único parcial (filtrado):
   ```sql
   CREATE UNIQUE INDEX ux_loans_device_active
     ON loans (device_id) WHERE status = 'Activo';
   ```
   PostgreSQL y SQL Server soportan este tipo de índice, pero MySQL no. En un motor sin soporte, la regla se aplica en la capa de lógica de negocio, dentro de la misma transacción que crea el préstamo.
2. **Coherencia del estado del préstamo:** `status = 'Devuelto'` ⇔ `actual_return_date IS NOT NULL` (CHECK).
3. **`devices.status` va sincronizado con los préstamos:** se actualiza en la misma transacción que crea o cierra el préstamo (CU-03, CU-04).
4. **Índices de consulta:** `loans(status, expected_return_date)` para el Dashboard y la pestaña *Activos*, `loans(employee_id)` para "mis préstamos" y `devices(status)` para CU-05.
5. **`devices.type` es texto libre normalizado:** antes de guardar, la capa de lógica le quita los espacios sobrantes (trim) y aplica una capitalización consistente, para que el Dashboard agrupe "Laptop" y "laptop" juntos.
6. **PK con UUID v7:**
   - **Generación:** la capa de lógica genera el UUID antes de insertar, así no depende del motor.
   - **Por qué v7:** está ordenado por tiempo, y eso mantiene los índices compactos. Un UUID v4 es aleatorio y fragmenta el índice de la PK.
   - **Ventaja:** los IDs no son secuenciales, así que en las URLs (`/equipos/:id`) no revelan cuántos registros hay ni permiten adivinar otros.
   - **Tipo según el motor:** PostgreSQL usa `UUID`, SQL Server `UNIQUEIDENTIFIER` y MySQL `BINARY(16)`.
   - `devices.code` sigue siendo el identificador visible para las personas. El UUID es solo interno.

---

## 5. Revisión de la versión original

| # | Hallazgo | Cambio |
|---|---|---|
| 1 | 🔴 **PRÉSTAMO no tenía `EquipoId`**: no había forma de saber qué equipo se prestó | Se agregó `EquipoId FK → EQUIPO` |
| 2 | 🔴 Faltaban **USUARIO** y **SESION**, necesarias para el login por sesión y los roles | Se agregaron las dos tablas |
| 3 | 🟠 No había forma de garantizar que un equipo no se preste dos veces a la vez | Índice único filtrado (regla 1) |
| 4 | 🟠 Los `Estado` eran VARCHAR libres | CHECK con los valores de [[Arquitectura#5.3 Estados\|[§5.3](https://github.com/DarielEmil/device-management/wiki/Arquitectura#5.3%20Estados)]] |
| 5 | 🟠 `Codigo` y `Cedula` sin UNIQUE (CU-01 3b y CU-02 3b piden detectar duplicados) | UNIQUE en los dos |
| 6 | 🟡 No se sabía quién registró el préstamo ni la devolución | `RegistradoPorId` y `DevolucionRegistradaPorId` |
| 7 | 🟡 `Empleado.Estado BIT` era ambiguo | Renombrado a `Activo` |
| 8 | 🟡 Nombre `PRÉSTAMO` con tilde | `PRESTAMO` (sin tildes en identificadores) |
| 9 | ⚪ Tablas con "Campo / Tipo" como fila de datos y header vacío | Formato corregido y se agregó la columna de restricciones |
| 10 | ⚪ Identificadores en español y CamelCase, y `user` es palabra reservada en PostgreSQL y SQL Server | Columnas renombradas a snake_case en inglés y tablas a plural en inglés (`employees`, `devices`, `loans`, `users`, `sessions`). Los valores de estado siguen en español porque coinciden con la UI |
| 11 | ⚪ PK `INT` autoincremental | PK y FK a **UUID v7** generado en la capa de lógica (regla 6). `sessions.id` sigue siendo el hash del token |

---
