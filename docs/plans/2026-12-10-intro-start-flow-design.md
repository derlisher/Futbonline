# Diseño: Intro y pantalla Start

- **Objetivo:** Dar a Futbonline una entrada cinematográfica inspirada en FIFA 16 antes de mostrar el dashboard.
- **Flujo aprobado:** video local a pantalla completa (`assets/video/intro.mp4`) → pantalla Start existente → dashboard.
- **Controles:** durante el video, botón visible «Saltar» y teclas Enter/Espacio avanzan a Start. En Start, clic, Enter o Espacio avanzan al dashboard.
- **Transición:** al entrar al dashboard se aplica un fundido con zoom sutil; respetar `prefers-reduced-motion`.
- **Restricciones:** mantener la página estática vanilla HTML/CSS/JS, identidad azul Champions existente, y controles utilizables con teclado y puntero. El video debe poder avanzar a Start al terminar o si no puede reproducirse.
- **No objetivos:** cambiar el contenido/datos del dashboard o añadir dependencias.
- **Alternativas:** saltar la intro directamente al dashboard (rechazada porque elimina Start); mantener solo Start (rechazada porque no añade la intro solicitada). Se eligió el flujo de tres etapas para conservar ambas experiencias.
