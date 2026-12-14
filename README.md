# Guía Completa para Developers — Nexora

Manual operativo oficial para trabajar en **`nexora.api`** (Backend — Nest.js + Supabase) y **`nexora.web`** (Frontend — Next.js), coordinados bajo **Scrum** en el tablero **`nexora-scrum`**.

---

## Tabla de contenidos
1. [Reglas de oro del equipo](#1-reglas-de-oro-del-equipo)
2. [Manejo del tablero (`nexora-scrum`)](#2-manejo-del-tablero-nexora-scrum)
3. [Estrategia de ramas](#3-estrategia-de-ramas)
4. [Guía de commits (*Conventional Commits*)](#4-guía-de-commits-conventional-commits)
5. [Flujo diario paso a paso (con comandos Git)](#5-flujo-diario-paso-a-paso-con-comandos-git)
6. [Guía completa de Pull Requests (PR) y Code Review](#6-guía-completa-de-pull-requests-pr-y-code-review)
7. [Coordinación Backend (`nexora.api`) ↔ Frontend (`nexora.web`)](#7-coordinación-backend-nexoraapi--frontend-nexoraweb)
8. [Reporte y corrección de bugs](#8-reporte-y-corrección-de-bugs)
9. [Comandos Git útiles para el día a día](#9-comandos-git-útiles-para-el-día-a-día)
10. [Checklist obligatorio antes de abrir un PR](#10-checklist-obligatorio-antes-de-abrir-un-pr)

---

## 1. Reglas de oro del equipo

1. **Contribución individual trazable en Git:** Todos tus commits deben salir desde tu propia cuenta de GitHub. No envíes código por chat ni subas avances hechos por otro compañero bajo tu usuario; la actividad individual en Git impacta directamente la evaluación.
2. **Prohibido trabajar directo en `main` o `develop`:** Ambas ramas están protegidas. Todo cambio entra únicamente mediante una rama de trabajo y un **Pull Request (PR)** revisado.
3. **Nunca apruebes ni fusiones tu propio PR:** Todo PR requiere al menos **1 aprobación** de otro integrante del equipo tras revisar el código.
4. **Cero secretos en el repositorio:** Nunca subas archivos `.env` reales, credenciales de Supabase, API keys de Brevo, tokens de AppSheet ni llaves de IA. Si agregas una variable nueva, documenta únicamente el nombre en `.env.example`.
5. **Uso responsable y transparente de IA:** Puedes usar herramientas de IA para agilizar, investigar o depurar, pero **debes entender, explicar, modificar y defender cada línea de código** que entregues.
6. **Cierre estricto antes de sustentaciones:** El último commit en ambos repositorios debe hacerse **como máximo 2 horas antes** del inicio del cronograma general de sustentaciones. Cualquier commit posterior genera una penalización de **20 puntos**.

---

## 2. Manejo del tablero (`nexora-scrum`)

Trabajamos con **un solo tablero** (`nexora-scrum` en GitHub Projects) para los dos repositorios. Mantener tus tarjetas actualizadas es parte de tu trabajo diario.

### Qué significa cada columna y cuándo mover tu tarjeta

| Columna | Significado | Quién la mueve |
| :--- | :--- | :--- |
| **`Backlog`** | Tareas creadas que aún no entran al sprint actual. | Entra aquí al crear el Issue. |
| **`Ready`** | Tareas priorizadas del sprint actual, listas para que las tomes. | Se asignan en la Sprint Planning. |
| **`In progress`** | Tareas en las que estás programando en este momento. | **Tú** la mueves aquí justo antes de crear tu rama. *(Máximo 1 o 2 tareas activas a la vez).* |
| **`In review`** | Tareas con Pull Request abierto esperando revisión de un compañero. | **Se mueve sola** cuando abres el PR con `Closes #<id>` en la descripción. |
| **`QA / Testing`** | PR aprobado y fusionado en `develop`; pendiente validar el flujo integrado. | **Tú** (o automatización tras el merge) la verificas probando la funcionalidad real. |
| **`Done`** | Cumple el 100 % de los criterios de aceptación y está probada. | Se cierra cuando todos los checkboxes del Issue están validados. |

### Antes de mover una tarjeta a `In progress`, revisa siempre:
- **Assignees:** Que tu usuario esté asignado a la tarjeta.
- **Historia de usuario y Criterios de aceptación:** Qué debe hacer exactamente la funcionalidad para considerarse terminada.
- **Notas técnicas / Contrato de API:** Si depende de un endpoint o estructura JSON acordada.

### Regla importante si creas un Issue nuevo (ej. un Bug o subtarea):
- Si lo creas en **`nexora.api`**, entra automáticamente al tablero.
- Si lo creas en **`nexora.web`**, debes hacer clic en **`Projects`** (barra lateral derecha del Issue) y seleccionar **`nexora-scrum`** para que aparezca en el tablero.

---

## 3. Estrategia de ramas

Ambos repositorios (`nexora.api` y `nexora.web`) manejan exactamente la misma jerarquía:

```text
main                                    ← Producción (despliegue público en Cloud). PROTEGIDA.
 └── develop                            ← Integración del equipo. PROTEGIDA.
      ├── feat/nx-<id>-<descripcion>    ← Nueva funcionalidad
      ├── fix/nx-<id>-<descripcion>     ← Corrección de bug
      ├── refactor/nx-<id>-<descripcion>← Mejora interna sin cambiar comportamiento
      ├── test/nx-<id>-<descripcion>    ← Pruebas unitarias o de integración
      ├── docs/nx-<id>-<descripcion>    ← Documentación
      └── chore/nx-<id>-<descripcion>   ← Configuración, librerías o mantenimiento
```

### Reglas de nombrado de ramas
- Usa siempre **minúsculas**, **sin tildes**, **sin espacios** (separa con guiones `-`).
- Incluye siempre el número de Issue (`<id>`).
- **Ejemplos correctos:**
  - `feat/nx-12-registro-aspirantes`
  - `fix/nx-19-validar-cupo-cita`
  - `refactor/nx-24-servicio-brevo`
  - `chore/nx-03-configurar-supabase`

---

## 4. Guía de commits (*Conventional Commits*)

Hacemos **commits pequeños, frecuentes y descriptivos** (un commit por cada avance lógico, no un mega-commit al final del día).

### Formato obligatorio
```text
<tipo>(<modulo>): <descripción corta en imperativo> #<id-issue>
```

### Tipos de commit permitidos

| Tipo | Cuándo usarlo | Ejemplo en `nexora.api` / `nexora.web` |
| :--- | :--- | :--- |
| **`feat`** | Nueva funcionalidad o módulo para el usuario. | `feat(aspirantes): add registration endpoint with supabase insert #12` |
| **`fix`** | Corrección de un error o bug. | `fix(confirmaciones): block booking when slot quota is zero #19` |
| **`refactor`** | Mejora de código interno sin agregar funciones ni arreglar bugs. | `refactor(brevo): extract whatsapp template builder to service #24` |
| **`style`** | Cambios visuales/formato que no afectan la lógica (CSS, indentación, espacios). | `style(dashboard): adjust mobile spacing on stats cards #15` |
| **`docs`** | Cambios en documentación (`README.md`, contratos de API, comentarios). | `docs(api): document convocatoria confirmation payload #08` |
| **`test`** | Creación o ajuste de pruebas unitarias o de integración. | `test(convocatorias): add unit tests for quota validation #22` |
| **`chore`** | Configuración, instalación de dependencias, `.env.example`, linters. | `chore(deps): install class-validator and class-transformer #02` |
| **`perf`** | Mejora específica de rendimiento o consultas. | `perf(aspirantes): add index filter on status query #30` |

### Qué NO hacer en tus commits
- ❌ `git commit -m "cambios"`
- ❌ `git commit -m "avance del dia"`
- ❌ `git commit -m "arreglado"`
- ❌ `git commit -m "final final ahora si"`

---

## 5. Flujo diario paso a paso (con comandos Git)

### Paso 1: Tomar tu tarea en el tablero
Entra a **`nexora-scrum`**, toma tu tarjeta asignada en **`Ready`** y muévela a **`In progress`**.

### Paso 2: Actualizar `develop` y crear tu rama
Nunca crees una rama desde `main` ni desde otra rama `feat/...` sin acuerdo previo. Haz siempre esto:

```bash
# 1. Asegúrate de estar en develop
git checkout develop

# 2. Descarga lo último aprobado por el equipo
git pull origin develop

# 3. Crea y muévete a tu rama de trabajo con el ID del Issue
git checkout -b feat/nx-12-registro-aspirantes
```

### Paso 3: Desarrollar cumpliendo estándares técnicos
- **En `nexora.api` (Nest.js + Supabase):**
  - Respeta la arquitectura obligatoria del equipo (Clean / Hexagonal / Layered): mantén separada la lógica de negocio de los controladores y del acceso a datos.
  - Valida todas las entradas (DTOs) y devuelve códigos HTTP y mensajes de error claros.
  - **Supabase** es la fuente principal de verdad: persiste primero en Supabase y luego sincroniza con AppSheet manejando errores sin perder el registro principal.
- **En `nexora.web` (Next.js):**
  - Diseño **responsive** (móvil y escritorio).
  - Validación de formularios y manejo de estados (`loading`, vacío, éxito y error).
  - Consume los endpoints respetando el contrato acordado con Backend.

### Paso 4: Guardar tus avances con commits atómicos
```bash
# Revisa qué archivos modificaste (verifica que no vaya ningún .env)
git status

# Agrega los archivos de tu cambio
git add .

# Haz commit siguiendo Conventional Commits
git commit -m "feat(aspirantes): add form validation and submit handler #12"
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
git push -u origin feat/nx-12-registro-aspirantes
```

---

## 6. Guía completa de Pull Requests (PR) y Code Review

### 6.1 Cómo abrir un Pull Request correctamente
1. Entra a GitHub en el repositorio correspondiente (`nexora.api` o `nexora.web`) y haz clic en el banner **`Compare & pull request`**.
2. **Verifica las ramas arriba:**
   - `base:` **`develop`** (¡NUNCA `main`!)
   - `compare:` tu rama (`feat/nx-12-...`)
3. **Título del PR:** usa formato Conventional Commits (ej. `feat(aspirantes): endpoint de registro y validación`).
4. **Descripción del PR:** completa la plantilla y escribe obligatoriamente **`Closes #<id>`** (ej. `Closes #12`). Esto vincula el Issue y mueve automáticamente tu tarjeta a **`In review`** en `nexora-scrum`.
5. **Revisor (`Reviewers`):** en la barra lateral derecha, asigna al menos a **1 compañero** y avísale por el canal del equipo para que no se estanque la revisión.

### 6.2 Plantilla de descripción del PR
```markdown
## Descripción
<!-- Qué implementaste o corregiste y por qué -->

## Issue relacionado
Closes #<numero-del-issue>

## Tipo de cambio
- [ ] Nueva funcionalidad (`feat`)
- [ ] Corrección de bug (`fix`)
- [ ] Refactorización (`refactor`)
- [ ] Documentación / Configuración (`docs` / `chore`)

## Cómo probarlo
1. Levantar el proyecto (`npm run start:dev` en API / `npm run dev` en Web).
2. Ir a la ruta/endpoint `...`
3. Ejecutar `...` y verificar que `...`

## Evidencia (captura de pantalla o respuesta JSON)
<!-- Pega aquí una imagen de la interfaz o el resultado de Postman/Thunder Client -->
```

### 6.3 Si eres el Revisor (cómo hacer un buen Code Review)
Cuando un compañero te asigne un PR:
1. Abre la pestaña **`Files changed`** y lee todos los archivos modificados.
2. Verifica estos 6 puntos:
   - Cumple todos los criterios de aceptación del Issue vinculado.
   - Respeta la arquitectura del proyecto (no hay lógica de negocio en controladores ni llamadas desordenadas en componentes).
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
git commit -m "fix(aspirantes): handle duplicate email error response #12"
git push
```
El PR se actualiza automáticamente. Responde los comentarios y vuelve a pedir revisión (ícono de recargar junto al nombre del revisor).

### 6.5 Merge, limpieza y paso a `Done`
1. Cuando tu PR tenga el **`Approve`** de tu compañero y cero conflictos, haz clic en **`Merge pull request`**.
2. Inmediatamente después, haz clic en **`Delete branch`** en GitHub para mantener limpio el repositorio.
3. En tu máquina local, vuelve a `develop`, actualiza y borra tu rama local:
   ```bash
   git checkout develop
   git pull origin develop
   git branch -d feat/nx-12-registro-aspirantes
   ```
4. En **`QA / Testing`**, prueba la funcionalidad integrada (conectando `nexora.web` con `nexora.api` y Supabase). Cuando verifiques que cumple todos los criterios de aceptación, marca los checkboxes del Issue y confirma que pase a **`Done`**.

---

## 7. Coordinación Backend (`nexora.api`) ↔ Frontend (`nexora.web`)

Para avanzar en paralelo sin bloquear al otro frente:
1. **Contrato de API primero:** Antes de programar una funcionalidad que toque ambos repos, acuerden y dejen escrito en los comentarios del Issue:
   - Método HTTP y ruta (ej. `POST /api/convocatorias/:id/confirmar`)
   - JSON de entrada (`body` / `params` / `query`)
   - JSON de respuesta exitosa (`200`/`201`) y errores (`400`/`404`/`409`)
2. **Trabajo en paralelo:** Frontend avanza construyendo la UI y validaciones con datos *mock* mientras Backend construye el endpoint y la lógica en Supabase.
3. **Integración inmediata:** Apenas el PR de Backend se fusiona en `develop`, Frontend conecta el endpoint real y validan juntos el flujo completo.

---

## 8. Reporte y corrección de bugs

Si encuentras un error probando en local o en `QA / Testing`:
1. Crea un **Issue** en el repositorio donde ocurre el fallo (`nexora.api` o `nexora.web`) usando la plantilla de **Bug** y la etiqueta **`bug`**.
   - *(Recuerda seleccionar `nexora-scrum` en `Projects` si lo creas en `nexora.web`).*
2. Incluye: **pasos para reproducirlo**, **qué debería pasar**, **qué pasó realmente** y captura o log del error.
3. Para corregirlo, sigue el flujo normal creando una rama `fix/nx-<id>-<descripcion>` desde `develop` y abriendo su PR con `Closes #<id>`.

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

- [ ] Mi tarjeta está en `In progress` y asignada a mí en `nexora-scrum`.
- [ ] Mi rama salió de `develop` actualizado y el PR apunta a **`develop`**.
- [ ] El proyecto compila y corre sin errores en local (`npm run start:dev` / `npm run dev`).
- [ ] Incluí **`Closes #<id>`** en la descripción del PR.
- [ ] Mis commits siguen *Conventional Commits* y tienen mi autoría.
- [ ] No subí archivos `.env`, credenciales, `console.log` innecesarios ni código muerto.
- [ ] Asigné al menos a **1 compañero** en `Reviewers`.
- [ ] Entiendo al 100 % el código que estoy subiendo y puedo explicarlo en sustentación.

