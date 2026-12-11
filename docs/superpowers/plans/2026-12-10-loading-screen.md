# Plan de Implementación: Pantalla de Carga Interactiva y Rotación del Logo

> **Para agentes:** Sigue las instrucciones del diseño.

**Objetivo:** Añadir una pantalla de carga de 10 segundos con un símbolo de la Champions girando entre la pantalla Start y el dashboard.

**Arquitectura:**
1. Al hacer clic o pulsar Enter en `#startScreen`, se oculta y se muestra `#loadingScreen`.
2. `#loadingScreen` muestra el logo de la Champions (`https://assets.footylogos.com/previews/uefa-champions-league-symbol-white/uefa-champions-league-symbol-white-logo-footylogos-1200.webp`) con una animación CSS de rotación infinita (`spin`).
3. Un temporizador de 10 segundos oculta la pantalla de carga y revela `#siteHeader` y `main`, enfocando la sección de resumen.

## Pasos

- [ ] **Task 1: Añadir marcado y estilos de la pantalla de carga**
  - Modificar `index.html` para incluir `#loadingScreen` con texto "CARGANDO..." y la imagen del logo con rotación.
  - Añadir reglas CSS para la animación `spin` y diseño centrado a pantalla completa.
- [ ] **Task 2: Integrar la transición de 10 segundos en JavaScript**
  - Modificar `enterDashboard()` o crear una función `startLoading()` para que el flujo sea: `StartScreen` -> Clic/Enter -> `LoadingScreen` (10s) -> `Dashboard`.
- [ ] **Task 3: Verificación visual en navegador**
  - Comprobar que la animación gira correctamente, que el texto y el logo son visibles, y que tras 10 segundos se abre el dashboard de forma fluida.
