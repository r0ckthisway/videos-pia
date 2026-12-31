# videos-pia

Buzón de reels de Pía. Los chats de Claude Code dejan aquí los videos y el calendario; una tarea automática los publica en Instagram, YouTube y TikTok con Windsor.ai.

## Carpetas (una por cuenta)
Los videos de una cuenta van en su carpeta, sean para Instagram, YouTube o TikTok.
| Carpeta | Cuenta de Instagram | ID Windsor |
|---|---|---|
| `art-history/` | Art History (@artathistory) | 17841407071138428 |
| `saviamentalia/` | Saviamentalia (@saviamentalia) | 17841474846073603 |
| `dermic-laser/` | Dermic Láser (@dermiclaser.studio) | 17841448981482014 |
| `vexia-labs/` | Vexia Labs (@vexialabs) | 17841428109354020 |

### YouTube
| Carpeta | Canal | ID Windsor (connector youtube) |
|---|---|---|
| `art-history/` | Art At History | 138820 |

### TikTok
| Carpeta | Cuenta | ID Windsor (connector tiktok_organic) |
|---|---|---|
| `vexia-labs/` | Vexia Labs (@vexialabs) | _000R-m3L5mvHVO4dTuwIPQ6b3YdVqhlngnd |

Solo se publica en las cuentas de esta tabla. El TikTok personal de Pía (@piaconstanza.ae) no está incluido.

## calendario.csv
Un solo calendario para todas las cuentas. Una línea por publicación y por red: si un video va a Instagram y TikTok, lleva dos líneas con el mismo archivo.

| Columna | Formato | Ejemplo |
|---|---|---|
| fecha | AAAA-MM-DD | 2026-12-01 |
| hora | HH:MM, hora de Chile | 18:00 |
| cuenta | nombre de la carpeta | art-history |
| plataforma | instagram, youtube o tiktok | instagram |
| tipo | reel, imagen o carrusel (Instagram); video (YouTube); video, imagen o carrusel (TikTok) | carrusel |
| archivo | ruta dentro del repo. Carrusel: varias rutas en orden, separadas por `;` | art-history/2026-12-01-la-noche-estrellada.mp4 |
| portada | ruta del .jpg de portada (solo reels de Instagram; vacío = primer fotograma) | art-history/2026-12-01-la-noche-estrellada.jpg |
| titulo | YouTube, máx. 100 caracteres. TikTok: solo imagen o carrusel, máx. 90 caracteres (en video, vacío) | La noche estrellada: lo que Van Gogh veía desde el asilo |
| descripcion | Instagram: caption. YouTube: descripción (máx. 5.000 caracteres). TikTok: texto (máx. 2.200 caracteres). Entre comillas dobles | "La historia detrás de..." |
| etiquetas | YouTube: separadas por coma, entre comillas dobles. TikTok: `promo` si promociona el propio negocio; si no, vacío | "historia del arte,van gogh,postimpresionismo" |
| estado | pendiente / publicado / error | pendiente |

## Horarios de publicación
La tarea automática corre 3 veces al día: **13:58, 18:58 y 19:58 (hora de Chile)**.

- **Instagram:** usa solo las horas **14:00, 19:00 o 20:00** en la columna `hora` (Dermic Láser: video diario a las 19:00). Si pones otra, el video sale en la siguiente ronda.
- **YouTube:** pon en `hora` la hora a la que quieres que se publique (cualquier hora). La ronda de las 13:58 sube los videos de YouTube del día como programados y YouTube los publica solo a esa hora.
- **TikTok:** se publica en la misma ronda que Instagram; usa las horas **14:00, 19:00 o 20:00**. No se puede dejar programado en TikTok.

Reglas:
- Videos de Instagram .mp4, 9:16, menos de 100 MB, nombres sin espacios ni tildes.
- Videos de YouTube: horizontales 16:9, menos de 100 MB (comprimir si hace falta). YouTube no recibe miniatura por esta vía: se elige automáticamente y Pía la cambia en YouTube Studio si quiere.
- Imágenes y carruseles de Instagram: **JPEG** (no PNG), menos de 8 MB cada una, formato entre 4:5 y 1,91:1. Recomendado: **1080x1350 (4:5)**. El 9:16 de los reels NO sirve. Carrusel: de 2 a 10 elementos (pueden mezclarse imágenes y videos .mp4), todos del mismo formato, porque Instagram recorta todos según el primero. Nombres: `AAAA-MM-DD-<tema>-01.jpg`, `-02.jpg`, etc.
- TikTok: videos .mp4 9:16 de 3 segundos a 10 minutos; fotos JPEG de hasta 1080x1920 (sirven las de Instagram). La portada queda vacía: esta vía no permite elegirla. Todo sale con la etiqueta de contenido hecho con IA, y las fotos con música que elige TikTok.
- Portadas .jpg (JPEG, no PNG), 1080x1920, menos de 8 MB, mismo nombre que el video. Mantén el texto importante en el centro: en la grilla del perfil Instagram recorta arriba y abajo.
- Solo se agregan líneas con estado `pendiente`, ya aprobadas por Pía.
- La tarea automática cambia el estado a `publicado` (o `error`) y borra los archivos publicados cuando ninguna otra línea pendiente los usa.
