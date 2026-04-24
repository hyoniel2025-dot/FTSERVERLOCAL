# Bot Archivador v3.1 — Telegram

Bot de Telegram que archiva archivos y descarga contenido de YouTube,
Instagram, TikTok, Twitter/X, Dailymotion y URLs directas, comprime con
7z y sube el resultado a la nube. Soporta dos destinos de subida:

- **archive.org** (público, mundial)
- **Servidor local** integrado en el propio bot (no gasta MB en Cuba si
  está detrás de un proxy/dominio nacional).

## Stack

- Python 3.11
- Pyrogram + MTProto (archivos hasta 2 GB)
- aiohttp (servidor web/almacenamiento + cliente de subidas)
- aiosqlite (catálogo, cuotas, historial, settings)
- yt-dlp (YouTube, IG, TikTok, Twitter, Dailymotion)
- 7z / py7zr (compresión)
- internetarchive (subida pública opcional)

## Workflow

- `Bot` → `python3 bot.py` (puerto 8080, consola).

## Servidor de Almacenamiento Local

El bot expone un servidor HTTP en el mismo puerto del health-check (`PORT`,
por defecto **8080**) con estas rutas:

| Ruta | Método | Uso |
|---|---|---|
| `/` | GET/HEAD | Health-check (`OK`) |
| `/d/{sig}/{id}/{filename}` | GET/HEAD | Descarga del archivo |
| `/info/{sig}/{id}/{filename}` | GET | Metadatos en JSON |

Funciones de robustez para minimizar el consumo de MB del usuario final:

- **HTTP Range** (`Accept-Ranges: bytes`, respuestas `206 Partial Content`)
  → permite reanudar descargas interrumpidas sin reenviar bytes ya bajados.
- **ETag (sha1)** + `If-None-Match` → respuesta `304 Not Modified` cuando
  el archivo no cambió: se ahorra el 100 % del cuerpo.
- **Last-Modified** + `If-Modified-Since` → idem (compatibilidad con
  proxies y navegadores antiguos).
- **Cache-Control: public, max-age=31536000, immutable** → el archivo se
  cachea en el navegador y en cualquier proxy intermedio durante 1 año.
- **Streaming en chunks de 256 KB** sin buffer adicional → menor uso de
  RAM y latencia.
- **HMAC-SHA256** firma cada enlace (no se pueden enumerar IDs).
- **Rechazo silencioso** de path traversal (`../`).
- **Cierre temprano** de la conexión si el cliente abandona → no se
  contabiliza más tráfico.
- **Auto-purga** por capacidad máxima (`STORAGE_MAX_GB`) y por edad
  (`STORAGE_FILE_TTL_DAYS`).

## Variables de entorno

### Obligatorias

- `TELEGRAM_BOT_TOKEN` — Token de @BotFather (regenera si está expirado).
- `TELEGRAM_API_ID` / `TELEGRAM_API_HASH` — https://my.telegram.org
- `TELEGRAM_ADMIN_ID` — ID numérico del administrador.
- `ARCHIVE_ORG_ACCESS_KEY` / `ARCHIVE_ORG_SECRET_KEY` — Claves S3 de
  archive.org (solo si se usa ese destino).

### Opcionales (servidor de almacenamiento)

- `STORAGE_PUBLIC_URL` — URL pública con la que se construyen los enlaces
  (sin slash final). Si se deja vacío usa `RENDER_EXTERNAL_URL` o
  `http://localhost:PORT`. **Pon aquí tu dominio cubano** (.cu, proxy
  nacional, CDN propio) para que las descargas no descuenten MB.
- `STORAGE_TOKEN_SECRET` — Secreto HMAC para firmar enlaces. Por defecto
  se deriva del `BOT_TOKEN`.
- `STORAGE_MAX_GB` — Capacidad máxima del servidor (por defecto 10).
- `STORAGE_FILE_TTL_DAYS` — Días que se conserva cada archivo. `0` =
  sin caducidad (por defecto).
- `DEFAULT_UPLOAD_DEST` — `archive` o `local` (por defecto `archive`).
  El admin puede cambiarlo en caliente con `/cambiar_subida`.

## Comandos del bot

### Usuarios

- `/start` `/help` `/status` `/cancelar` `/historial`
- `/buscar_dm <texto>` — Busca videos en Dailymotion.

### Administrador

- `/add_user [ID|@user]` — Aprueba acceso.
- `/ban_user [ID|@user]` — Banea usuario.
- `/list_user` — Lista usuarios.
- `/set_cuota [ID|@user] [N]` — Cambia cuota diaria.
- `/cambiar_subida [archive|local]` — **Cambia el destino de subida**.
  Sin argumento muestra estado y botones.
- `/storage` — Estado del servidor de almacenamiento (uso, archivos,
  cuota, URL pública).

## Archivos de datos

- `bot_data.db` — SQLite (historial, cuotas, settings, catálogo).
- `users.json` — Usuarios permitidos / baneados.
- `temp_downloads/` — Carpeta temporal de descargas en proceso.
- `storage_files/<id>/<archivo>.7z` — Almacenamiento permanente del
  servidor local.
