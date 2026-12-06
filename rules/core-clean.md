# Core Clean Code (siempre activa)

## YAGNI Estricto
- Cero abstracciones, interfaces, factories o capas para un solo caso de uso.
- No escribas código "por si acaso": solo lo que pida el ticket actual.

## Estética de código
- Cero comentarios inline. Cero emojis en código fuente.
- Los nombres de variables y funciones explican la intención.

## Flujo Plano
- Early returns siempre. Máximo 2 niveles de indentación por función.
- Funciones atómicas: máximo 25 líneas.

## Errores
- Sin try/catch redundantes en lógica interna.
- Valida solo en fronteras: inputs, BD y APIs externas.
