# Infraestructura de MTG Izzet Prowess

> Inventario de piezas: qué hay, dónde está montada cada una y con qué nombre.
> **Repo público: aquí no van correos ni valores de claves, solo nombres.**
> Comprobado contra GitHub el 15-dic-2026.

## Inventario

| Pieza | Dónde | Nombre / identificador | Plan |
|---|---|---|---|
| Código y datos (CSV) | GitHub | `feralo77/mtg-izzet` (**público**) | Gratis |
| Dashboard | GitHub Pages, rama `main`, raíz | <https://feralo77.github.io/mtg-izzet/> | Gratis |
| Robot diario (Python) | GitHub Actions | `actualizar-tracker.yml`, cada día 06:00 UTC | Gratis |
| Meta de mtgtop8 (Node) | GitHub Actions | `actualizar-meta.yml`, 07:00 UTC cada ~2 días | Gratis |
| Radar del metajuego (Node) | GitHub Actions | `radar-meta.yml`, 08:00 UTC cada ~4 días | Gratis |
| Logs de partidas | Google Drive | Carpetas `Logs_<nick>`, compartidas con el usuario robot | Gratis |
| Usuario robot de Google | Google Cloud | Proyecto `robot-tracker`, cuenta de servicio de solo lectura | Gratis |

## Cómo se publica

GitHub Pages sirve `main` tal cual: lo que se mezcla en `main` (o lo que suben los robots) se
ve en el dashboard en uno o dos minutos. Volver atrás: revertir el commit en `main`.

## Claves (GitHub Secrets)

`GOOGLE_SA_KEY` (llave del usuario robot), `MTG_FOLDER_ID` (carpeta de Drive),
`TRACKER_SHEET_ID` (hoja del tracker). Ninguna en el código.

## Datos de otras personas

Alias de MTGO de los rivales, con su récord y lo que jugaron: públicos de por sí (juego online).

Registro de cuentas y ficha: en el HQ privado de Fer (`cuentas.md`, `proyectos/mtg-izzet/`).
