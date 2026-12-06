# Security Audit Multifase (inspirado en cloudflare/security-audit-skill)

Aplicable por `@roma` (o antes de cada release) en proyectos nuevos o existentes.

## Fase 1: Reconocimiento de Superficie
- Inventariar endpoints/rutas públicas y protegidas, middlewares de auth/RBAC, entradas de usuario, consultas a BD y manejo de secretos (`.env`, tokens).

## Fase 2: Búsqueda Guiada por Vectores
- **Control de acceso (RBAC/IDOR):** verificar que cada endpoint valide rol/propiedad en backend (`401`/`403`), nunca solo en frontend.
- **Inyección y validación:** comprobar queries parametrizadas (`?` / `$1`), cero concatenación de input de usuario en SQL/comandos, validación estricta en frontera.
- **Exposición de datos:** confirmar que `password_hash`, secretos, stack traces o tokens no salgan en respuestas ni logs.
- **Integridad de negocio:** verificar transacciones atómicas, inmutabilidad donde aplique y aritmética segura sin flotantes en dinero.

## Fase 3: Verificación Independiente (Cero Falsos Positivos)
- Para cada hallazgo candidato, intentar refutarlo leyendo la ruta completa `Route -> Service -> Repo` o guard real.
- Reportar únicamente hallazgos reproducibles con archivo, línea, impacto y remediación concreta.
