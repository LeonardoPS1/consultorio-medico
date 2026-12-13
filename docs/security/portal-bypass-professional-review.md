# Reseña Profesional: Flag PORTAL_BYPASS en Producción

## Fecha
08/2026

## Contexto
Flag PORTAL_BYPASS=true encontrado activo en entorno de producción (med.aicorebots.com). Habilita acceso sin autenticación a:
- GET /api/portal/auth/status - lista de pacientes de prueba
- POST /api/portal/auth/test - creación de sesión de prueba sin magic link

## Evaluación de Seguridad

| Categoría | Nivel | Justificación |
|-----------|-------|---------------|
| Severidad | **Alta** | Exposición de datos de pacientes sin autenticación en producción |
| Contexto | Feature testing | Flag gedacht für Entwicklung, quedó activado por descuido |
| Impacto | Violación datos | Cualquier persona puede acceder listado de pacientes |
| Cumplimiento | Riesgo Ley 19.628 | Datos personales expuestos sin base legal |

## Recomendaciones Ejecutadas / Pendientes

### 1. Desactivar en producción
**Estado:** PENDIENTE - Requiere cambiar PORTAL_BYPASS=true a PORTAL_BYPASS=false en configuración Dokploy  
**Razón técnica:** El API de Dokploy para saveEnvironment retorna errores 415/400 con formatos probados.  
**Acción necesaria:** Cambiar variable de entorno en aplicación mXMBzCcEVX53z-UtKsm8O o mediante UI de Dokploy.  
**Impacto esperado:** Los endpoints /api/portal/auth/status y /api/portal/auth/test requerirán cookie de sesión válida posterior al cambio.

### 2. Mecanismo de feature flag adecuado
**Estado:** SIN EJECUTAR  
**Recomendación:** Si se necesita para debugging futuro, usar flags por entorno (NEXT_PUBLIC_ENV=production) en lugar de flag global.  
**Mejor práctica:** Flags con path de rollout controlado, no un solo flag global que afecta producción.

### 3. Auditar consumidores
**Estado:** ✅ COMPLETADO  
**Archivos consumidores identificados:**
- dashboard/app/portal/(public)/page.tsx:130 - etch('/api/portal/auth/status')
- dashboard/app/portal/(public)/page.tsx:148 - etch('/api/portal/auth/test', {...}) en handleTestAccess

**Impacto al desactivar:** La página de login del portal dejará de mostrar el estado automático y el botón de "acceso de prueba". Se deberá implementar alternativa si esa funcionalidad es necesaria.

### 4. Endpoint interno con auth
**Estado:** SIN EJECUTAR  
**Recomendación:** Si la funcionalidad es necesaria, crear /api/internal/portal/status y /api/internal/portal/test con validación x-internal-key + RLS 	enantId.  
**Beneficio:** Mantiene funcionalidad de debugging sin exponer datos en endpoints públicos.

### 5. Documentar como conocimiento organizacional
**Estado:** PENDIENTE - Agregar a AGENTS.md o docs/security/

## Decisión Final
**Recomendación:** Desactivar PORTAL_BYPASS=true en producción inmediatamente. Si se requiere funcionalidad de acceso de prueba, diseñar endpoints internos con autenticación adecuada en lugar de flag global.

---
*Reseña generada como parte del ciclo de hardening security Nov 2026. Ver también: informe-hardening-2026-11-07.md, adr-rls-isolation.md.*
