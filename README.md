# Futbonline ⚽

> Proyecto de interfaz de usuario interactiva inspirada en los menús clásicos de **FIFA 16** y la dinamización de apps de fútbol como **FotMob**.

---

## 🚀 Progreso y Puntos Principales

### 1. Definición del Proyecto y Enfoque
- **Nombre:** Futbonline.
- **Objetivo:** Crear una interfaz web interactiva, fluida y con identidad propia para un proyecto escolar de fútbol.
- **Estilo Visual:** Interfaz tipo "Dashboard" con mosaicos (tiles), colores oscuros corporativos (`#0b1d3a`, `#163e6f`) y acentos brillantes de EA Sports (`#00ffcc`), aportando un look and feel de videojuego profesional pero accesible.

### 2. Estructura de la Interfaz (Implementada)
- **Barra Superior (Top Bar):** Muestra el logotipo de Futbonline, nivel de usuario, monedas acumuladas y créditos.
- **Menú de Navegación:** Pestañas superiores interactivas (*Home, Play, Online, Match Day Live, Customise*) con retroalimentación visual de selección.
- **Tablero Principal (Grid de Mosaicos):**
  - **Kick-Off:** Acceso directo a partidos rápidos (ej. Barcelona vs Real Madrid) con indicador de forma reciente.
  - **Football Club News:** Sección de noticias y notificaciones con referencias a jugadores destacados (ej. Loïs Openda, Lionel Messi).
  - **Ultimate Team™:** Tarjeta dinámica de jugador (ej. ST 92 Icon) y estado de química/media.
  - **Stay Connected:** Enlaces interactivos a comunidades (YouTube, Twitch, Twitter).
- **Sistema de Modales:** Ventanas emergentes contextuales que se activan al interactuar con cualquier sección, mostrando información detallada o simulando acciones.

### 3. Interacciones y expansión reciente
- Las pestañas del menú muestran la sección seleccionada.
- Los mosaicos abren modales con información o acciones específicas.
- Ultimate Team simula un premio diario y aumenta el saldo de monedas.
- Se añadieron mosaicos para partido en vivo (simulado) y tabla de Bundesliga.
- La tabla se presenta dentro de un modal y la vista de partido muestra un resumen de marcador y estadísticas.
- **Los marcadores y datos son de demostración; no son resultados en vivo ni datos deportivos verificados.**

### 4. Protocolo de Desarrollo
- `DEVELOPMENT.md` indica que cada cambio debe probarse antes de considerarlo completo. Las pruebas se registran con sus resultados.

---

## 🛠️ Tecnologías Utilizadas
- **HTML5**: Estructura semántica.
- **CSS3 (Flexbox y CSS Grid)**: Diseño responsivo y adaptable tipo tablero.
- **JavaScript (Vanilla)**: Lógica de interacción, manipulación del DOM, gestión de estado básico (como el contador dinámico de monedas en Ultimate Team) y control de modales.
