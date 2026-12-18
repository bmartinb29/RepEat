# Instrucciones para GitHub Copilot — RepEat

## Resumen del proyecto
**RepEat** es una PWA monolítica de nutrición, peso y entrenamiento construida sobre un único archivo `index.html` (~21.8k líneas), junto con `manifest.json` e iconos (`icon-192.png`, `icon-512.png`, `apple-touch-icon.png`).

- **Frontend**: HTML5, CSS con variables semánticas, Tailwind CSS (CDN), JavaScript vanilla en `<script type="module">`, Font Awesome 6.5.1, fuentes `Inter` y `JetBrains Mono`.
- **Backend / BaaS**: Supabase (`@supabase/supabase-js@2` vía ESM CDN) con Auth, PostgreSQL + RLS, RPCs y Storage.
- **Integraciones externas**:
  - Cloudflare Turnstile (protección en pantalla de acceso).
  - `@zxing/library@0.21.3` (escáner de códigos de barras).
  - OpenFoodFacts API v2 (consulta nutricional por EAN).
  - Groq API (`chat/completions`, visión IA configurable vía `gea_app_settings`).
- **Idioma**: Interfaz, comentarios y mensajes al usuario en **español**. Identificadores de código, tablas y columnas en **inglés** (con prefijo `gea_`).

---

## Mapa de arquitectura (`index.html`)

Antes de editar, localiza el módulo exacto por su comentario de cabecera (los rangos de líneas son aproximados):

### CSS (`<style>`, L71–L1015)
| Módulo | Línea aprox. | Responsabilidad |
| --- | --- | --- |
| `[CSS MODULE 1/4]` | L73 | Design tokens (`:root` y `html[data-theme="light"]`), safe areas, colores semánticos y gráficas. |
| `[CSS MODULE 2/4]` | L196 | Reset, tipografía y controles nativos. |
| `[CSS MODULE 3/4]` | L267 | Tarjetas (`.gea-card`), navegación, calendario y modales. |
| `[CSS MODULE 4/4]` | L709 | Capa semántica para modo claro (`html[data-theme="light"]`). |

### Vistas HTML (`<body>`, L1017–L1571)
| Pestaña | Sección | Línea aprox. |
| --- | --- | --- |
| 1. Hoy | `#tab-hoy` | L1067 |
| 2. Despensa | `#tab-despensa` | L1155 |
| 3. Entreno | `#tab-entreno` | L1217 |
| 4. Progreso | `#tab-progreso` | L1289 |
| 5. Ajustes | `#tab-ajustes` | L1380 |

### JavaScript (`<script>`, tema L51–L69 y módulo principal L1572–L21818)
| Módulo | Línea aprox. | Responsabilidad |
| --- | --- | --- |
| `[JS MODULE 0]` | L51 | `theme-boot`: arranque síncrono del tema sin FOUC (`gea_theme_pref`). |
| `[JS MODULE 1/12]` | L1576 | `theme`: gestión de tema (`system` / `light` / `dark`). |
| `[JS MODULE 2/12]` | L1673 | `state`: constantes (buckets, defaults), estado central `state` y utilidades. |
| `[JS MODULE 3/12]` | L3613 | `cloud`: cliente Supabase, Turnstile, Auth, lectura/escritura y Storage. |
| `[JS MODULE 4/12]` | L5321 | `navigation`: navegación principal, modales y viewport. |
| `[JS MODULE 5/12]` | L5698 | `tab-hoy`: diario, suplementación y comidas. |
| `[JS MODULE 6/12]` | L6118 | `meal-entry`: entrada de comidas (despensa, voz, barcode, foto IA / Groq). |
| `[JS MODULE 7/12]` | L10073 | `autocuadre`: algoritmo para cuadrar el día e historial escalable / peri-entreno. |
| `[JS MODULE 8/12]` | L12555 | `tab-despensa`: alimentos personales, básicos públicos y platos (`packs`). |
| `[JS MODULE 9/12]` | L14813 | `tab-calendario`: calendario, KPIs y auditoría diaria. |
| `[JS MODULE 10/12]` | L15755 | `tab-peso`: proyección de peso y gráfica SVG reactiva. |
| `[JS MODULE 11/12]` | L16544 | `tab-ajustes`: fases, suplementos, hoja de ruta y preferencias. |
| `[JS MODULE 12/12]` | L18281 | `tab-entreno` & `main`: inventario, rutinas, ejercicios, marcas y arranque inicial (`L21799`). |

---

## Convenciones obligatorias

### Edición en el monolito
- **Cambios quirúrgicos**: nunca reescribas ni reformatees `index.html` completo. Limita el diff a la función o sección exacta.
- **No introduzcas build tools ni dividan archivos** salvo que se pida explícitamente: la app se despliega como estáticos planos desde `index.html`.
- Mantén el estado sincronizado con el objeto central `state` y los helpers de persistencia en `[JS MODULE 3/12]`.

### Nomenclatura y almacenamiento
- **Prefijo `gea_`**: todas las tablas de Supabase, funciones RPC y claves de `localStorage` usan el prefijo `gea_` (ej. `gea_foods`, `gea_theme_pref`, `gea_peri_config_`).
- **Colores y clases**: reutiliza los tokens CSS (`--bg-card`, `--text-primary`, `--accent-ink`, `--sem-green-ink`, etc.) y las clases `gea-*` / colores Tailwind `gea*` definidos en `tailwind.config`.
- **Modo claro y oscuro**: cualquier estilo nuevo debe verse bien tanto en `html[data-theme="dark"]` como en `html[data-theme="light"]`. Evita colores hex fijos cuando exista un token semántico.
- **PWA / móvil**: respeta `--safe-top`, `--safe-bottom`, `--nav-bottom-offset` y el comportamiento en modo `standalone` (`viewport-fit=cover`).

### Supabase, esquema y seguridad
- **Tablas observadas**: `gea_profiles`, `gea_phases`, `gea_foods`, `gea_basic_foods`, `gea_packs`, `gea_pack_items`, `gea_weights`, `gea_daily_logs`, `gea_supplements`, `gea_roadmap`, `gea_exercise_catalog`, `gea_routines`, `gea_routine_items`, `gea_exercise_logs`, `gea_app_settings`.
- **RPCs observadas**: `gea_admin_check_food_pack_usage`, `gea_admin_check_exercise_routine_usage`.
- **Buckets de Storage**: `food-images` y `exercise-media`.
- **Compatibilidad de esquema**: conserva las guardas existentes ante columnas legacy (por ejemplo, reintentos sin `image_url` / `meal_tags` ante errores `PGRST204` o fallbacks en `gea_profiles`).
- **Control de versiones de BD**: registra cualquier cambio de esquema o RLS en migraciones SQL locales (`supabase/migrations/YYYYMMDDHHMMSS_descripcion.sql`, ignoradas en Git mientras el repositorio sea público).
- **Seguridad**:
  - **Nunca** incluyas `service_role` keys, contraseñas ni tokens privados en `index.html` ni en el repositorio.
  - La clave `anon` del cliente es pública por diseño y **depende estrictamente de RLS** en todas las tablas (`user_id = auth.uid()` en datos personales; escritura restringida a administradores en catálogos compartidos como `gea_basic_foods`, filas públicas de `gea_exercise_catalog` y `gea_app_settings`).
  - Al añadir nuevas tablas, incluye siempre `ALTER TABLE ... ENABLE ROW LEVEL SECURITY;` y políticas explícitas para `SELECT`, `INSERT`, `UPDATE` y `DELETE` en la misma migración.
  - Mantén cualquier clave externa privada (ej. API key de Groq) fuera del código fuente y en `.env` (ignorado en `.gitignore`) o en almacenamiento del lado del servidor / Edge Functions si se migra en el futuro.

---

## Checklist de verificación tras cada cambio
1. Comprobar que no hay errores de sintaxis en el `<script type="module">` ni etiquetas HTML/CSS sin cerrar.
2. Revisar en navegador (modo oscuro y modo claro) y en ancho móvil / `standalone` (safe areas y barra de navegación).
3. Revisar consola del navegador: sin errores de Supabase, RLS ni `PGRST*`.
4. Si se tocó el esquema o RLS, asegurar que existe la migración SQL correspondiente en `supabase/migrations/`.
