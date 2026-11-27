# videos-pia

Buzón de reels de Pía. Los chats de Claude Code dejan aquí los videos y el calendario; una tarea automática diaria los publica en Instagram con Windsor.ai.

## Carpetas (una por cuenta)
| Carpeta | Cuenta de Instagram | ID Windsor |
|---|---|---|
| `art-history/` | Art History (@artathistory) | 17841407071138428 |
| `saviamentalia/` | Saviamentalia (@saviamentalia) | 17841474846073603 |
| `dermic-laser/` | Dermic Láser (@dermiclaser.studio) | 17841448981482014 |
| `vexia-labs/` | Vexia Labs (@vexialabs) | 17841428109354020 |

## calendario.csv
Un solo calendario para todas las cuentas. Una línea por video:

| Columna | Formato | Ejemplo |
|---|---|---|
| fecha | AAAA-MM-DD | 2026-12-01 |
| hora | HH:MM, hora de Chile | 19:00 |
| cuenta | nombre de la carpeta | art-history |
| archivo | ruta dentro del repo | art-history/2026-12-01-la-noche-estrellada.mp4 |
| portada | ruta del .jpg de portada (opcional; vacío = primer fotograma) | art-history/2026-12-01-la-noche-estrellada.jpg |
| descripcion | caption aprobado, entre comillas dobles | "La historia detrás de..." |
| estado | pendiente / publicado / error | pendiente |

## Horarios de publicación
La tarea automática corre 3 veces al día: **10:00, 18:00 y 20:00 (hora de Chile)**. Usa solo esas horas en la columna `hora`. Si pones otra, el video sale en la siguiente ronda.

Reglas:
- Videos .mp4, 9:16, menos de 100 MB, nombres sin espacios ni tildes.
- Portadas .jpg (JPEG, no PNG), 1080x1920, menos de 8 MB, mismo nombre que el video. Mantén el texto importante en el centro: en la grilla del perfil Instagram recorta arriba y abajo.
- Solo se agregan líneas con estado `pendiente`, ya aprobadas por Pía.
- La tarea automática cambia el estado a `publicado` (o `error`) y borra el video y la portada publicados.
