<!-- obsidian --><h1 data-heading="Arquitectura — Device Management">Arquitectura — Device Management</h1>
<blockquote>
<p><strong>Relacionado:</strong> <a class="internal-link" href="UI-UX" data-href="UI-UX">UI-UX</a></p>
</blockquote>
<p>Arquitectura <strong>por capas</strong>, tanto en el backend como en el frontend. Cada capa solo conoce a la que tiene debajo, y las dependencias van siempre hacia abajo.</p>
<hr>
<h2 data-heading="1. Vista general">1. Vista general</h2>
<pre><code>┌──────────────── FRONTEND ────────────────┐
│  UI                (pantallas, componentes) │
│        ↓                                   │
│  Lógica de negocio (estado, reglas, roles)  │
│        ↓                                   │
│  APIs              (cliente HTTP, DTOs)     │
└──────────────────────┬─────────────────────┘
                       │ HTTP / JSON + cookie de sesión
┌──────────────────────▼───── BACKEND ───────┐
│  Presentación      (rutas, controladores)   │
│        ↓                                   │
│  Lógica de negocio (servicios, casos de uso)│
│        ↓                                   │
│  DB                (repositorios, modelos)  │
└────────────────────────────────────────────┘
</code></pre>
<hr>
<h2 data-heading="2. Backend">2. Backend</h2>

Capa | Responsabilidad | No hace
-- | -- | --
Presentación | Expone los endpoints REST, valida la entrada (DTOs), carga la sesión desde la cookie y revisa el rol, y da formato a la respuesta y a los errores | Reglas de negocio ni queries
Lógica de negocio | Login, registro y logout, más los casos de uso CU-01 a CU-06. Aplica las reglas del dominio (p. ej. solo un equipo Disponible puede prestarse) | Saber de HTTP o SQL
DB | Repositorios, modelos y migraciones. Persiste usuarios, sesiones, empleados, equipos y préstamos (ver Diagrama ER Base de datos) | Decidir reglas


<hr>
<h3 data-heading="CU-01 — Registrar equipo">CU-01 — Registrar equipo</h3>
<p><strong>Actor:</strong> Encargado<br>
<strong>Descripción:</strong> introduce un nuevo equipo en el inventario.<br>
<strong>Precondición:</strong> sesión iniciada con rol Encargado.</p>
<p><strong>Flujo principal</strong></p>
<ol>
<li>El encargado entra en <em>Equipos</em> y selecciona <strong>Registrar equipo</strong>.</li>
<li>Introduce los datos: código, nombre, tipo, marca y modelo.</li>
<li>El sistema valida la información.</li>
<li>El sistema registra el equipo con estado <em>Disponible</em>.</li>
<li>Muestra un mensaje de confirmación.</li>
</ol>
<p><strong>Flujos alternativos</strong></p>
<ul>
<li><strong>3a. Datos inválidos o incompletos:</strong> se marcan los campos con error y el equipo no se guarda.</li>
<li><strong>3b. Código duplicado:</strong> "Ya existe un equipo con ese código."</li>
</ul>
<p><strong>Postcondición:</strong> el equipo aparece en el inventario como <em>Disponible</em>.</p>
<hr>
<h3 data-heading="CU-02 — Registrar empleado">CU-02 — Registrar empleado</h3>
<p><strong>Actor:</strong> Encargado<br>
<strong>Descripción:</strong> da de alta a un empleado que podrá recibir equipos en préstamo.<br>
<strong>Precondición:</strong> sesión iniciada con rol Encargado.</p>
<p><strong>Flujo principal</strong></p>
<ol>
<li>El encargado entra en <em>Empleados</em> y selecciona <strong>Registrar empleado</strong>.</li>
<li>Introduce los datos del empleado.</li>
<li>El sistema valida la información.</li>
<li>El sistema guarda el empleado.</li>
<li>Muestra un mensaje de confirmación.</li>
</ol>
<p><strong>Flujos alternativos</strong></p>
<ul>
<li><strong>3a. Datos inválidos o incompletos:</strong> se marcan los campos con error.</li>
<li><strong>3b. Empleado ya registrado</strong> (misma cédula): se muestra un aviso y no se duplica.</li>
</ul>
<p><strong>Postcondición:</strong> el empleado puede seleccionarse en CU-03.</p>
<hr>
<h3 data-heading="CU-03 — Realizar préstamo">CU-03 — Realizar préstamo</h3>
<p><strong>Actor:</strong> Encargado<br>
<strong>Descripción:</strong> presta un equipo disponible a un empleado.<br>
<strong>Precondición:</strong> el empleado y el equipo existen.</p>
<p><strong>Flujo principal</strong></p>
<ol>
<li>El encargado selecciona <strong>Nuevo préstamo</strong>.</li>
<li>Selecciona un empleado.</li>
<li>Selecciona un equipo.</li>
<li>El sistema verifica que el equipo esté <em>Disponible</em>.</li>
<li>El encargado introduce la fecha prevista de devolución.</li>
<li>El encargado confirma el préstamo.</li>
<li>El sistema registra el préstamo como <em>Activo</em>, con la fecha de préstamo de hoy.</li>
<li>El equipo pasa a <em>Prestado</em>.</li>
</ol>
<p><strong>Flujos alternativos</strong></p>
<ul>
<li><strong>4a. Equipo no disponible:</strong> "El equipo seleccionado no está disponible." y se vuelve al paso 3.</li>
<li><strong>5a. Fecha de devolución anterior a hoy:</strong> error inline y no se puede confirmar.</li>
</ul>
<p><strong>Postcondición:</strong> el préstamo queda <em>Activo</em>, el equipo <em>Prestado</em> y queda registrado quién hizo el préstamo (<code>registered_by_id</code>).<br>
<strong>Regla:</strong> los pasos 7 y 8 se ejecutan en una sola transacción.</p>
<hr>
<h3 data-heading="CU-04 — Registrar devolución">CU-04 — Registrar devolución</h3>
<p><strong>Actor:</strong> Encargado<br>
<strong>Descripción:</strong> cierra un préstamo cuando el equipo vuelve.<br>
<strong>Precondición:</strong> existe un préstamo <em>Activo</em>.</p>
<p><strong>Flujo principal</strong></p>
<ol>
<li>El encargado consulta los préstamos activos.</li>
<li>Selecciona el préstamo.</li>
<li>Selecciona <strong>Registrar devolución</strong>.</li>
<li>El sistema registra la fecha real de devolución, que es la de hoy.</li>
<li>El préstamo pasa a <em>Devuelto</em>.</li>
<li>El equipo pasa a <em>Disponible</em>.</li>
</ol>
<p><strong>Flujos alternativos</strong></p>
<ul>
<li><strong>2a. El préstamo ya fue devuelto:</strong> la acción no está disponible.</li>
</ul>
<p><strong>Postcondición:</strong> el equipo vuelve a poder prestarse.<br>
<strong>Regla:</strong> los pasos 4 a 6 se ejecutan en una sola transacción.</p>
<hr>
<h3 data-heading="CU-05 — Consultar equipos disponibles">CU-05 — Consultar equipos disponibles</h3>
<p><strong>Actor:</strong> Encargado, Empleado<br>
<strong>Descripción:</strong> lista los equipos que pueden prestarse.</p>
<p><strong>Flujo principal</strong></p>
<ol>
<li>El usuario selecciona <strong>Equipos disponibles</strong>.</li>
<li>El sistema muestra los equipos en estado <em>Disponible</em> con: código, nombre, tipo, marca, modelo y estado.</li>
</ol>
<p><strong>Flujos alternativos</strong></p>
<ul>
<li><strong>2a. No hay equipos disponibles:</strong> se muestra un estado vacío con un mensaje.</li>
</ul>
<hr>
<h3 data-heading="CU-06 — Consultar préstamos">CU-06 — Consultar préstamos</h3>
<p><strong>Actor:</strong> Encargado, Empleado<br>
<strong>Descripción:</strong> lista los préstamos y su situación.</p>
<p><strong>Flujo principal</strong></p>
<ol>
<li>El usuario selecciona <strong>Préstamos</strong>.</li>
<li>El sistema muestra: empleado, equipo, fecha del préstamo, fecha prevista de devolución, fecha real de devolución y estado.</li>
<li>El usuario puede filtrar por estado (<em>Activo</em> / <em>Devuelto</em>).</li>
</ol>
<p><strong>Reglas</strong></p>
<ul>
<li>El <strong>Encargado</strong> ve todos los préstamos.</li>
<li>El <strong>Empleado</strong> solo ve los suyos <em>(propuesto)</em>.</li>
</ul>
<hr>
<h2 data-heading="6. Ejemplo de flujo por capas — CU-03 Realizar préstamo">6. Ejemplo de flujo por capas — CU-03 Realizar préstamo</h2>
<ol>
<li><strong>UI</strong>: el encargado confirma el modal <em>Nuevo préstamo</em>.</li>
<li><strong>FE lógica</strong>: valida el formulario (la fecha debe ser ≥ hoy) y comprueba el rol → <code>crearPrestamo(empleadoId, equipoId, fechaPrevista)</code>.</li>
<li><strong>FE APIs</strong>: <code>POST /prestamos</code>, que viaja con la cookie de sesión y el token CSRF.</li>
<li><strong>BE presentación</strong>: valida la sesión, el rol <em>Encargado</em> y el DTO.</li>
<li><strong>BE lógica</strong>: comprueba que el equipo esté <em>Disponible</em>, crea el préstamo <em>Activo</em> y cambia el equipo a <em>Prestado</em>.</li>
<li><strong>BE DB</strong>: guarda el préstamo y el estado del equipo en una sola transacción. Un segundo préstamo activo del mismo equipo lo impide el índice único filtrado, o la capa de lógica si el motor no lo soporta (ver <a class="internal-link" href="Diagrama ER Base de datos#4. Reglas de integridad" data-href="Diagrama ER Base de datos#4. Reglas de integridad" aria-label="Diagrama ER Base de datos > 4. Reglas de integridad" data-tooltip-position="top">reglas de integridad</a>).</li>
<li>La respuesta sube capa por capa y la <strong>UI</strong> actualiza el badge del equipo.</li>
</ol>
<hr>
<h2 data-heading="7. Reglas">7. Reglas</h2>
<ul>
<li>Una capa nunca se salta a la de abajo (la UI no llama a la API; la presentación no hace queries).</li>
<li>Las reglas de negocio <strong>viven en el backend</strong>. El frontend las repite solo para dar feedback inmediato.</li>
<li>Los DTOs se usan solo en la frontera entre las capas APIs y Presentación. Cada lado mapea a sus propios modelos.</li>
</ul>
<hr>
<h2 data-heading="Pendientes">Pendientes</h2>
<ul class="contains-task-list">
<li class="task-list-item" data-task=" "><input class="task-list-item-checkbox" type="checkbox">Definir el stack (framework de backend y frontend, motor de DB)</li>
<li class="task-list-item is-checked" data-task="x"><input class="task-list-item-checkbox" type="checkbox" checked>Estrategia de autenticación → <strong>sesión</strong> (ver §4)</li>
<li class="task-list-item" data-task=" "><input class="task-list-item-checkbox" type="checkbox">Tiempo de expiración de la sesión</li>
<li class="task-list-item" data-task=" "><input class="task-list-item-checkbox" type="checkbox">Estructura de carpetas por capa</li>
<li class="task-list-item is-checked" data-task="x"><input class="task-list-item-checkbox" type="checkbox" checked>Campos del empleado (CU-02) → nombre, apellido, cédula, departamento y teléfono (ver <a class="internal-link" href="Diagrama ER Base de datos" data-href="Diagrama ER Base de datos">Diagrama ER Base de datos</a>)</li>
<li class="task-list-item" data-task=" "><input class="task-list-item-checkbox" type="checkbox">Relación <code>Empleado</code> ↔ <code>Usuario</code>: ¿todo empleado tiene cuenta para iniciar sesión?</li>
<li class="task-list-item" data-task=" "><input class="task-list-item-checkbox" type="checkbox">Confirmar que el Empleado solo ve sus propios préstamos (CU-06)</li>
<li class="task-list-item" data-task=" "><input class="task-list-item-checkbox" type="checkbox">¿Estado <em>Vencido</em> para préstamos que pasan la fecha prevista?</li>
<li class="task-list-item is-checked" data-task="x"><input class="task-list-item-checkbox" type="checkbox" checked>Agregar en <a class="internal-link" href="UI-UX" data-href="UI-UX">UI-UX</a> una pantalla de <strong>Préstamos</strong> y alinear los badges (<em>Asignado</em> → <em>Prestado</em>)</li>
</ul># Arquitectura — Device Management

> **Relacionado:** [[[UI-UX](https://github.com/DarielEmil/device-management/wiki/UI-UX)]]

Arquitectura **por capas**, tanto en el backend como en el frontend. Cada capa solo conoce a la que tiene debajo, y las dependencias van siempre hacia abajo.

---

## 1. Vista general

```
┌──────────────── FRONTEND ────────────────┐
│  UI                (pantallas, componentes) │
│        ↓                                   │
│  Lógica de negocio (estado, reglas, roles)  │
│        ↓                                   │
│  APIs              (cliente HTTP, DTOs)     │
└──────────────────────┬─────────────────────┘
                       │ HTTP / JSON + cookie de sesión
┌──────────────────────▼───── BACKEND ───────┐
│  Presentación      (rutas, controladores)   │
│        ↓                                   │
│  Lógica de negocio (servicios, casos de uso)│
│        ↓                                   │
│  DB                (repositorios, modelos)  │
└────────────────────────────────────────────┘
```

---

## 2. Backend

| Capa | Responsabilidad | No hace |
|---|---|---|
| **Presentación** | Expone los endpoints REST, valida la entrada (DTOs), carga la sesión desde la cookie y revisa el rol, y da formato a la respuesta y a los errores | Reglas de negocio ni queries |
| **Lógica de negocio** | Login, registro y logout, más los [[#5. Casos de uso\|[casos de uso](https://github.com/DarielEmil/device-management/wiki/_new#5.%20Casos%20de%20uso)]] CU-01 a CU-06. Aplica las reglas del dominio (p. ej. solo un equipo *Disponible* puede prestarse) | Saber de HTTP o SQL |
| **DB** | Repositorios, modelos y migraciones. Persiste usuarios, sesiones, empleados, equipos y préstamos (ver [[[Diagrama ER Base de datos](https://github.com/DarielEmil/device-management/wiki/Diagrama%20ER%20Base%20de%20datos)]]) | Decidir reglas |

**Entidades principales:** `Usuario` · `Sesion` · `Empleado` · `Equipo` · `Prestamo`. La tabla `Prestamo` ya funciona como historial de cada equipo

---

## 3. Frontend

| Capa | Responsabilidad | No hace |
|---|---|---|
| **UI** | Pantallas ([[UI-UX#5. Pantallas clave\|[Login/Registro, Dashboard, Inventario, Préstamos, Gestión de usuarios](https://github.com/DarielEmil/device-management/wiki/UI-UX#5.%20Pantallas%20clave)]]) y componentes del design system. Solo renderiza y emite eventos | Llamar a la API directamente |
| **Lógica de negocio** | Estado de la app, usuario actual (`GET /auth/me`), permisos por rol, validación de formularios, filtros y transformación de datos para la vista | Pintar UI ni armar requests HTTP |
| **APIs** | Cliente HTTP, un módulo por recurso (`auth`, `equipos`, `empleados`, `prestamos`). Envía la cookie (`credentials: 'include'`), mapea DTOs y normaliza errores. Un `401` redirige a Login | Reglas de negocio ni manejar tokens |

---

## 4. Autenticación — por sesión

El servidor guarda la sesión, y el navegador solo tiene una cookie con el ID de la sesión. El frontend nunca ve ni guarda credenciales.

| Aspecto | Decisión |
|---|---|
| **Almacenamiento** | Tabla `sessions` (`id`, `user_id`, `created_at`, `last_activity_at`, `expires_at`) en la DB |
| **Cookie** | `HttpOnly` · `Secure` · `SameSite=Lax` · solo contiene el ID de sesión |
| **Login** | Verifica la contraseña (hash bcrypt/argon2), crea una sesión nueva (regenera el ID) y envía la cookie |
| **Logout** | Elimina la sesión en el servidor y limpia la cookie |
| **Expiración** | Por inactividad, con renovación deslizante en cada request |
| **CSRF** | `SameSite=Lax`, y token CSRF en los requests que modifican datos (`POST/PUT/PATCH/DELETE`) |
| **Autorización** | El middleware de Presentación carga la sesión, adjunta el usuario y su rol al request y bloquea según el rol |

**Endpoints:** `POST /auth/register` · `POST /auth/login` · `POST /auth/logout` · `GET /auth/me`

---

## 5. Casos de uso

### 5.1 Actores

| Actor | Descripción |
|---|---|
| **Encargado** | Administra el inventario: registra equipos y empleados y gestiona préstamos y devoluciones |
| **Empleado** | Consulta los equipos disponibles y sus préstamos |

### 5.2 Resumen

| ID | Caso de uso | Actor | Endpoint |
|---|---|---|---|
| CU-01 | Registrar equipo | Encargado | `POST /equipos` |
| CU-02 | Registrar empleado | Encargado | `POST /empleados` |
| CU-03 | Realizar préstamo | Encargado | `POST /prestamos` |
| CU-04 | Registrar devolución | Encargado | `POST /prestamos/:id/devolucion` |
| CU-05 | Consultar equipos disponibles | Encargado, Empleado | `GET /equipos?estado=disponible` |
| CU-06 | Consultar préstamos | Encargado, Empleado | `GET /prestamos` |

### 5.3 Estados

| Entidad | Estados | Transiciones |
|---|---|---|
| **Equipo** | `Disponible` · `Prestado` | Disponible → Prestado (CU-03) · Prestado → Disponible (CU-04) |
| **Préstamo** | `Activo` · `Devuelto` | Activo → Devuelto (CU-04) |

---

### CU-01 — Registrar equipo

**Actor:** Encargado
**Descripción:** introduce un nuevo equipo en el inventario.
**Precondición:** sesión iniciada con rol Encargado.

**Flujo principal**
1. El encargado entra en *Equipos* y selecciona **Registrar equipo**.
2. Introduce los datos: código, nombre, tipo, marca y modelo.
3. El sistema valida la información.
4. El sistema registra el equipo con estado *Disponible*.
5. Muestra un mensaje de confirmación.

**Flujos alternativos**
- **3a. Datos inválidos o incompletos:** se marcan los campos con error y el equipo no se guarda.
- **3b. Código duplicado:** "Ya existe un equipo con ese código."

**Postcondición:** el equipo aparece en el inventario como *Disponible*.

---

### CU-02 — Registrar empleado

**Actor:** Encargado
**Descripción:** da de alta a un empleado que podrá recibir equipos en préstamo.
**Precondición:** sesión iniciada con rol Encargado.

**Flujo principal**
1. El encargado entra en *Empleados* y selecciona **Registrar empleado**.
2. Introduce los datos del empleado.
3. El sistema valida la información.
4. El sistema guarda el empleado.
5. Muestra un mensaje de confirmación.

**Flujos alternativos**
- **3a. Datos inválidos o incompletos:** se marcan los campos con error.
- **3b. Empleado ya registrado** (misma cédula): se muestra un aviso y no se duplica.

**Postcondición:** el empleado puede seleccionarse en CU-03.

---

### CU-03 — Realizar préstamo

**Actor:** Encargado
**Descripción:** presta un equipo disponible a un empleado.
**Precondición:** el empleado y el equipo existen.

**Flujo principal**
1. El encargado selecciona **Nuevo préstamo**.
2. Selecciona un empleado.
3. Selecciona un equipo.
4. El sistema verifica que el equipo esté *Disponible*.
5. El encargado introduce la fecha prevista de devolución.
6. El encargado confirma el préstamo.
7. El sistema registra el préstamo como *Activo*, con la fecha de préstamo de hoy.
8. El equipo pasa a *Prestado*.

**Flujos alternativos**
- **4a. Equipo no disponible:** "El equipo seleccionado no está disponible." y se vuelve al paso 3.
- **5a. Fecha de devolución anterior a hoy:** error inline y no se puede confirmar.

**Postcondición:** el préstamo queda *Activo*, el equipo *Prestado* y queda registrado quién hizo el préstamo (`registered_by_id`).
**Regla:** los pasos 7 y 8 se ejecutan en una sola transacción.

---

### CU-04 — Registrar devolución

**Actor:** Encargado
**Descripción:** cierra un préstamo cuando el equipo vuelve.
**Precondición:** existe un préstamo *Activo*.

**Flujo principal**
1. El encargado consulta los préstamos activos.
2. Selecciona el préstamo.
3. Selecciona **Registrar devolución**.
4. El sistema registra la fecha real de devolución, que es la de hoy.
5. El préstamo pasa a *Devuelto*.
6. El equipo pasa a *Disponible*.

**Flujos alternativos**
- **2a. El préstamo ya fue devuelto:** la acción no está disponible.

**Postcondición:** el equipo vuelve a poder prestarse.
**Regla:** los pasos 4 a 6 se ejecutan en una sola transacción.

---

### CU-05 — Consultar equipos disponibles

**Actor:** Encargado, Empleado
**Descripción:** lista los equipos que pueden prestarse.

**Flujo principal**
1. El usuario selecciona **Equipos disponibles**.
2. El sistema muestra los equipos en estado *Disponible* con: código, nombre, tipo, marca, modelo y estado.

**Flujos alternativos**
- **2a. No hay equipos disponibles:** se muestra un estado vacío con un mensaje.

---

### CU-06 — Consultar préstamos

**Actor:** Encargado, Empleado
**Descripción:** lista los préstamos y su situación.

**Flujo principal**
1. El usuario selecciona **Préstamos**.
2. El sistema muestra: empleado, equipo, fecha del préstamo, fecha prevista de devolución, fecha real de devolución y estado.
3. El usuario puede filtrar por estado (*Activo* / *Devuelto*).

**Reglas**
- El **Encargado** ve todos los préstamos.
- El **Empleado** solo ve los suyos *(propuesto)*.

---

## 6. Ejemplo de flujo por capas — CU-03 Realizar préstamo

1. **UI**: el encargado confirma el modal *Nuevo préstamo*.
2. **FE lógica**: valida el formulario (la fecha debe ser ≥ hoy) y comprueba el rol → `crearPrestamo(empleadoId, equipoId, fechaPrevista)`.
3. **FE APIs**: `POST /prestamos`, que viaja con la cookie de sesión y el token CSRF.
4. **BE presentación**: valida la sesión, el rol *Encargado* y el DTO.
5. **BE lógica**: comprueba que el equipo esté *Disponible*, crea el préstamo *Activo* y cambia el equipo a *Prestado*.
6. **BE DB**: guarda el préstamo y el estado del equipo en una sola transacción. Un segundo préstamo activo del mismo equipo lo impide el índice único filtrado, o la capa de lógica si el motor no lo soporta (ver [[Diagrama ER Base de datos#4. Reglas de integridad|[reglas de integridad](https://github.com/DarielEmil/device-management/wiki/Diagrama%20ER%20Base%20de%20datos#4.%20Reglas%20de%20integridad)]]).
7. La respuesta sube capa por capa y la **UI** actualiza el badge del equipo.

---

## 7. Reglas

- Una capa nunca se salta a la de abajo (la UI no llama a la API; la presentación no hace queries).
- Las reglas de negocio **viven en el backend**. El frontend las repite solo para dar feedback inmediato.
- Los DTOs se usan solo en la frontera entre las capas APIs y Presentación. Cada lado mapea a sus propios modelos.

---
