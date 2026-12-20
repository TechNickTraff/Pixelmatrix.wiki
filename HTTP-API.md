# HTTP API

The Pixelmatrix exposes a lightweight HTTP API on port `80` (plain HTTP, no authentication). You can trigger animations directly from a browser address bar, webhooks, iOS Shortcuts, or smart-home systems such as Home Assistant.

## Endpoints

| Method(s) | Path | Description | Response |
| --- | --- | --- | --- |
| `GET` / `POST` | `/play/<id>` | Immediately switches playback to gallery animation `<id>` (positive integer). Exits live mode if active. | `200 OK` JSON: `{"activeId":<id>,"brightness":<0-255>,"live":false}` (`400` invalid ID, `404` not found) |
| `GET` / `POST` | `/brightness/<0-255>` | Sets LED brightness (`0` turns the matrix off and pauses SD reads; `255` is full brightness). | `200 OK` JSON: `{"activeId":<id>,"brightness":<0-255>,"live":<bool>}` |
| `GET` / `POST` | `/brightness?value=<0-255>` | Same as `/brightness/<0-255>`, using a query parameter. | `200 OK` JSON: `{"activeId":<id>,"brightness":<0-255>,"live":<bool>}` |
| `POST` | `/live` | Displays a transient RAM-only 16×16 frame (body: exactly `768` raw RGB bytes, row-major) without touching the SD card. Optional `?ttl=<seconds>` (max `86400`) falls back automatically to the gallery animation. | `200 OK` JSON: `{"activeId":<id>,"brightness":<0-255>,"live":true}` (`400` invalid size/TTL) |
| `GET` / `POST` / `DELETE` | `/live/stop` (or `DELETE /live`) | Exits live mode and resumes the previously active gallery animation. | `200 OK` JSON: `{"activeId":<id>,"brightness":<0-255>,"live":false}` |
| `GET` | `/status` | Returns current active animation ID (`0` if none), brightness, and whether live mode is active. | `200 OK` JSON: `{"activeId":<id>,"brightness":<0-255>,"live":<bool>}` |
| `GET` | `/list` | Lists all numeric gallery IDs stored in `/gallery/`. | `200 OK` JSON: `{"files":["1","2",...]}` |
| `GET` | `/gallery/<id>` | Downloads the raw `PMX1` binary file for `<id>`. Append `?thumb=1` to receive only the 48-byte header + frame 0 (`816` bytes) for fast previews. | `200 OK` `application/octet-stream` |
| `POST` | `/save` | Streams a raw `PMX1` binary file (`48` B to `195,888` B) to `/gallery/<id>` (ID is read from the `PMX1` header). | `200 OK` (`400` invalid payload, `500` SD write error) |
| `DELETE` (or `GET`/`POST`) | `/delete/<id>` | Deletes preset `<id>` from `/gallery/`. | `200 OK` (`400` invalid ID, `404` not found) |
| `DELETE` | `/gallery/<id>` | Deletes preset `<id>` from `/gallery/`. | `200 OK` (`400` invalid ID, `404` not found) |
| `GET` / `POST` / `DELETE` | `/config/awtrix-key` | Reads, saves (`text/plain`, max 256 printable ASCII bytes), or clears the AWTRIX Hub connection key stored on the SD card (`/awtrix.key`). Direct static downloads of `/awtrix.key` are blocked (`404`). | `200 OK` JSON: `{"key":"<key>"}` (`Cache-Control: no-store`) |

## Examples

Replace `192.168.1.41` with your Pixelmatrix's IP address:

```bash
# Play animation with ID 1 (also works directly in a browser)
curl http://192.168.1.41/play/1

# Set brightness to ~50% or turn the matrix off (0)
curl http://192.168.1.41/brightness/128
curl http://192.168.1.41/brightness/0

# Query current status and available gallery IDs
curl http://192.168.1.41/status
curl http://192.168.1.41/list

# Download or upload a PMX1 file
curl -o herz.pmx http://192.168.1.41/gallery/4
curl -X POST --data-binary @herz.pmx \
  -H "Content-Type: application/octet-stream" \
  http://192.168.1.41/save

# Push a live album cover (768 raw RGB bytes, RAM-only) and later resume gallery
python3 tools/ha_cover_push.py --matrix http://192.168.1.41 --picture cover.jpg
curl -X POST http://192.168.1.41/live/stop
```

See [[Home Assistant & Music Assistant|Home-Assistant-Music-Assistant]] for a ready-to-use Music Assistant cover automation.
