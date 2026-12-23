# Ollama local y estado de los proveedores de `api-example` (22-dic-2026)

## Cambio

- `providers/ai-providers.js`: el proveedor `ollama` usa por defecto `http://127.0.0.1:11434/v1` (API compatible con
  OpenAI del Ollama del servidor). Antes iba a `https://ollama.alexanderoviedofadul.dev`, que exige token desde el
  10-oct-2026 (401) y que, sin `/v1`, tampoco tenía `/chat/completions`.
- Modelos por defecto: `deepseek-v4.1-flash:cloud`, `gpt-oss:20b-cloud`, `gemma4:31b-cloud` (responden en < 1 s).
  `llama3.2`, `qwen2.5` y `gemma2` ya no están instalados. `gemma3` local tarda ~38 s y el tope de la llamada es 30 s.
- `defaultModel` sale de `OLLAMA_DEFAULT_MODEL` o del primero de `OLLAMA_MODELS`.
- `api-example/.env` (fuera de git; es el que lee el servicio, porque `dotenv` carga el de su carpeta) recibe
  `OLLAMA_BASE_URL`, `OLLAMA_MODELS` y `OLLAMA_DEFAULT_MODEL`. Copias previas en `/root/.respaldos-env/sre-espanol/` (600).

Verificado: `POST /api/proveedores/test` → `ollama healthy deepseek-v4.1-flash:cloud`.

## Lo que sigue roto (no se tocó)

| Proveedor | Resultado | Causa probable |
|---|---|---|
| OpenAI, DeepInfra, DeepSeek, OpenRouter | 401 | Clave caducada o revocada |
| Groq | 400 | `llama-3.1-70b-versatile` retirado |
| Together | 404 | Modelo retirado |
| Mistral | OK | — |

- Los **37 asistentes** (`/api/asistentes/*`) dependen de la API de Asistentes de OpenAI: sin clave válida no responden.
- ~~`sre-api.alexanderoviedofadul.dev` no llegaba a este servicio~~: resuelto el mismo día (ver abajo).

## Dominio público y clave de acceso (22-dic-2026, segunda parte)

Al menos desde jun-2026 Caddy enviaba `sre-api.alexanderoviedofadul.dev` al 8007 (SaludAudit AI Agent, que tiene su
propio dominio `saludaudit.`). Nada de SaludAudit usaba `sre-api.`: solo monitores (Centinela) y bots.

Antes de devolverle el dominio, el servicio **no tenía autenticación** (solo un límite de 100 peticiones cada 15 min):
cualquiera habría podido gastar la cuenta de Ollama Cloud y la clave de Mistral. Cambios:

| Dónde | Cambio |
|---|---|
| `api-example/server-enhanced.js` | Toda petición a `/api/` que no sea GET/HEAD/OPTIONS exige `X-API-Key` (o `Authorization: Bearer`), comparada en tiempo constante. **Sin `SRE_API_KEY` se rechaza todo.** Escucha en `127.0.0.1` (antes `*:8002`). `helmet` sin HSTS (la pone Caddy; salían dos) |
| `api-example/swagger-config.js` | `securitySchemes.ApiKeyAuth` y `security` global: el sensor de superficie de Centinela ve la seguridad declarada |
| `docs-ui/` | Campo «X-API-Key» en la cabecera (se guarda en `sessionStorage` de la pestaña, nunca en el código); `API_BASE` = el propio dominio |
| `api-example/.env` (fuera de git, 600) | `SRE_API_KEY` (64 hex). Para verla: `grep SRE_API_KEY /root/sre-espanol/api-example/.env` |
| `/etc/caddy/Caddyfile` | `reverse_proxy localhost:8002` y `X-API-Key` en `Access-Control-Allow-Headers`. Copia: `Caddyfile.bak.pre-sre-api-8002-20261222_230001` |

Las consultas GET siguen públicas: solo leen datos en memoria (catálogo de asistentes, proveedores, estado).

### Verificado

- `curl`: GET `/api/estado` 200; POST sin clave o con clave mala 401; con `X-API-Key` o `Bearer` 200; OCR sin clave 401 y sin
  fichero guardado; `/.env` y `/.git/HEAD` 404; una sola cabecera HSTS; `saludaudit.` sigue sirviendo SaludAudit.
- Navegador (Playwright): portada «API Operativa» con 37 asistentes; «Probar» `POST /api/asistentes/recomendacion` sin
  clave muestra el 401; con la clave guardada responde TutelaBot. Sin violaciones de CSP.

### Uso

```bash
curl -X POST https://sre-api.alexanderoviedofadul.dev/api/asistentes/recomendacion \
  -H "X-API-Key: $(grep SRE_API_KEY /root/sre-espanol/api-example/.env | cut -d= -f2)" \
  -H 'Content-Type: application/json' -d '{"consulta":"Necesito ayuda con una tutela"}'
```
