# Guía Completa para Developers — Zoria

Manual operativo oficial para trabajar en **`zoria.api`** (Backend — Nest.js + Supabase) y **`zoria.web`** (Frontend — Next.js), coordinados bajo **Scrum** en el tablero **`zoria-scrum`**.

---

## 0. Contexto del proyecto Zoria (ERS v0.4)

**Zoria** es una plataforma multi-tenant que provee a las empresas una **representante virtual inteligente** (avatar animado + chat con RAG) conectada a una base de conocimiento autorizada y una API compartida (`zoria.api`) para la web, el widget embebible y la futura app móvil.

- **Alcance Fase 1 (MVP actual):**
  - **Chat textual y avatar base (`RF-01`, `RF-02`):** Conversación síncrona con estados visuales `espera` → `procesando` → `respondiendo`.
  - **Motor RAG estricto (`RF-03`, `RN-01`, `RN-02`):** Responder únicamente con información de fuentes aprobadas; si no hay respaldo, abstenerse y ofrecer los canales de contacto configurados.
  - **Gestión y aprobación de conocimiento (`RF-04`, `RN-03`):** Carga de PDF, texto plano y FAQs en estado `pendiente` hasta aprobación explícita (`Aprobado`) para indexación y consulta.
  - **Branding y multi-tenancy (`RF-05`, `RF-06`, `RN-04`, `RNF-03`):** Identidad visual por empresa y aislamiento estricto por `tenant_id` en el 100 % de consultas a BD e índices vectoriales.
  - **Widget embebible (`RF-08`, `RN-05`):** Script encapsulado (`iframe` o *Shadow DOM*) con validación estricta de dominios/CORS autorizados.
- **Fase 2 (planificado, fuera del MVP inicial):** App móvil en modo presentación/quiosco (`RF-09`) e interacción por voz STT/TTS + *lip-sync* avanzado (`RF-07`).
- **Fuera de alcance:** Diapositivas/fichas visuales en app móvil, canales de terceros (WhatsApp, redes sociales), pasarelas de pago e integraciones nativas con CRM/ERP externos.

---

## Tabla de contenidos
0. [Contexto del proyecto Zoria (ERS v0.4)](#0-contexto-del-proyecto-zoria-ers-v04)
1. [Reglas de oro del equipo](#1-reglas-de-oro-del-equipo)
2. [Manejo del tablero (`zoria-scrum`) y orden para agregar tareas](#2-manejo-del-tablero-zoria-scrum-y-orden-para-agregar-tareas)
3. [Estrategia de ramas](#3-estrategia-de-ramas)
4. [Guía de commits (*Conventional Commits*)](#4-guía-de-commits-conventional-commits)
5. [Flujo diario paso a paso (con comandos Git)](#5-flujo-diario-paso-a-paso-con-comandos-git)
6. [Guía completa de Pull Requests (PR) y Code Review](#6-guía-completa-de-pull-requests-pr-y-code-review)
7. [Coordinación Backend (`zoria.api`) ↔ Frontend (`zoria.web`)](#7-coordinación-backend-zoriaapi--frontend-zoriaweb)
8. [Reporte y corrección de bugs](#8-reporte-y-corrección-de-bugs)
9. [Comandos Git útiles para el día a día](#9-comandos-git-útiles-para-el-día-a-día)
10. [Checklist obligatorio antes de abrir un PR](#10-checklist-obligatorio-antes-de-abrir-un-pr)

---

## 1. Reglas de oro del equipo

1. **Contribución individual trazable en Git:** Todos tus commits deben salir desde tu propia cuenta de GitHub. No envíes código por chat ni subas avances hechos por otro compañero bajo tu usuario; la actividad individual en Git impacta directamente la evaluación.
2. **Prohibido trabajar directo en `main` o `develop`:** Ambas ramas están protegidas. Todo cambio entra únicamente mediante una rama de trabajo y un **Pull Request (PR)** revisado.
3. **Nunca apruebes ni fusiones tu propio PR:** Todo PR requiere al menos **1 aprobación** de otro integrante del equipo tras revisar el código.
4. **Cero secretos en el repositorio:** Nunca subas archivos `.env` reales, credenciales de Supabase, API keys de LLM o embeddings, llaves privadas de widget ni secretos de autenticación. Si agregas una variable nueva, documenta únicamente el nombre en `.env.example`.
5. **Uso responsable y transparente de IA:** Puedes usar herramientas de IA para agilizar, investigar o depurar, pero **debes entender, explicar, modificar y defender cada línea de código** que entregues.
6. **Cierre estricto antes de sustentaciones:** El último commit en ambos repositorios debe hacerse **como máximo 2 horas antes** del inicio del cronograma general de sustentaciones. Cualquier commit posterior genera una penalización de **20 puntos**.

---

## 2. Manejo del tablero (`zoria-scrum`) y orden para agregar tareas

Trabajamos con **un solo tablero** (`zoria-scrum` en GitHub Projects) para los dos repositorios. Mantener tus tarjetas actualizadas es parte de tu trabajo diario.

### Qué significa cada columna y cuándo mover tu tarjeta

| Orden | Columna | Significado | Quién la mueve |
| :---: | :--- | :--- | :--- |
| **1** | **`Backlog`** | Tareas creadas y refinadas pendientes de entrar al sprint actual. | Entra aquí al crear el Issue. |
| **2** | **`Ready`** | Tareas del sprint actual que cumplen *Definition of Ready* y están listas para tomarse. | Se mueven en la Sprint Planning / Refinamiento. |
| **3** | **`In progress`** | Tareas en las que estás programando en este momento. | **Tú** la mueves aquí justo antes de crear tu rama. *(Máximo 1 o 2 tareas activas a la vez).* |
| **4** | **`In review`** | Tareas con Pull Request abierto hacia `develop` esperando revisión. | **Se mueve sola** si la automatización del Project está activa al vincular el PR con `Closes #<id>`; si no, muévela manualmente al abrir el PR. |
| **5** | **`QA / Testing`** | PR aprobado y fusionado en `develop`; pendiente validar el flujo integrado. *(Nota: el Issue sigue abierto porque GitHub solo autocierra al mergear a `main`).* | **Tú** (o el workflow de PR merged del Project) la mueves tras fusionar en `develop` para probarla. |
| **6** | **`Done`** | Cumple el 100 % de los criterios de aceptación y está probada en `develop`. | **Tú** la mueves aquí al marcar todos los checkboxes del Issue y **cierras el Issue manualmente** en GitHub. |

### 2.1 Orden correcto para crear y agregar tareas nuevas
Sigue este orden cada vez que vayas a registrar una historia, tarea técnica o bug en **`zoria-scrum`**:

1. **Identifica el origen en la ERS v0.4:** Ubica el requisito (`RF-01`..`RF-06`, `RF-08`) o regla (`RN-01`..`RN-05`) de Fase 1 (MVP) al que aporta la tarea.
2. **Elige el repositorio correcto:**
   - Endpoints, BD/Supabase, embeddings/RAG, auth, CORS, validaciones DTO → **`zoria.api`**.
   - Vistas Next.js, chat UI, avatar, panel admin, widget embebible → **`zoria.web`**.
   - *(Si una historia requiere ambos, crea un Issue en `zoria.api` y otro en `zoria.web`, dejando escrita la dependencia, ej. `Depende de zoria.api#12`).*
3. **Formato del Issue:**
   - Para historias o tareas nuevas, abre un **Issue normal** en GitHub con título claro, objetivo y criterios de aceptación.
   - Para errores detectados en local o en `QA / Testing`, usa la plantilla **`Reporte de Bug`** (`.github/ISSUE_TEMPLATE/bug_report.yml`).
4. **Completa el Issue antes de guardarlo:**
   - Título claro, descripción / historia, **criterios de aceptación en checkboxes (`- [ ]`)** y, si cruza ambos repos, el **contrato de API**.
   - Verifica que en la barra lateral quede seleccionado el proyecto **`zoria-scrum`** (en estado **`Backlog`**) y asigna las etiquetas correspondientes.
5. **Pasa de `Backlog` a `Ready` (*Definition of Ready — DoR*):**
   - Una tarjeta solo puede moverse a **`Ready`** si tiene criterios de aceptación claros, sin bloqueos abiertos y con contrato de API definido (cuando aplique).
6. **Toma la tarea (`Ready` → `In progress`):**
   - Antes de escribir código, asígnate en **`Assignees`**, mueve la tarjeta a **`In progress`** y crea tu rama desde `develop`.

### 2.2 Etiquetas recomendadas en ambos repositorios
- **Activas por defecto en GitHub:** `bug`, `enhancement`, `documentation`, `accessibility`.
- **Recomendadas para el equipo (crear en *Issues → Labels* de cada repo):** `feat`, `chore`, `refactor`, `test`, `qa`, `blocked`, `fase-1`, `fase-2`.

---

## 3. Estrategia de ramas

Ambos repositorios (`zoria.api` y `zoria.web`) manejan exactamente la misma jerarquía:

```text
main                                    ← Producción (despliegue público en Cloud). PROTEGIDA.
 └── develop                            ← Integración del equipo. PROTEGIDA.
      ├── feat/zr-<id>-<descripcion>    ← Nueva funcionalidad
      ├── fix/zr-<id>-<descripcion>     ← Corrección de bug
      ├── refactor/zr-<id>-<descripcion>← Mejora interna sin cambiar comportamiento
      ├── test/zr-<id>-<descripcion>    ← Pruebas unitarias o de integración
      ├── docs/zr-<id>-<descripcion>    ← Documentación
      └── chore/zr-<id>-<descripcion>   ← Configuración, librerías o mantenimiento
```

### Reglas de nombrado de ramas
- Usa siempre **minúsculas**, **sin tildes**, **sin espacios** (separa con guiones `-`).
- Incluye siempre el número de Issue (`<id>`).
- **Ejemplos correctos:**
  - `feat/zr-12-chat-rag-empresa`
  - `fix/zr-19-validar-dominio-widget`
  - `refactor/zr-24-servicio-embeddings`
  - `chore/zr-03-configurar-supabase`

---

## 4. Guía de commits (*Conventional Commits*)

Hacemos **commits pequeños, frecuentes y descriptivos** (un commit por cada avance lógico, no un mega-commit al final del día).

### Formato obligatorio
```text
<tipo>(<modulo>): <descripción corta en imperativo> #<id-issue>
```

### Tipos de commit permitidos

| Tipo | Cuándo usarlo | Ejemplo en `zoria.api` / `zoria.web` |
| :--- | :--- | :--- |
| **`feat`** | Nueva funcionalidad o módulo para el usuario. | `feat(rag): add tenant-scoped query endpoint with strict abstention #12` |
| **`fix`** | Corrección de un error o bug. | `fix(widget): reject initialization from unauthorized origin #19` |
| **`refactor`** | Mejora de código interno sin agregar funciones ni arreglar bugs. | `refactor(knowledge): extract pdf text chunker to service #24` |
| **`style`** | Cambios visuales/formato que no afectan la lógica (CSS, indentación, espacios). | `style(avatar): adjust idle and responding states on mobile #15` |
| **`docs`** | Cambios en documentación (`README.md`, contratos de API, comentarios). | `docs(api): document widget config and chat payload #08` |
| **`test`** | Creación o ajuste de pruebas unitarias o de integración. | `test(knowledge): add unit tests for pending vs approved retrieval #22` |
| **`chore`** | Configuración, instalación de dependencias, `.env.example`, linters. | `chore(deps): install class-validator and class-transformer #02` |
| **`perf`** | Mejora específica de rendimiento o consultas. | `perf(rag): add tenant_id filter index on vector search #30` |

### Qué NO hacer en tus commits
- ❌ `git commit -m "cambios"`
- ❌ `git commit -m "avance del dia"`
- ❌ `git commit -m "arreglado"`
- ❌ `git commit -m "final final ahora si"`

---

## 5. Flujo diario paso a paso (con comandos Git)

### Paso 1: Tomar tu tarea en el tablero
Entra a **`zoria-scrum`**, toma tu tarjeta asignada en **`Ready`** (verificando que tú estés en `Assignees`) y muévela a **`In progress`**.

### Paso 2: Actualizar `develop` y crear tu rama
Nunca crees una rama desde `main` ni desde otra rama `feat/...` sin acuerdo previo. Haz siempre esto:

```bash
# 1. Asegúrate de estar en develop
git checkout develop

# 2. Descarga lo último aprobado por el equipo
git pull origin develop

# 3. Crea y muévete a tu rama de trabajo con el ID del Issue
git checkout -b feat/zr-12-chat-rag-empresa
```

### Paso 3: Desarrollar cumpliendo estándares técnicos
- **En `zoria.api` (Nest.js + Supabase):**
  - Respeta la arquitectura obligatoria del equipo (Clean / Hexagonal / Layered): mantén separada la lógica de negocio (motor RAG, aprobación de fuentes, aislamiento multi-tenant) de los controladores y del acceso a datos.
  - Valida todas las entradas (DTOs), aplica validación contextual obligatoria de `tenant_id` en el 100 % de consultas a base de datos e índice vectorial (`RN-04`, `RNF-03`), y exige lista blanca estricta de dominios/CORS para el widget (`RN-05`).
  - Garantiza el flujo `pendiente` → `Aprobado` antes de indexar/consultar fuentes (`RN-03`) y la abstención con derivación a contacto configurado cuando no exista respaldo (`RN-01`, `RN-02`).
- **En `zoria.web` (Next.js):**
  - Diseño **responsive** (móvil y escritorio) compatible con las últimas 2 versiones estables de Chrome, Edge, Firefox y Safari (`RNF-04`).
  - Manejo claro de estados del avatar (`espera`, `procesando`, `respondiendo`), formularios administrativos (carga/aprobación de fuentes, branding, dominios permitidos) y estados `loading`, vacío, éxito y error.
  - Encapsulación CSS (`iframe` o *Shadow DOM*) en el widget embebible (`RF-08`) y consumo estricto de los endpoints acordados con `zoria.api` (`REST-01`).

### Paso 4: Guardar tus avances con commits atómicos
```bash
# Revisa qué archivos modificaste (verifica que no vaya ningún .env)
git status

# Agrega los archivos de tu cambio
git add .

# Haz commit siguiendo Conventional Commits
git commit -m "feat(chat): add input validation and message submit handler #12"
```

### Paso 5: Sincronizar con `develop` y resolver conflictos (antes de subir)
Mientras trabajabas, otros compañeros pudieron fusionar cambios en `develop`. Tráelos a tu rama para resolver cualquier conflicto localmente:

```bash
git fetch origin
git merge origin/develop
```
- **Si no hay conflictos:** continúa al Paso 6.
- **Si hay conflictos:** VS Code te marcará los archivos en conflicto. Elige el código correcto, prueba que el proyecto siga compilando sin errores y cierra el merge:
  ```bash
  git add .
  git commit -m "chore: resolve merge conflicts with develop #12"
  ```

### Paso 6: Subir tu rama a GitHub
```bash
git push -u origin feat/zr-12-chat-rag-empresa
```

---

## 6. Guía completa de Pull Requests (PR) y Code Review

### 6.1 Cómo abrir un Pull Request correctamente
1. Entra a GitHub en el repositorio correspondiente (`zoria.api` o `zoria.web`) y haz clic en el banner **`Compare & pull request`**.
2. **Verifica las ramas arriba:**
   - `base:` **`develop`** (¡NUNCA `main` para tareas diarias!)
   - `compare:` tu rama (`feat/zr-12-...`)
3. **Título del PR:** usa formato Conventional Commits (ej. `feat(rag): endpoint de consulta con aislamiento multi-tenant`).
4. **Descripción del PR:** GitHub cargará automáticamente `.github/pull_request_template.md`. Completa la plantilla y escribe obligatoriamente **`Closes #<id>`** (ej. `Closes #12`) para vincular el Issue con el PR y activar **`In review`** en `zoria-scrum`.
5. **Revisor (`Reviewers`):** en la barra lateral derecha, asigna al menos a **1 compañero** y avísale por el canal del equipo para que no se estanque la revisión.

### 6.2 Plantilla de descripción del PR (`.github/pull_request_template.md`)
```markdown
## Descripción
<!-- Qué implementaste o corregiste y por qué -->

## Issue relacionado
Closes #<numero-del-issue>

## Tipo de cambio
- [ ] Nueva funcionalidad (`feat`)
- [ ] Corrección de bug (`fix`)
- [ ] Refactorización (`refactor`)
- [ ] Pruebas (`test`)
- [ ] Documentación / Configuración (`docs` / `chore`)

## Cómo probarlo
1. Levantar el proyecto (`npm run start:dev` en API / `npm run dev` en Web).
2. Ir a la ruta/endpoint `...`
3. Ejecutar `...` y verificar que `...`

## Checklist de calidad
- [ ] El proyecto compila y corre sin errores en local.
- [ ] No expone `.env`, credenciales, tokens ni `console.log` de depuración.
- [ ] Si aplica a datos o RAG, mantiene aislamiento estricto por `tenant_id`.

## Evidencia (captura de pantalla o respuesta JSON)
<!-- Pega aquí una imagen de la interfaz o el resultado de Postman/Thunder Client -->
```

### 6.3 Si eres el Revisor (cómo hacer un buen Code Review)
Cuando un compañero te asigne un PR:
1. Abre la pestaña **`Files changed`** y lee todos los archivos modificados.
2. Verifica estos 6 puntos:
   - Cumple todos los criterios de aceptación del Issue vinculado.
   - Respeta la arquitectura del proyecto (no hay lógica de negocio en controladores ni llamadas desordenadas en componentes) y mantiene aislamiento por `tenant_id`.
   - Tiene validaciones de entrada y manejo de errores.
   - **No** expone archivos `.env`, tokens, contraseñas ni API keys.
   - **No** deja `console.log` de depuración, código comentado innecesario ni archivos basura.
   - El cambio no rompe funcionalidades existentes.
3. Haz clic en **`Review changes`** (arriba a la derecha) y elige una opción:
   - **`Approve`:** Todo está limpio y listo para integrarse.
   - **`Request changes`:** Hay errores, faltan validaciones o no cumple algún criterio. Deja comentarios específicos en las líneas exactas explicando qué ajustar.
   - **`Comment`:** Sugerencias menores o preguntas que no bloquean el merge.

### 6.4 Si te piden cambios (`Request changes`)
No cierres el PR ni crees una rama nueva. Simplemente:
```bash
# Haz las correcciones en tu misma rama local
git add .
git commit -m "fix(rag): enforce approved-only source filter per tenant #12"
git push
```
El PR se actualiza automáticamente. Responde los comentarios y vuelve a pedir revisión (ícono de recargar junto al nombre del revisor).

### 6.5 Merge a `develop`, limpieza y paso a `Done`
1. Cuando tu PR tenga el **`Approve`** de tu compañero y cero conflictos, haz clic en **`Merge pull request`** hacia `develop`.
2. Inmediatamente después, haz clic en **`Delete branch`** en GitHub para mantener limpio el repositorio.
3. En tu máquina local, vuelve a `develop`, actualiza y borra tu rama local:
   ```bash
   git checkout develop
   git pull origin develop
   git branch -d feat/zr-12-chat-rag-empresa
   ```
4. En **`zoria-scrum`**, verifica que la tarjeta pase a **`QA / Testing`** y prueba la funcionalidad integrada (conectando `zoria.web` con `zoria.api` y Supabase).
5. Cuando verifiques que cumple todos los criterios de aceptación, marca los checkboxes del Issue, mueve la tarjeta a **`Done`** y **cierra el Issue manualmente** (recuerda que GitHub no lo autocierra al fusionar en `develop`).

### 6.6 Paso de `develop` a `main` (Release / Fin de Sprint)
Cuando las funcionalidades del sprint o bloque estén completas y validadas en **`Done`** sobre `develop`:
1. Un responsable del equipo abre un PR con `base: main` ← `compare: develop` (título `chore(release): merge develop into main` o `release: sprint X`).
2. Se revisa, se aprueba por al menos 1 compañero y se fusiona en `main` para despliegue a producción. *(Nunca borrar la rama `develop` al hacer este merge).*

---

## 7. Coordinación Backend (`zoria.api`) ↔ Frontend (`zoria.web`)

Para avanzar en paralelo sin bloquear al otro frente:
1. **Contrato de API primero:** Antes de programar una funcionalidad que toque ambos repos, acuerden y dejen escrito en los comentarios del Issue (o en su plantilla):
   - Método HTTP y ruta (ej. `POST /api/chat/query` o `POST /api/knowledge/:id/approve`)
   - JSON de entrada (`body` / `params` / `query`) y headers requeridos (`Authorization`, `Origin`, `tenant_id` si aplica)
   - JSON de respuesta exitosa (`200`/`201`) y errores (`400`/`401`/`403`/`404`/`409`)
2. **Trabajo en paralelo:** Frontend avanza construyendo la UI y validaciones con datos *mock* mientras Backend construye el endpoint y la lógica en Supabase.
3. **Integración inmediata:** Apenas el PR de Backend se fusiona en `develop`, Frontend conecta el endpoint real y validan juntos el flujo completo en `QA / Testing`.

---

## 8. Reporte y corrección de bugs

Si encuentras un error probando en local o en `QA / Testing`:
1. Crea un **Issue** en el repositorio donde ocurre el fallo (`zoria.api` o `zoria.web`) usando la plantilla **`Reporte de Bug`** (`.github/ISSUE_TEMPLATE/bug_report.yml`) y la etiqueta **`bug`**.
   - Verifica que quede agregado a **`zoria-scrum`** (en `Backlog` o `Ready` según prioridad).
2. Incluye: **pasos para reproducirlo**, **comportamiento esperado**, **comportamiento actual**, captura o log del error y requisito relacionado.
3. Para corregirlo, sigue el flujo normal creando una rama `fix/zr-<id>-<descripcion>` desde `develop` y abriendo su PR con `Closes #<id>`.

---

## 9. Comandos Git útiles para el día a día

```bash
# Ver en qué rama estás y qué archivos cambiaste
git status

# Guardar cambios sin terminar temporalmente para cambiar de rama
git stash
git stash pop   # Para recuperarlos después

# Ver los últimos 5 commits de forma compacta
git log --oneline -n 5

# Corregir el mensaje de tu último commit (antes de hacer push)
git commit --amend -m "feat(modulo): mensaje corregido #12"

# Descartar cambios locales en un archivo específico (¡cuidado, no se recupera!)
git checkout -- ruta/del/archivo.ts
```

---

## 10. Checklist obligatorio antes de abrir un PR

- [ ] Mi tarjeta está en `In progress` y asignada a mí en `zoria-scrum`.
- [ ] Mi rama salió de `develop` actualizado y el PR apunta a **`develop`**.
- [ ] El proyecto compila y corre sin errores en local (`npm run start:dev` / `npm run dev`).
- [ ] Incluí **`Closes #<id>`** en la descripción del PR.
- [ ] Mis commits siguen *Conventional Commits* y tienen mi autoría.
- [ ] No subí archivos `.env`, credenciales, `console.log` innecesarios ni código muerto.
- [ ] Asigné al menos a **1 compañero** en `Reviewers`.
- [ ] Entiendo al 100 % el código que estoy subiendo y puedo explicarlo en sustentación.
