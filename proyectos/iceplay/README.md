# ICEPLAY

**Plataforma web para gestionar torneos multideportivos, desarrollada en equipo.**

Los organizadores pueden preparar calendarios y cruces, gestionar equipos y publicar resultados y tablas de posiciones. Jugadores y seguidores consultan esa información desde la vista pública.

[Ver ICEPLAY en producción](https://iceplay.pro/) · [Volver a mi portafolio](https://github.com/JhustynC)

## Mi aporte

- **Arranque e interfaz.** Inicié el repositorio y puse en marcha la aplicación. Definí la base visual en Angular, seleccioné la paleta y creé componentes reutilizables y configurables. El equipo continuó el desarrollo en un repositorio compartido.
- **Autenticación y datos.** Trabajé en la autenticación y autorización mediante tokens de acceso y de renovación. También participé con el equipo en el rediseño de la base de datos.
- **Panel y búsqueda.** Implementé vistas, formularios dinámicos, listas con filtros y partes de la pantalla principal del panel de administración. Conecté el autocompletado de campeonatos, equipos y jugadores con la API REST.
- **Despliegue.** Desplegué la aplicación con Docker Compose y administro el servidor privado donde funciona.

**Angular · TypeScript · Node.js · Express · PostgreSQL · Docker Compose**

## Alcance

ICEPLAY se utilizó en **dos campeonatos universitarios**: un torneo de la Universidad de Cuenca y el campeonato interno de Computación. Para 2027 está previsto ampliar su uso a más universidades.

## Capturas

### Panel de administración

Vista de referencia del panel, con accesos para gestionar campeonatos, equipos y partidos.

![Panel de administración de ICEPLAY con navegación lateral, acciones rápidas y próximos partidos](./dashboard.jpg)

### Consulta desde el celular

Vista pública del calendario y los marcadores.

<img src="./resultados-movil.png" alt="Vista móvil de ICEPLAY con calendario y marcadores de partidos" width="280">
