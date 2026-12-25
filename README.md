# GTA VI Personal Tracker — Data Repository

Repositorio de datos privados para el checklist personal de GTA VI.  
La interfaz web pública (`gta_app_trakcer`) lee y actualiza estos archivos directamente desde el navegador usando un **Fine-grained Personal Access Token (PAT)** con acceso exclusivo `Contents: Read and write` sobre este repositorio.

## Archivos en la raíz

- **`activities.csv`** — Catálogo maestro de actividades, secretos, vehículos, armas y notas (UTF-8, 14 columnas).
- **`progress.json`** — Estado personal de progreso (`done`, `favorite`, `skipped`, `note`, `steps`, `updatedAt`) y preferencias (`settings`). Lo crea y actualiza automáticamente la aplicación.
- **`todo.json`** — Buzón de ideas y enlaces rápidos por investigar antes de pasarlos a `activities.csv`. Lo crea y actualiza automáticamente la aplicación.

## Reglas al actualizar `activities.csv`

1. **No reutilices ni cambies `id` existentes:** `progress.json` vincula tu progreso por `id`. Agrega filas nuevas con IDs crecientes (`77`, `78`, ...).
2. **Codificación UTF-8:** Guarda siempre el CSV en UTF-8 con comillas dobles estándar cuando haya comas o saltos de línea.
3. **14 columnas esperadas:**
   `id`, `fecha_nota_usuario`, `link_original`, `plataforma`, `estado_acceso`, `categoria`, `titulo_o_tema`, `actividad_por_hacer`, `pasos_detallados`, `ubicacion_para_buscar_en_jeanropke`, `recompensa_o_requisito`, `info_adicional_duplicados_relacionados`, `notas_no_perder`, `hecho_pendiente`.
4. **Precedencia de estado:** Si un `id` ya existe en `progress.json`, gana `progress.json`. Si es un `id` nuevo, la app toma `hecho_pendiente` del CSV (`hecho` → completado, cualquier otro → pendiente).

## Flujo de edición PC + Móvil

- Puedes actualizar `activities.csv` directamente desde el modal **Actualizar CSV** de la app web, o editando este repo localmente y haciendo `git pull --rebase && git push`.
- Si hiciste cambios desde el celular en `progress.json`, ejecuta `git pull --rebase` aquí antes de hacer `git push`.
- **Nunca guardes tu PAT dentro de este repositorio.**
