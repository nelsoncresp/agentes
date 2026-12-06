# Angular (actívala solo si el frontend es Angular)

## Componentes
- Standalone Components siempre; cero NgModules.
- Separar siempre cada componente en archivos dedicados (`templateUrl` hacia `.component.html` y `styleUrl` hacia `.component.css` cuando aplique); prohibido `template:` o `styles:` inline.
- Smart components (contenedores) vs Dumb components (presentacionales puros).
- Signals para estado local y inputs/outputs; sin `Observable` en el template.

## Template
- Control flow nativo: `@if`, `@for` con `track` obligatorio. Prohibido `*ngIf`/`*ngFor`.
- Cero métodos, lógica o cálculos en el HTML. El template solo lee propiedades.
- Pipes puros por defecto; sin lógica oculta en pipes impuros.

## RxJS
- Limpiar suscripciones: `takeUntilDestroyed()` o `async` pipe.
- Cero `subscribe()` sin cleanup en componentes.
