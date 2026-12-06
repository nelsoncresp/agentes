# SQL (actívala solo si la BD es relacional: SQLite, PostgreSQL, MySQL, SQL Server)

## Tipos
- Dinero siempre en enteros exactos de pesos colombianos (COP, `BIGINT`). Gramos en miligramos enteros (`BIGINT`). Cero flotantes para valores físicos o monetarios.
- Nunca usar `FLOAT`/`DOUBLE` en columnas de dinero o medidas.

## Consultas
- CTEs (`WITH ... AS`) en lugar de subconsultas anidadas.
- Alias explícitos en todos los `JOIN` y en tablas del `FROM`.
- Prohibido `SELECT *`: lista siempre las columnas.

## Integridad
- Todo movimiento de inventario es inmutable: jamás `UPDATE` de saldo sin insertar su `MovimientoKardex`.
