<!-- obsidian --><h1 data-heading="Device Management — Introducción al Proyecto">Device Management — Introducción al Proyecto</h1>
<blockquote>
<p><strong>¿Qué es?</strong> Una plataforma corporativa para el <strong>inventario, control y trazabilidad de activos tecnológicos</strong> (portátiles, monitores, periféricos, equipos móviles y accesorios de telecomunicaciones) que se asignan a los colaboradores de una organización mediante préstamos.</p>
</blockquote>
<blockquote>
<p><strong>Relacionado:</strong> <a class="https://github.com/DarielEmil/device-management/wiki/Architectura" href="Arquitectura" data-href="Arquitectura">Arquitectura</a> · <a class="internal-link" href="Diagrama ER Base de datos" data-href="Diagrama ER Base de datos">Diagrama ER Base de datos</a> · <a class="internal-link" href="UI-UX" data-href="UI-UX">UI-UX</a></p>
</blockquote>
<hr>
<h2 data-heading="1. Objetivos clave">1. Objetivos clave</h2>
<ol>
<li><strong>Control unificado de inventario</strong> — catálogo de equipos con código de activo único, características técnicas y estado en tiempo real.</li>
<li><strong>Trazabilidad integral de préstamos</strong> — cada asignación y devolución registra fecha estipulada, fecha efectiva y el responsable administrativo que la ejecutó.</li>
<li><strong>Monitoreo proactivo</strong> — dashboard que detecta préstamos por vencer y devoluciones atrasadas.</li>
<li><strong>Control de acceso por roles (RBAC)</strong> — segregación entre <strong>Encargado</strong> (gestión total) y <strong>Empleado</strong> (consulta de catálogo y préstamos propios).</li>
</ol>
<h2 data-heading="2. Actores">2. Actores</h2>

Actor | Qué puede hacer
-- | --
Encargado | Registra equipos y empleados, gestiona préstamos y devoluciones, ve todo el inventario
Empleado | Consulta equipos disponibles y solo sus propios préstamos (sin acciones de gestión)


<p><strong>Pendientes principales:</strong> definir el stack (framework backend/frontend y motor de DB), tiempo de expiración de sesión, confirmar la relación empleado↔usuario, evaluar estado <em>Vencido</em> para préstamos atrasados, modo oscuro y estructura de carpetas por capa.</p>
<hr>
<p><em>Existe además una copia consolidada externa: <code>WorkStation/device-management/Device_Management_Especificacion_Tecnica.docx</code> (versión 1.0, Aprobado / Especificación de Referencia) que integra Arquitectura v0.3 + ER v0.4 + UI/UX v0.4.</em></p># Device Management — Introducción al Proyecto

> **¿Qué es?** Una plataforma corporativa para el **inventario, control y trazabilidad de activos tecnológicos** (portátiles, monitores, periféricos, equipos móviles y accesorios de telecomunicaciones) que se asignan a los colaboradores de una organización mediante préstamos.

> **Relacionado:** [[[Arquitectura](https://github.com/DarielEmil/device-management/wiki/Arquitectura)]] · [[[Diagrama ER Base de datos](https://github.com/DarielEmil/device-management/wiki/Diagrama%20ER%20Base%20de%20datos)]] · [[[UI-UX](https://github.com/DarielEmil/device-management/wiki/UI-UX)]]

---

## 1. Objetivos clave

1. **Control unificado de inventario** — catálogo de equipos con código de activo único, características técnicas y estado en tiempo real.
2. **Trazabilidad integral de préstamos** — cada asignación y devolución registra fecha estipulada, fecha efectiva y el responsable administrativo que la ejecutó.
3. **Monitoreo proactivo** — dashboard que detecta préstamos por vencer y devoluciones atrasadas.
4. **Control de acceso por roles (RBAC)** — segregación entre **Encargado** (gestión total) y **Empleado** (consulta de catálogo y préstamos propios).

## 2. Actores

| Actor | Qué puede hacer |
|---|---|
| **Encargado** | Registra equipos y empleados, gestiona préstamos y devoluciones, ve todo el inventario |
| **Empleado** | Consulta equipos disponibles y solo sus propios préstamos (sin acciones de gestión) |

## 3. Funcionalidad — Casos de uso

Detalle completo en [[Arquitectura#5. Casos de uso]].

| ID | Caso de uso | Actor | Endpoint |
|---|---|---|---|
| CU-01 | Registrar equipo | Encargado | `POST /equipos` |
| CU-02 | Registrar empleado | Encargado | `POST /empleados` |
| CU-03 | Realizar préstamo | Encargado | `POST /prestamos` |
| CU-04 | Registrar devolución | Encargado | `POST /prestamos/:id/devolucion` |
| CU-05 | Consultar equipos disponibles | Encargado, Empleado | `GET /equipos?estado=disponible` |
| CU-06 | Consultar préstamos | Encargado, Empleado | `GET /prestamos` |

**Estados** (ver [[Arquitectura#5.3 Estados]]): Equipo `Disponible ↔ Prestado` · Préstamo `Activo → Devuelto`. En la UI se derivan además los badges *Por vencer* (≤ 3 días) y *Atrasado*.

## 4. Arquitectura

Arquitectura **por capas** estricta — cada capa solo conoce la inmediata inferior:

```
┌────────── FRONTEND ──────────┐
│ UI → Lógica de negocio → APIs│
└─────────────┬────────────────┘
     HTTP/JSON + cookie de sesión
┌─────────────▼────────────────┐
│ Presentación → Lógica → DB   │
└────────────── BACKEND ───────┘
```

- **Autenticación por sesión (stateful):** el servidor guarda la sesión en DB (se almacena el *hash* del token); el navegador solo lleva una cookie `HttpOnly · Secure · SameSite=Lax`. Contraseñas con bcrypt/argon2, protección CSRF y expiración por inactividad con ventana deslizante.
- **Regla de oro:** las reglas de negocio viven en el backend; el frontend las repite solo para dar feedback inmediato. Los pasos críticos (crear préstamo + cambiar estado del equipo) se ejecutan en **una sola transacción atómica**.

## 5. Modelo de datos

```mermaid
erDiagram
    employees ||--o{ loans    : recibe
    devices   ||--o{ loans    : "se presta en"
    users     ||--o{ loans    : registra
    employees |o--o| users    : "tiene cuenta"
    users     ||--o{ sessions : abre
```

**5 tablas:** `employees`, `devices`, `loans`, `users` y `sessions` (detalle en [[[Diagrama ER Base de datos](https://github.com/DarielEmil/device-management/wiki/Diagrama%20ER%20Base%20de%20datos)]]). Reglas de integridad destacadas:

- **Un solo préstamo activo por equipo** — índice único filtrado `ux_loans_device_active` (con fallback en lógica de negocio para motores sin soporte, p. ej. MySQL).
- **PK con UUID v7** — generado en la capa de lógica; no revela volumen de registros y mantiene índices compactos.
- **Borrado lógico** — empleados, equipos y usuarios se desactivan (`is_active = FALSE`), nunca se borran, para preservar el historial.
- **Auditoría** — cada préstamo guarda quién lo registró (`registered_by_id`) y quién registró la devolución (`returned_by_id`).

## 6. UI/UX

Diseño completo en [[[UI-UX](https://github.com/DarielEmil/device-management/wiki/UI-UX)]].

- **Estilo:** Minimal SaaS, desktop-first, denso en información y pensado para tablas. Bordes de 1px (sombras solo en dropdowns y modales); el color de marca solo en acciones, foco y estados.
- **Marca:** teal `#0F766E` (5.5:1 sobre blanco, cumple WCAG AA) · tipografías **Geist Sans / Geist Mono** · identificadores técnicos siempre en monoespaciada.
- **Pantallas clave:** Login/Registro · **Dashboard** (4 KPIs clicables, devoluciones próximas/atrasadas, actividad reciente) · **Inventario** · **Préstamos** (pestañas Activos/Devueltos/Todos + modal de nuevo préstamo) · **Gestión de usuarios**.

## 7. Estado del proyecto

| Documento | Versión | Estado |
|---|---|---|
| [[[Arquitectura](https://github.com/DarielEmil/device-management/wiki/Arquitectura)]] | 0.3 | Borrador |
| [[[Diagrama ER Base de datos](https://github.com/DarielEmil/device-management/wiki/Diagrama%20ER%20Base%20de%20datos)]] | 0.4 | En revisión |
| [[[UI-UX](https://github.com/DarielEmil/device-management/wiki/UI-UX)]] | 0.4 | En revisión |

**Pendientes principales:** definir el stack (framework backend/frontend y motor de DB), tiempo de expiración de sesión, confirmar la relación empleado↔usuario, evaluar estado *Vencido* para préstamos atrasados, modo oscuro y estructura de carpetas por capa.

---

*Existe además una copia consolidada externa: `WorkStation/device-management/Device_Management_Especificacion_Tecnica.docx` (versión 1.0, Aprobado / Especificación de Referencia) que integra Arquitectura v0.3 + ER v0.4 + UI/UX v0.4.*