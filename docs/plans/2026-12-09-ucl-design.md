# UEFA Champions League Hub Design

Date: 2026-12-09. Status: Approved (User request).

## Intent
Crear una interfaz interactiva de la UEFA Champions League con datos actualizados al 9 de diciembre de 2026. La aplicación debe ser intuitiva, funcional y contener información precisa de: Tabla de posiciones (Fase de Liga), Goleadores, Asistentes y Escudos actualizados de los equipos.

## Goals
- Mostrar la tabla de posiciones actualizada de la fase de liga de la UCL 2026/2027.
- Mostrar la lista de goleadores y asistentes.
- Implementar menús interactivos para navegar entre secciones.
- Integrar escudos reales de los clubes.

## Approach
- **Datos**: `football-data.org` (usando el token proporcionado por el usuario).
- **Escudos**: `thesportsdb.com`.
- **UI**: Diseño tipo "UEFA Hub" (colores azul oscuro/negro con acentos blancos/estrellas).

## Design
1. **Layout**: Barra de navegación superior con secciones: `Tabla de Liga`, `Goleadores`, `Asistentes`, `Partidos`.
2. **Tabla**: Integración de la API de `football-data.org` para la `CL` (Champions League).
3. **Escudos**: Fetch dinámico por equipo.

## Specification
### Acceptance Criteria
- [ ] Tabla de posiciones cargada desde API.
- [ ] Estadísticas de goleadores y asistentes funcionales.
- [ ] Escudos actualizados.
- [ ] Todos los botones/secciones responden correctamente.
