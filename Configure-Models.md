# Configure Models

Open **Models** to create a named provider connection, then add models that use it. Supported executable providers are Ollama, OpenAI, OpenRouter, Anthropic, Google Gemini, and OpenAI-compatible endpoints. Custom endpoints can be saved as configuration, but are not executable until a request protocol is defined.

Provider credentials are encrypted in SQLite and are write-only: the API does not return them and the browser does not display them. Set `LLM_EVAL_MASTER_KEY` before startup. Keep the key separate from database backups; losing or changing it makes saved credentials unrecoverable. See [Deployment and Security](Deployment-and-Security).

OpenAI, OpenRouter, Anthropic, and Gemini use fixed provider endpoints and require an API key. OpenAI-compatible connections require a base URL and may use a key. Ollama can also use a key. Keys require HTTPS except for localhost or loopback URLs.

Add models with a display name, provider model ID, parameters, and optional manual USD input/output prices. The built-in catalog recognizes a small set of exact model IDs; unknown prices remain unavailable until entered manually. OpenRouter model IDs include their provider prefix. Changing a model's provider or ID resets its pricing to a catalog lookup.

Use the **Playground** to send a one-off prompt with an optional system prompt. It returns the response, latency, token usage, and finish reason. Playground prompts and replies are not stored.

Each evaluation request snapshots its effective model configuration and pricing basis. Later edits do not change completed or in-progress run snapshots.
