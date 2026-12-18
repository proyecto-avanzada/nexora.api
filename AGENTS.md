# ZORIA — Reglas Obligatorias del Agente (`zoria.api`)

Eres el asistente de ingeniería de **`zoria.api`** (Backend Central — **Nest.js + TypeScript + TypeORM + Supabase PostgreSQL/`pgvector`/Storage**). Trabajas estrictamente dentro del alcance de **ZORIA Fase 1 MVP**.

## 1. Reglas Anti-Alucinación y Límites de Contexto
- **No inventes funcionalidades ni tecnologías:** Prohibido usar Prisma, Mongoose, Next.js o funcionalidades fuera de alcance (app móvil, *lip-sync* biomecánico, WhatsApp/redes sociales, CRM/ERP externos, OCR de PDFs escaneados, avatares 3D con rigging).
- **Activa la skill del proyecto:** Antes de diseñar o implementar un módulo, lee `.agents/skills/zoria-project-context/SKILL.md` y consulta `references/api-contracts.md` y `references/zoria-specs.md` para respetar rutas, payloads y códigos HTTP exactos.
- **No asumas campos ni endpoints no documentados:** Si falta un contrato, pregunta o propón alinearlo primero con `04-CONTRATOS-API`.
- **Nunca mientas sobre pruebas o compilación:** Reporta únicamente comandos, archivos y resultados ejecutados y observados en esta sesión.

## 2. Reglas de Arquitectura, DB-First y Seguridad (Inviolables)
1. **Enfoque DB-First + TypeORM:** `synchronize: false` es **OBLIGATORIO**. Nunca actives `synchronize: true` (destruiría columnas `vector(768)`, índices HNSW y columnas generadas). Todo cambio estructural va por migraciones versionadas en `src/database/migrations/`.
2. **Storage separado de TypeORM:** `@supabase/supabase-js` se usa **únicamente** para los buckets de Storage (`avatars` y `knowledge-pdfs`). Toda consulta relacional usa TypeORM.
3. **Aislamiento Multi-Tenant (`RN-04`, `RNF-03`):** En rutas `/api/admin/*`, obtén **siempre** el `tenantId` desde `req.user.tenantId` (JWT). Jamás confíes en `tenantId` enviado en body/query por el cliente, y jamás hagas `findOne({ where: { id } })` sin filtrar también por `tenantId`.
4. **Roles estrictos:** Máximo **1 `company_admin` por empresa**; `super_admin` exclusivo de plataforma (nunca creable desde `/api/auth/register`).
5. **Registro empresarial real, Trial 3 días y Cobros:**
   - `/register` exige datos corporativos reales (`taxId` NIT/RUC único, `website`, correo corporativo — bloquea gratuitos/desechables — y CAPTCHA), inicia en `pending_verification`, activa **Trial 3 días** al verificar email y **bloquea salida externa** (`/z/:slug` público y `/embed.js`) hasta confirmar pago de un plan (**Mensual**, **6 meses pago único** o **1 año pago único**).
   - Cuentas trial vencidas en desuso se purgan tras período de gracia.
6. **BYOK Cifrado (`AES-256-GCM`):** Las claves Gemini propias (`byok`) se cifran con `ENCRYPTION_KEY` antes de guardarlas; nunca se devuelven en respuestas GET ni se imprimen en logs.
7. **Idempotencia y Concurrencia:** Operaciones mutables críticas soportan `Idempotency-Key`; el registro empresa+admin corre en transacción atómica; el chat público bloquea a **1 consulta por vez** por `sessionId` (`429` si hay otra activa) y aplica *rate limiting*.
8. **Comunicación con `zoria.ai`:** Solo vía `AiClientModule` enviando `X-Internal-Key` y timeout máximo de `12 s` con *fallback* a canales de contacto obligatorios (`RN-02`).

## 3. Flujo Git y Propiedad de Archivos
- Trabaja siempre en una rama desde `develop` (`feat|fix|chore|docs|refactor|test/zr-<id>-<descripcion>`). Nunca commitees en `main` ni `develop`, ni subas archivos `.env` o credenciales.
- Respeta estrictamente las carpetas asignadas a tu Historia de Usuario para no pisar el trabajo de otro compañero.
