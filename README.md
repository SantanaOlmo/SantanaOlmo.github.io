# Origen HTTPS (Play / TWA) — opositor.online

Sitio público legado en la **raíz** de `https://santanaolmo.github.io/`.

El origen canónico de la PWA y de las páginas legales es **https://opositor.online/**
(repo `stud.io_Distribution`). Este play-host se mantiene como landing en
`github.io` y apunta a ese dominio.

| Ruta | Rol |
| --- | --- |
| `/` | Landing → enlace a https://opositor.online/ |
| `/privacidad/` | Espejo; canónico en opositor.online/privacidad/ |
| `/eliminar-cuenta/` | Espejo; canónico en opositor.online/eliminar-cuenta/ |
| `/.well-known/assetlinks.json` | Espejo; canónico en opositor.online/.well-known/ |

Fuente de verdad en el repo privado: carpeta `play-host/`.
Estilos compartidos en `assets/site.css` (tokens alineados con la app).
Las huellas se generan con `npm run android:sync-assetlinks` (no editar a mano).

No tocar este repo a mano salvo emergencia; publicar desde `stud.io` con el
workflow *Publish play host*.
