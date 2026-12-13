# Evaluación general de la aplicación — 13/12/2026

> Evaluación de solo lectura (sin cambios de código). Origen: sesión Claude Code del 13/12/2026.
> Marcas: **[V]** verificado en código · **[I]** inferencia no confirmada.

## Veredicto

Como producto, sólido y amplio (ficha clínica, recetas QR, portal paciente, waitlist, 17 workflows n8n, pagos, ops-console). Como **sistema multi-tenant con datos clínicos, no está listo para producción**: el aislamiento entre clínicas a nivel de base de datos (RLS) no funciona y existen vías de acceso cruzado.

## Estado verificado

- `npx tsc --noEmit` (dashboard): **0 errores** [V, ejecutado].
- Tests unitarios (según `dashboard/test-output.txt`, no re-ejecutado): 369 pasan, 30 skipped, 0 fallos. La suite RLS (`lib/__tests__/rls-multi-tenant.test.ts`) está completa en skip.
- Sin secretos hardcodeados en código versionado (búsqueda por patrones). n8n usa `$env` / `$credentials`.

## Hallazgos priorizados

### Crítico

1. **RLS es un no-op** [V]
   - `lib/rls.ts:33` ejecuta `set_tenant_context` (que usa `set_config(..., true)`, transaction-local) con `db.execute` **fuera de transacción** → el valor se pierde al instante. Con PgBouncer en modo transacción, peor.
   - Errores tragados con `console.warn`.
   - Políticas fail-open si el setting no está definido (`0027_rls_tenant_isolation.sql:41`).
   - `FORCE ROW LEVEL SECURITY` comentado (`0027:165-166`) y la app conecta como owner de las tablas → políticas ignoradas.
   - RLS habilitado en ~21 tablas (migraciones 0027, 0051, 0060).
   - Consecuencia: el aislamiento depende solo de filtros manuales `tenantId` en cada query.
2. **Admin sin chequeo de tenant** [V código, I alcance]
   - `lib/api-auth.ts:60` — `verifyPacienteAccess` retorna inmediatamente si `rol === 'admin'`. Probable acceso cross-tenant a pacientes conociendo el ID. Falta confirmar qué rutas dependen solo de esto.
3. **PORTAL_BYPASS** [V código, I prod]
   - `app/api/portal/auth/test/route.ts:21-24` crea sesión de portal sin auth; `app/api/portal/auth/status/route.ts:14-27` lista nombres/teléfonos de 20 pacientes sin auth.
   - Se activa con `PORTAL_BYPASS=true` **o** `NODE_ENV !== 'production'`.
   - Commit `08d3e68` pone default `false` en Dockerfile, pero la env de Dokploy lo sobrescribe. **Valor en prod no verificado.** Ver `portal-bypass-professional-review.md`.

### Alto

4. **`x-internal-key` comparado con `!==`** en 10+ rutas `app/api/internal/*` (tenants, impersonate, impersonate/direct, impersonate/revoke, pagos/reprocesar, suscripciones-vencidas, enviar-mensaje, drill-recordatorio, dominios/verificar, scores/actualizar, ocupacion/calcular). Solo `internal/migrar` usa `timingSafeEqual`. Reutilizar `lib/verify-webhook-secret.ts`.
5. **Firma MercadoPago** [V código, I comportamiento] — `app/api/pagos/webhook/route.ts:34` firma `ts.{data.id}`; el manifest documentado por MP es `id:…;request-id:…;ts:…;`. Probar con notificación real antes de cobrar en producción. Idempotencia en memoria (se pierde al reiniciar, no compartida entre réplicas).
6. **`cookies.txt` en historial git** — ya ignorado, pero nunca purgado.

### Medio

7. **Migraciones desincronizadas** — 63 `.sql` (0000-0062) vs 45 entradas en `meta/_journal.json` (último `0058`). Coincide con incidentes previos de columnas sin migración (`recetas.tipo`).
8. **Capas mezcladas** — ~106 de 210 rutas importan `@/lib/db` directo. `app/dashboard/pacientes/[id]/paciente-detalle-client.tsx` tiene 2.983 líneas.
9. **CSP con `unsafe-inline`** en scripts (`proxy.ts:205,209`).
10. **Proxy solo verifica presencia de cookie**; rate limiting en memoria por proceso.

### Bajo

- `dashboard/Dockerfile.new` y `Dockerfile.tmp` versionados; basura en raíz (txt, logs, repomix).
- Sin e2e en CI (`.github/workflows/ci.yml`); sin tests a nivel de ruta.
- WF-13 envía `N8N_WEBHOOK_SECRET` como `x-internal-key` pero la ruta espera `INTERNAL_API_KEY`/`NOVEDADES_INTERNAL_KEY` [I].
- `AGENTS.md` desactualizado: dice gemma3 (WF-01 usa `mistral`) y "0 críticos/0 altos" (contradicho por `informe-hardening-2026-11-07.md` y esta evaluación).

## Fortalezas

- TypeScript `strict`, 2 `@ts-ignore`, suite unitaria verde.
- `apiHandler` con manejo de errores uniforme, sin filtrar detalle en prod.
- Webhooks Twilio (firma obligatoria en prod) y Chatwoot (HMAC + `timingSafeEqual`) bien protegidos.
- `/api/deploy/dokploy` con `timingSafeEqual`.
- Documentación de seguridad honesta (ADR RLS, informe de hardening).

## Plan de remediación RLS (estimado 2-4 días, en 3-4 entregas)

1. **Migración** (~½ día): políticas fail-closed cuando no hay tenant; `FORCE ROW LEVEL SECURITY`; rol de aplicación no-owner; revisar cobertura de todas las tablas con `tenantId` (~22).
2. **Contexto por request** (grueso): `AsyncLocalStorage` + wrapper del `db` que ejecute cada operación en transacción con `SET LOCAL app.current_tenant_id` (requerido por PgBouncer transaction mode). Evitar mantener transacciones abiertas durante llamadas a Ollama/Twilio (agotamiento del pool).
3. **Caminos cross-tenant legítimos**: crons internos, webhooks (Twilio/Chatwoot/MP), portal paciente, ops-console y **n8n (consulta PG directo)** → rol con `BYPASSRLS` o tenant explícito.
4. **Tests reales**: Postgres de prueba; reactivar `rls-multi-tenant.test.ts` probando que tenant A no ve datos de B.
5. **Producción (requiere autorización del usuario)**: crear rol, cambiar `DATABASE_URL` en Dokploy, actualizar credenciales n8n.

### Quick wins previos (1-2 h)

- Agregar chequeo de tenant al bypass de admin en `verifyPacienteAccess`.
- Reemplazar `!==` por comparación timing-safe en todas las rutas `internal/*`.
- Confirmar `PORTAL_BYPASS=false` en Dokploy (acción del usuario).

## Próximo paso pendiente

Esperando decisión del usuario: empezar por los quick wins y luego RLS.
