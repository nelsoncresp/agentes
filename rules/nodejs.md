# Node.js (actívala solo si el backend es Node)

## Estructura
- Módulos de dominio (ej: `modules/inventario/`), no carpetas técnicas sueltas (`utils/`, `helpers/`, `services/` globales).
- Cada módulo expone rutas, servicios y repos propios.

## Flujo
- Orden estricto: `Route -> Service -> Repo`.
- El route solo parsea y responde; la service contiene la lógica; el repo habla con la BD.

## Datos
- Cero consultas SQL en controladores o rutas: SQL vive únicamente en el repo.
- Valida y sanea todos los payloads en la entrada (zod/joi/manual) antes de tocar la lógica.
