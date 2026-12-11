# UEFA Champions League Hub Implementation Plan

**Goal:** Implement UCL Hub with live data and interactive UI.
**Design:** docs/plans/2026-12-09-ucl-design.md

## File Map
| File | Action | Responsibility |
|---|---|---|
| `index.html` | Modify | Reestructurar UI para el Hub UCL |
| `js/ucl-api.js` | Create | Lógica de peticiones a la API |

---

### Task 1: UI Shell for UCL
- [ ] Modificar `index.html` para un layout inspirado en la Champions League.
- [ ] Añadir navegación: Tabla, Goleadores, Asistentes, Partidos.

### Task 2: Service Layer for UCL
- [ ] Implementar funciones en `js/ucl-api.js` para:
    - `fetchStandings()` (API: `competitions/CL/standings`)
    - `fetchScorers()` (API: `competitions/CL/scorers`)
    - `fetchTeamBadge(teamName)`

### Task 3: Integration & Testing
- [ ] Conectar los botones del menú con las funciones de JS.
- [ ] Renderizar las tablas en el contenedor principal.
- [ ] Verificar funcionamiento con tests de interfaz (revisar que las tablas carguen).

## Self-Review Checklist
- [x] El diseño es consistente con la marca UEFA.
- [x] Las APIs son las correctas (`competitions/CL/...`).
- [x] La integración de escudos está incluida.
