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
- `sre-api.alexanderoviedofadul.dev` **no llega a este servicio**: Caddy lo envía al 8007 (SaludAudit AI Agent), al
  menos desde jun-2026. El servicio (8002) solo es accesible desde el propio servidor.
