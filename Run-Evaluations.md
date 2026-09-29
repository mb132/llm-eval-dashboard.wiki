# Run Evaluations

Open **New evaluation** at `/evaluations/new`, then select a dataset, one or more prompt versions, and one or more active model configurations. Review the selection before starting.

The server stores the run inputs before execution. It processes up to four model requests in the background and provides a progress page that can be safely refreshed. Individual request failures remain visible and do not stop the rest of the run.

OpenRouter free-model requests are spaced at least 3.2 seconds apart within the process. Paid OpenRouter requests can use per-model request and concurrency limits. HTTP 429 responses honor provider retry hints and use bounded retries.

Failures retain the model and test-case snapshots and record a safe error category, such as invalid key, rate limit, timeout, malformed response, unsupported model, configuration error, provider unavailable, or provider error. A server restart marks unfinished work as failed instead of replaying requests with an unknown provider-side outcome. This is a local single-process worker.

Open **History** to find saved runs, which are ordered newest first. Each run keeps snapshots of its models, prompt versions, dataset cases, and pricing basis, so later edits do not rewrite its results. Select a completed run to view it on the dashboard or open its request details.

See [Understand Results](Understand-Results) for metric definitions and limits.
