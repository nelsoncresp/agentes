# HOT CONTEXT (Límite estricto: 60 líneas)

## Estado Actual
- Implementación completa F1-F7 (9 módulos) localizada a **pesos colombianos (COP enteros, `*_cop`)** con `CopPipe` (`$ 25.000`) y UIX mejorada (POS en Ventas, KPIs, tags semánticos).
- Todos los componentes Angular separados en `.component.ts`, `.component.html` y `.component.css` (regla en `rules/angular.md`).
- Pendiente ejecución SQL, `npm test` y `ng build` por el usuario (Regla -1).

## Contexto del Proyecto
- Software interno de restaurante en Colombia: dinero en pesos COP enteros (`BIGINT`) y cantidades físicas en miligramos enteros (`BIGINT`).
- Roles: `admin` (total), `contador` (contabilidad/caja/reportes/auditoría + lectura inventario), `asistente` (compras/inventario/ventas sin aprobar cierres ni borrar).
- Flujo conectado: Compras -> Inventario ENTRADA + Caja EGRESO; Ventas POS -> Inventario SALIDA (si hay receta) + Caja INGRESO; CierreCaja exige `ingresos_cop = egresos_cop + saldo_final_cop`; Contabilidad agrega `asiento_ajuste` inmutable.

## Mapa de Archivos Clave
- `DOMAIN.md` / `DESIGN.md` / `WORKFLOW_STATE.md`: reglas, specs F1-F7 y estado.
- `rules/angular.md`: exige `.ts` + `.html` + `.css` separados (cero inline).
- `backend/db/schema.sql`, `migrations_f4_f7.sql` y `migrate_centavos_a_cop.sql`: DDL MySQL 8.0 en `*_cop`.
- `frontend/src/app/shared/pipes/cop.pipe.ts` y `frontend/src/styles.css`: formato `$ COP` y sistema visual compartido.

## Trampas Conocidas (Gotchas)
- Si ya tenías la tabla `venta` creada con `total_centavos`, ejecuta `backend/db/migrate_centavos_a_cop.sql` antes de `migrations_f4_f7.sql` y `npm run seed`.
- `backend/.env` obligatorio (`JWT_SECRET`, `DATABASE_URL`, `PORT`).
