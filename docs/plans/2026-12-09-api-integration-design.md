# API Integration Design for Futbonline

Date: 2026-12-09. Status: Approved.

## Intent
Integrar datos reales de fútbol (partidos y clasificaciones) y escudos de equipos para dinamizar la interfaz de Futbonline. Se eliminará la sección de Ultimate Team y se añadirá un gestor de clasificaciones para las 5 grandes ligas europeas y Liga Pro (Ecuador).

## Approach
- **Datos de Partidos y Clasificaciones**: `football-data.org` (usando header `X-Auth-Token`).
- **Escudos de Equipos**: `thesportsdb.com` (buscando por nombre de equipo).
- **Seguridad**: Las API Keys se solicitarán vía interfaz y se guardarán en `localStorage`.

## Design
1. **Configuración**: Modal para ingresar `X-Auth-Token` (football-data.org) y `API_Key` (thesportsdb.com).
2. **Dashboard**: Live matches (central), News (sidebar).
3. **Standings View**: Nueva vista accesible desde el menú para seleccionar: Premier League, La Liga, Bundesliga, Serie A, Ligue 1 y Liga Pro.
4. **Capa de Servicio (JS)**:
    - `fetchMatches()` / `fetchStandings(leagueId)`: Obtiene datos de `football-data.org`.
    - `fetchTeamLogo(teamName)`: Obtiene la URL del escudo desde `thesportsdb.com`.

## Specification
### Inputs
| Input | Source | Required |
|---|---|---|
| `X-Auth-Token` | football-data.org | Yes |
| `API_Key` | thesportsdb.com | Yes |

### Acceptance Criteria
- [ ] La página solicita/valida las API Keys de manera segura.
- [ ] Los partidos mostrados provienen de `football-data.org`.
- [ ] Las clasificaciones incluyen las 5 grandes ligas + Liga Pro (Ecuador).
- [ ] Los escudos de los equipos aparecen correctamente obtenidos desde `thesportsdb.com`.
- [ ] El manejo de errores de API (ej. límite alcanzado) es visible para el usuario.
- [ ] La sección de Ultimate Team ha sido eliminada.

## Decisions
- **Uso de localStorage**: Para persistir las claves del usuario de forma local y evitar enviarlas al servidor.
