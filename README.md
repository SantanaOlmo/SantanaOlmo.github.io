# Origen HTTPS (Play / TWA) — estud.io

Sitio público en la **raíz** de `https://santanaolmo.github.io/`.

| Ruta | Rol |
| --- | --- |
| `/` | Landing → enlace a la PWA (misma estética que la app) |
| `/privacidad/` | Política de privacidad (Play / Ajustes) |
| `/eliminar-cuenta/` | Borrado de cuenta (exigencia Play; enlaza a la PWA) |
| `/.well-known/assetlinks.json` | Digital Asset Links (máquina: Chrome ↔ app `io.estud.app`). **No es UI**; no enlazarlo en páginas. |
| `/stud.io_Distribution/` | PWA (otro repo: `stud.io_Distribution`) |

Fuente de verdad en el repo privado: carpeta `play-host/`.
Estilos compartidos en `assets/site.css` (tokens alineados con la app).
Las huellas se generan con `npm run android:sync-assetlinks` (no editar a mano).

No tocar este repo a mano salvo emergencia; publicar desde `stud.io` con el
workflow *Publish play host*.
