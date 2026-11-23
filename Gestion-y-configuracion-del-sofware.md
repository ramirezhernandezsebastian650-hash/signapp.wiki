# SCM · SignApp
## IA Generated

**Equipo:** Sebastián Ramírez Hernández, José David Moreno Ahumada · **Versión del documento:** 1.0 · **Actualizado:** 2026-10-20

## 1. Ítems de configuración

| Ítem | Dónde vive | Cómo se nombra |
|---|---|---|
| Código y pruebas | `frontend/src/`, `backend/src/` | camelCase para archivos TS/JS (`autenticacion.ts`), PascalCase para componentes React (`App.tsx`) |
| Backlog | `backlog.md` | `HU01`, `HU02`, `HU03`... (Historias de Usuario) |
| Infraestructura como código | `database/` | Scripts SQL de migración numerados (`01_init.sql`, `02_tables.sql`) |
| Solicitudes de cambio | `docs/CR/` | `CR-<n>-<tema>.md` (ej. `CR-001-firma-digital.md`) |
| Documentación | `README.md`, `docs/` | kebab-case en minúsculas (`guia-importacion.md`) |

**No se versiona:** `node_modules/`, `.env`, `.env.*`, `*.local`, `dist/`, `/chrome/`.  
**Secretos:** Las credenciales reales viven exclusivamente en las variables de entorno de Vercel/Render y Supabase. En el repositorio se mantiene un archivo `.env.example` con la estructura sin valores sensibles.

## 2. Estrategia de ramas

**Elegimos Feature-Branch Workflow (basado en GitFlow / GitHub Flow)** porque aísla el desarrollo de funcionalidades independientes, evita que código inestable bloquee el trabajo del otro desarrollador y permite aplicar parches urgentes directamente en producción sin arrastrar tareas a medio terminar.  
**Costo que aceptamos:** Tiempo adicional dedicado a la revisión de código (Pull Requests) y resolución puntual de conflictos al integrar en `develop`, y lo reducimos integrando cambios en ramas cortas de vida máxima de 2 a 3 días.

| Rama | Sale de | Se fusiona en | Nombre |
|---|---|---|---|
| Producción | - | - | `main` |
| Desarrollo | `main` | `main` | `develop` |
| Funcionalidad | `develop` | `develop` | `feature/hu<número>-<nombre-corto>` |
| Hotfix | `main` | `main` y `develop` | `hotfix/<descripcion-corta>` |

**Reglas.** La rama `main` está protegida contra pushes directos. Se exige al menos 1 aprobación de revisión de código (Code Review) por parte del compañero de equipo y la ejecución exitosa de pruebas unitarias/linter antes de hacer merge en `develop` o `main`.  
**Commits:** `<tipo>(<alcance>): <descripción corta en presente y minúscula> #<issue>`. Ejemplo: `feat(auth): agregar validación con Zod en formulario de registro #1`.

## 3. Versionado y líneas base

Usamos **Semantic Versioning (SemVer: MAJOR.MINOR.PATCH)**.  
- **MAJOR:** Cambios incompatibles en la API o arquitectura base.  
- **MINOR:** Nueva funcionalidad compatible con versiones anteriores (ej. nueva HU completada).  
- **PATCH:** Correcciones de errores (*hotfixes*) que no añaden funcionalidades.  

Cada línea base es una etiqueta `v<MAJOR>.<MINOR>.<PATCH>` sobre la rama `main`.

| Línea base | Contenido | Aprobó | Fecha |
|---|---|---|---|
| `v1.0.0` | Estructura base del monorepo (`frontend`, `backend`, `database`), autenticación de usuarios y firmas en PDF | Sebastián Ramírez, José Moreno | 2026-10-12 |
| `v1.1.0` | Integración de Supabase, envío de correos y panel de administración de documentos | Sebastián Ramírez, José Moreno | 2026-10-20 |

## 4. Control de cambios

**Flujo:**  
1. Redacción de la solicitud `CR-xxx` en `docs/CR/`.  
2. Revisión e impacto por el comité.  
3. Si se aprueba, se crea el issue y la rama `feature/` correspondiente.  
4. Implementación, PR y Merge en `develop`.  
5. Despliegue en `main` generando una nueva etiqueta de versión.  

**Comité:** Sebastián Ramírez Hernández y José David Moreno Ahumada; reuniones al inicio y cierre de cada Sprint (semanal).  
**Base de cálculo:** velocidad de **15** puntos por sprint (entre **12** y **18**) y COP **2.0 M** por sprint.

### CR-001 · Integración de Módulo de Verificación de Firma Digital

| Campo | Respuesta |
|---|---|
| Ítems afectados | `backend/src/pdf.ts`, `backend/src/rutas/firmar.ts`, `frontend/src/pages/`, `backlog.md` |
| Impacto | +5 puntos ≈ 0.33 sprints ≈ COP 0.66 M (de 0.5 M a 0.8 M) |
| Riesgo | Incompatibilidad con versiones anteriores de archivos PDF generados antes de v1.1.0 |
| Decisión | **Aprobar**: Añade valor crítico de seguridad y validez legal al sistema de firmas |
| Nueva línea base | `v1.2.0` |

## 5. Ambientes y estado

| Ambiente | Rama | Versión | Estado |
|---|---|---|---|
| Desarrollo | `develop` | `v1.1.0-dev` | Operativo (Entorno local / Staging) |
| Producción | `main` | `v1.1.0` | Operativo (Vercel / Render / Supabase) |

**Volver atrás:** En caso de fallo crítico en producción, se realiza un rollback automático desde el panel de despliegue (Vercel/Render) a la versión previamente desplegada correspondiente a la etiqueta estable anterior (ej. `v1.0.0`), o se ejecuta `git revert` sobre el commit defectuoso en `main`.