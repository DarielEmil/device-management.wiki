<!-- obsidian --><h1 data-heading="UI/UX — Device Management">UI/UX — Device Management</h1>
<p>Guía visual resumida para el inventario de activos IT: registrar equipos, prestarlos a empleados y seguir su historial y estado.</p>
<blockquote>
<p><strong>Relacionado:</strong> <a class="internal-link" href="Arquitectura" data-href="Arquitectura">Arquitectura</a> (casos de uso y estados)</p>
</blockquote>
<hr>
<h2 data-heading="1. Estilo">1. Estilo</h2>
<p><strong>Minimal SaaS, desktop-first.</strong> Interfaz plana y densa en información, pensada para tablas.</p>
<ol>
<li><strong>La estructura se marca con bordes de 1px, no con sombras.</strong> Las sombras solo van en lo que flota (dropdowns y modales).</li>
<li><strong>El color de marca solo aparece en acciones, foco y estados.</strong> Nunca como decoración.</li>
<li><strong>Una sola acción primaria por pantalla.</strong></li>
<li><strong>Los identificadores técnicos (serial, IMEI, MAC, asset tag) siempre en monoespaciada.</strong></li>
</ol>
<p>Iconos: <strong>Lucide</strong>, trazo 1.5px, 20px base y 16px en tablas y botones.</p>
<hr>
<h2 data-heading="2. Color">2. Color</h2>
<h3 data-heading="2.1 Base">2.1 Base</h3>

Token | Hex | Uso
-- | -- | --
--dm-primary | #0F766E | Botón primario, links, foco, selección
--dm-primary-hover | #115E59 | Hover / pressed del primario
--dm-ink | #0F172A | Titulares y texto principal
--dm-surface | #FFFFFF | Fondo de página, cards, inputs
--dm-panel | #F8FAFC | Sidebar, header de tabla, hover de fila
--dm-border | #E2E8F0 | Borde por defecto
--dm-border-strong | #CBD5E1 | Hover de card, borde de input
--dm-muted | #64748B | Texto secundario, placeholders


<hr>
<h2 data-heading="4. Espaciado, radios y elevación">4. Espaciado, radios y elevación</h2>
<ul>
<li><strong>Espaciado:</strong> base 4px → <code>4 · 8 · 12 · 16 · 24 · 32 · 48</code></li>
<li><strong>Radios:</strong> 4px en inputs y botones · 8px en cards · 12px en modales · pill en badges y avatares</li>
<li><strong>Sombras:</strong> solo en dropdowns y modales</li>
<li><strong>Tabla:</strong> filas de 44px, header en <code>--dm-panel</code></li>
</ul>
<hr>
<h2 data-heading="5. Pantallas clave">5. Pantallas clave</h2>
<h3 data-heading="5.1 Login / Registro">5.1 Login / Registro</h3>
<ul>
<li><strong>Propósito:</strong> entrar a la app o crear una cuenta.</li>
<li><strong>Layout:</strong> card centrada de ~400px sobre <code>--dm-panel</code>, borde 1px y radio de 8px. Campos de email y contraseña.</li>
<li><strong>Acción primaria:</strong> "Iniciar sesión" (o "Crear cuenta" en registro), botón a ancho completo en <code>--dm-primary</code>.</li>
<li><strong>UX:</strong> un link bajo el botón cambia entre login y registro sin salir de la card. Los errores se muestran inline bajo cada campo, nunca en un alert genérico.</li>
</ul>
<h3 data-heading="5.2 Dashboard">5.2 Dashboard</h3>
<ul>
<li><strong>Propósito:</strong> ver de un vistazo el estado del inventario y de los préstamos. Es la primera pantalla después del login.</li>
<li><strong>Layout:</strong>
<ol>
<li><strong>Fila de 4 KPIs</strong> (cards con borde 1px): equipos totales · disponibles · prestados · devoluciones atrasadas. El número va en H1 con <code>tabular-nums</code> y la etiqueta en Caption <code>--dm-muted</code>.</li>
<li><strong>Devoluciones próximas y atrasadas:</strong> tabla corta (empleado, equipo, fecha prevista, días restantes/atraso) ordenada por fecha, con badges <em>Por vencer</em> / <em>Atrasado</em>.</li>
<li><strong>Actividad reciente:</strong> lista de los últimos préstamos y devoluciones, con fecha y quién los registró.</li>
<li><strong>Equipos por tipo:</strong> barras horizontales simples, sin colores de marca.</li>
</ol>
</li>
<li><strong>Acción primaria:</strong> "Nuevo préstamo" (<a class="internal-link" href="Arquitectura#CU-03 — Realizar préstamo" data-href="Arquitectura#CU-03 — Realizar préstamo" aria-label="Arquitectura > CU-03 — Realizar préstamo" data-tooltip-position="top">CU-03</a>).</li>
<li><strong>UX:</strong>
<ul>
<li>Cada KPI es clicable y lleva a la pantalla ya filtrada (p. ej. <em>Prestados</em> → Inventario con <code>estado=prestado</code>; <em>Atrasadas</em> → Préstamos con <em>Atrasado</em>).</li>
<li>Cada bloque tiene su estado vacío con texto, sin ilustraciones, y skeletons mientras carga.</li>
<li>El <strong>Empleado</strong> ve una versión reducida: sus préstamos activos con su fecha de devolución y los equipos disponibles.</li>
</ul>
</li>
</ul>
<h3 data-heading="5.3 Inventario de equipos">5.3 Inventario de equipos</h3>
<ul>
<li><strong>Propósito:</strong> buscar, filtrar y gestionar todos los equipos registrados (<a class="internal-link" href="Arquitectura#CU-01 — Registrar equipo" data-href="Arquitectura#CU-01 — Registrar equipo" aria-label="Arquitectura > CU-01 — Registrar equipo" data-tooltip-position="top">CU-01</a>, <a class="internal-link" href="Arquitectura#CU-05 — Consultar equipos disponibles" data-href="Arquitectura#CU-05 — Consultar equipos disponibles" aria-label="Arquitectura > CU-05 — Consultar equipos disponibles" data-tooltip-position="top">CU-05</a>).</li>
<li><strong>Layout:</strong> barra de búsqueda y filtros (tipo, estado) sobre una tabla (código, nombre, tipo, marca, modelo, estado) con filas de 44px y header en <code>--dm-panel</code>.</li>
<li><strong>Acción primaria:</strong> "Agregar equipo", arriba a la derecha.</li>
<li><strong>UX:</strong> el estado va como badge (ver 2.2) y el código en Geist Mono. Desde un equipo <em>Disponible</em> se puede iniciar un préstamo con ese equipo ya seleccionado. El <strong>Empleado</strong> solo ve los <em>Disponibles</em> y sin acciones.</li>
</ul>
<h3 data-heading="5.4 Préstamos">5.4 Préstamos</h3>
<ul>
<li><strong>Propósito:</strong> prestar equipos, registrar devoluciones y consultar el historial (<a class="internal-link" href="Arquitectura#CU-03 — Realizar préstamo" data-href="Arquitectura#CU-03 — Realizar préstamo" aria-label="Arquitectura > CU-03 — Realizar préstamo" data-tooltip-position="top">CU-03</a>, <a class="internal-link" href="Arquitectura#CU-04 — Registrar devolución" data-href="Arquitectura#CU-04 — Registrar devolución" aria-label="Arquitectura > CU-04 — Registrar devolución" data-tooltip-position="top">CU-04</a>, <a class="internal-link" href="Arquitectura#CU-06 — Consultar préstamos" data-href="Arquitectura#CU-06 — Consultar préstamos" aria-label="Arquitectura > CU-06 — Consultar préstamos" data-tooltip-position="top">CU-06</a>).</li>
<li><strong>Layout:</strong> pestañas <strong>Activos · Devueltos · Todos</strong>, búsqueda por empleado o equipo, y una tabla (empleado, equipo, fecha de préstamo, fecha prevista, fecha real, estado). <em>Activos</em> se ordena por fecha prevista, primero los atrasados.</li>
<li><strong>Acción primaria:</strong> "Nuevo préstamo" → modal con:
<ul>
<li>Selector de <strong>empleado</strong> con búsqueda.</li>
<li>Selector de <strong>equipo</strong> que solo lista los <em>Disponibles</em>.</li>
<li><strong>Fecha prevista</strong> con un date picker que no permite días anteriores a hoy.</li>
<li>"Confirmar préstamo" queda deshabilitado hasta completar los tres campos.</li>
</ul>
</li>
<li><strong>UX:</strong>
<ul>
<li>"Registrar devolución" es una acción de fila (ghost) en los préstamos activos y pide confirmación en un modal corto con el equipo y el empleado.</li>
<li>Si el equipo dejó de estar disponible al confirmar: error en el modal, <em>"El equipo seleccionado no está disponible."</em>, y se vuelve a elegir.</li>
<li>El <strong>Empleado</strong> solo ve sus préstamos, sin acciones.</li>
</ul>
</li>
</ul>
<h3 data-heading="5.5 Gestión de usuarios">5.5 Gestión de usuarios</h3>
<ul>
<li><strong>Propósito:</strong> administrar quién usa la app y cuántos préstamos activos tiene cada uno.</li>
<li><strong>Layout:</strong> tabla de usuarios (nombre, email, rol, préstamos activos, estado) con filtro por rol (<em>Encargado</em> / <em>Empleado</em>).</li>
<li><strong>Acción primaria:</strong> "Invitar usuario".</li>
<li><strong>UX:</strong> desactivar un usuario siempre pide confirmación en un modal que indica cuántos préstamos activos tiene.</li>
</ul>
<hr>
<h2 data-heading="6. Tokens CSS">6. Tokens CSS</h2>
<pre><code class="language-css">:root {
  --dm-primary: #0F766E;
  --dm-primary-hover: #115E59;
  --dm-ink: #0F172A;
  --dm-surface: #FFFFFF;
  --dm-panel: #F8FAFC;
  --dm-border: #E2E8F0;
  --dm-border-strong: #CBD5E1;
  --dm-muted: #64748B;

  --dm-font: 'Geist', -apple-system, 'Segoe UI', system-ui, sans-serif;
  --dm-font-mono: 'Geist Mono', ui-monospace, 'SF Mono', Menlo, monospace;

  --dm-radius-sm: 4px;
  --dm-radius-md: 8px;
  --dm-radius-lg: 12px;
  --dm-focus-ring: 0 0 0 3px rgba(15, 118, 110, .25);
}
</code></pre>
<hr>
<h2 data-heading="Pendientes">Pendientes</h2>
<ul class="contains-task-list">
<li class="task-list-item" data-task=" "><input class="task-list-item-checkbox" type="checkbox">Modo oscuro</li>
<li class="task-list-item is-checked" data-task="x"><input class="task-list-item-checkbox" type="checkbox" checked>Alinear los estados con los casos de uso (Disponible / Prestado · Activo / Devuelto)</li>
<li class="task-list-item" data-task=" "><input class="task-list-item-checkbox" type="checkbox">¿Más estados de equipo en el futuro? (<em>En reparación</em>, <em>Perdido / Robado</em>, <em>Retirado</em>). Colores reservados: ámbar, rojo y gris de 2.2</li>
</ul># UI/UX — Device Management

Guía visual resumida para el inventario de activos IT: registrar equipos, prestarlos a empleados y seguir su historial y estado.

> **Relacionado:** [[[Arquitectura](https://github.com/DarielEmil/device-management/wiki/Arquitectura)]] (casos de uso y estados)

---

## 1. Estilo

**Minimal SaaS, desktop-first.** Interfaz plana y densa en información, pensada para tablas.

1. **La estructura se marca con bordes de 1px, no con sombras.** Las sombras solo van en lo que flota (dropdowns y modales).
2. **El color de marca solo aparece en acciones, foco y estados.** Nunca como decoración.
3. **Una sola acción primaria por pantalla.**
4. **Los identificadores técnicos (serial, IMEI, MAC, asset tag) siempre en monoespaciada.**

Iconos: **Lucide**, trazo 1.5px, 20px base y 16px en tablas y botones.

---

## 2. Color

### 2.1 Base

| Token | Hex | Uso |
|---|---|---|
| `--dm-primary` | `#0F766E` | Botón primario, links, foco, selección |
| `--dm-primary-hover` | `#115E59` | Hover / pressed del primario |
| `--dm-ink` | `#0F172A` | Titulares y texto principal |
| `--dm-surface` | `#FFFFFF` | Fondo de página, cards, inputs |
| `--dm-panel` | `#F8FAFC` | Sidebar, header de tabla, hover de fila |
| `--dm-border` | `#E2E8F0` | Borde por defecto |
| `--dm-border-strong` | `#CBD5E1` | Hover de card, borde de input |
| `--dm-muted` | `#64748B` | Texto secundario, placeholders |

> **Contraste:** `#0F766E` sobre blanco da 5.5:1, así que sirve para botón con texto blanco y para links (cumple WCAG AA).

### 2.2 Badges de estado

Badge en pill con fondo suave y texto oscuro del mismo tono. Los estados siguen los de [[Arquitectura#5.3 Estados|[Arquitectura §5.3](https://github.com/DarielEmil/device-management/wiki/Arquitectura#5.3%20Estados)]].

**Equipo**

| Estado | Fondo | Texto |
|---|---|---|
| Disponible | `#F0FDF4` | `#15803D` |
| Prestado | `#EFF6FF` | `#1D4ED8` |

**Préstamo**

| Estado | Fondo | Texto | Nota |
|---|---|---|---|
| Activo | `#EFF6FF` | `#1D4ED8` | |
| Devuelto | `#F1F5F9` | `#475569` | |
| Por vencer | `#FFFBEB` | `#B45309` | Derivado: activo y vence en ≤ 3 días |
| Atrasado | `#FEF2F2` | `#B91C1C` | Derivado: activo y pasó la fecha prevista |

> *Por vencer* y *Atrasado* no son estados guardados en la DB: se calculan con la fecha prevista y se muestran **en lugar de** *Activo*.

---

## 3. Tipografía

**UI:** Geist Sans · **Datos técnicos:** Geist Mono
Pesos: 400 / 500 / 600. Usar `font-variant-numeric: tabular-nums` en tablas.

| Estilo | Tamaño / interlineado | Peso |
|---|---|---|
| H1 | 28 / 36 | 600 |
| H2 | 20 / 28 | 600 |
| H3 | 16 / 24 | 500 |
| Body | 14 / 20 | 400 |
| Small | 13 / 18 | 400 |
| Caption | 12 / 16 | 400 |
| Mono | 13 / 18 | 400 |

---

## 4. Espaciado, radios y elevación

- **Espaciado:** base 4px → `4 · 8 · 12 · 16 · 24 · 32 · 48`
- **Radios:** 4px en inputs y botones · 8px en cards · 12px en modales · pill en badges y avatares
- **Sombras:** solo en dropdowns y modales
- **Tabla:** filas de 44px, header en `--dm-panel`

---

## 5. Pantallas clave

### 5.1 Login / Registro

- **Propósito:** entrar a la app o crear una cuenta.
- **Layout:** card centrada de ~400px sobre `--dm-panel`, borde 1px y radio de 8px. Campos de email y contraseña.
- **Acción primaria:** "Iniciar sesión" (o "Crear cuenta" en registro), botón a ancho completo en `--dm-primary`.
- **UX:** un link bajo el botón cambia entre login y registro sin salir de la card. Los errores se muestran inline bajo cada campo, nunca en un alert genérico.

### 5.2 Dashboard

- **Propósito:** ver de un vistazo el estado del inventario y de los préstamos. Es la primera pantalla después del login.
- **Layout:**
  1. **Fila de 4 KPIs** (cards con borde 1px): equipos totales · disponibles · prestados · devoluciones atrasadas. El número va en H1 con `tabular-nums` y la etiqueta en Caption `--dm-muted`.
  2. **Devoluciones próximas y atrasadas:** tabla corta (empleado, equipo, fecha prevista, días restantes/atraso) ordenada por fecha, con badges *Por vencer* / *Atrasado*.
  3. **Actividad reciente:** lista de los últimos préstamos y devoluciones, con fecha y quién los registró.
  4. **Equipos por tipo:** barras horizontales simples, sin colores de marca.
- **Acción primaria:** "Nuevo préstamo" ([[Arquitectura#[CU-03](https://github.com/DarielEmil/device-management/wiki/Arquitectura#CU-03%20%E2%80%94%20Realizar%20pr%C3%A9stamo) — Realizar préstamo|CU-03]]).
- **UX:**
  - Cada KPI es clicable y lleva a la pantalla ya filtrada (p. ej. *Prestados* → Inventario con `estado=prestado`; *Atrasadas* → Préstamos con *Atrasado*).
  - Cada bloque tiene su estado vacío con texto, sin ilustraciones, y skeletons mientras carga.
  - El **Empleado** ve una versión reducida: sus préstamos activos con su fecha de devolución y los equipos disponibles.

### 5.3 Inventario de equipos

- **Propósito:** buscar, filtrar y gestionar todos los equipos registrados ([[Arquitectura#[CU-01](https://github.com/DarielEmil/device-management/wiki/Arquitectura#CU-01%20%E2%80%94%20Registrar%20equipo) — Registrar equipo|CU-01]], [[Arquitectura#[CU-05](https://github.com/DarielEmil/device-management/wiki/Arquitectura#CU-05%20%E2%80%94%20Consultar%20equipos%20disponibles) — Consultar equipos disponibles|CU-05]]).
- **Layout:** barra de búsqueda y filtros (tipo, estado) sobre una tabla (código, nombre, tipo, marca, modelo, estado) con filas de 44px y header en `--dm-panel`.
- **Acción primaria:** "Agregar equipo", arriba a la derecha.
- **UX:** el estado va como badge (ver 2.2) y el código en Geist Mono. Desde un equipo *Disponible* se puede iniciar un préstamo con ese equipo ya seleccionado. El **Empleado** solo ve los *Disponibles* y sin acciones.

### 5.4 Préstamos

- **Propósito:** prestar equipos, registrar devoluciones y consultar el historial ([[Arquitectura#[CU-03](https://github.com/DarielEmil/device-management/wiki/Arquitectura#CU-03%20%E2%80%94%20Realizar%20pr%C3%A9stamo) — Realizar préstamo|CU-03]], [[Arquitectura#[CU-04](https://github.com/DarielEmil/device-management/wiki/Arquitectura#CU-04%20%E2%80%94%20Registrar%20devoluci%C3%B3n) — Registrar devolución|CU-04]], [[Arquitectura#[CU-06](https://github.com/DarielEmil/device-management/wiki/Arquitectura#CU-06%20%E2%80%94%20Consultar%20pr%C3%A9stamos) — Consultar préstamos|CU-06]]).
- **Layout:** pestañas **Activos · Devueltos · Todos**, búsqueda por empleado o equipo, y una tabla (empleado, equipo, fecha de préstamo, fecha prevista, fecha real, estado). *Activos* se ordena por fecha prevista, primero los atrasados.
- **Acción primaria:** "Nuevo préstamo" → modal con:
  - Selector de **empleado** con búsqueda.
  - Selector de **equipo** que solo lista los *Disponibles*.
  - **Fecha prevista** con un date picker que no permite días anteriores a hoy.
  - "Confirmar préstamo" queda deshabilitado hasta completar los tres campos.
- **UX:**
  - "Registrar devolución" es una acción de fila (ghost) en los préstamos activos y pide confirmación en un modal corto con el equipo y el empleado.
  - Si el equipo dejó de estar disponible al confirmar: error en el modal, *"El equipo seleccionado no está disponible."*, y se vuelve a elegir.
  - El **Empleado** solo ve sus préstamos, sin acciones.

### 5.5 Gestión de usuarios

- **Propósito:** administrar quién usa la app y cuántos préstamos activos tiene cada uno.
- **Layout:** tabla de usuarios (nombre, email, rol, préstamos activos, estado) con filtro por rol (*Encargado* / *Empleado*).
- **Acción primaria:** "Invitar usuario".
- **UX:** desactivar un usuario siempre pide confirmación en un modal que indica cuántos préstamos activos tiene.

---

## 6. Tokens CSS

```css
:root {
  --dm-primary: #0F766E;
  --dm-primary-hover: #115E59;
  --dm-ink: #0F172A;
  --dm-surface: #FFFFFF;
  --dm-panel: #F8FAFC;
  --dm-border: #E2E8F0;
  --dm-border-strong: #CBD5E1;
  --dm-muted: #64748B;

  --dm-font: 'Geist', -apple-system, 'Segoe UI', system-ui, sans-serif;
  --dm-font-mono: 'Geist Mono', ui-monospace, 'SF Mono', Menlo, monospace;

  --dm-radius-sm: 4px;
  --dm-radius-md: 8px;
  --dm-radius-lg: 12px;
  --dm-focus-ring: 0 0 0 3px rgba(15, 118, 110, .25);
}
```

---
