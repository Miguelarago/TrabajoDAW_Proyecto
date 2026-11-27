# CanchaLibre

> Reserva online de pistas deportivas municipales: sin llamadas, sin solapamientos.

## Descripción
CanchaLibre permite a vecinos y clubes consultar la disponibilidad de pistas
(baloncesto, pádel, fútbol sala) y reservarlas por franjas horarias. Los
ayuntamientos o gestores administran pistas, usuarios y valoraciones desde un
panel restringido.

## Equipo
| Nombre | Rol |
|---|---|
| Miguel | Jefe de proyecto y backend |
| Raimundo | Base de datos y backend |
| Álvaro Muñoz | Frontend y diseño |
| Alonso | Calidad y pruebas |
| Daniel Roncero | Despliegue y documentación |

## Tecnologías
- Frontend: HTML5, CSS3, JavaScript
- Backend: PHP (Laravel)
- Base de datos: MySQL/MariaDB
- Control de versiones: Git + GitHub
- Despliegue: Docker

## Estructura de ramas
- `main`: versión estable
- `dev`: integración
- `feature/*`: nuevas funcionalidades (ej. `feature/autenticacion`)

## Instalación rápida
1. `git clone https://github.com/Miguelarago/canchalibre.git`
2. Copiar `.env.example` a `.env` y configurar credenciales
3. Importar `database/schema.sql` y `database/seed.sql`
4. `docker compose up -d` y abrir `http://localhost:8080`

## Documentación
- Memoria: `docs/memoria.pdf`
- Manual de instalación: `docs/manual-instalacion.pdf`
- Manual de usuario: `docs/manual-usuario.pdf`

## Estado
En desarrollo. Planificación cerrada (S4).
