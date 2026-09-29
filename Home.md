# LLM Evaluation Platform

A local workspace for repeatable language model evaluations. Save versioned prompts and reusable datasets, run the same cases against configured models, and inspect responses and measurements in one place.

## First evaluation

1. Follow [Getting Started](Getting-Started) to install dependencies and start the app.
2. Add a provider connection and one or more models in **Models**. Ollama works locally; hosted providers need their API key.
3. Create a prompt and dataset, or import an [example dataset](Example-Datasets).
4. Open **New evaluation**, select prompt versions, dataset, and models, then start the run.
5. Follow progress and inspect finished results in the dashboard or **History**.

## Guides

- [Getting Started](Getting-Started)
- [Configure Models](Configure-Models)
- [Prompts and Datasets](Prompts-and-Datasets)
- [Run Evaluations](Run-Evaluations)
- [Understand Results](Understand-Results)
- [Example Datasets](Example-Datasets)
- [Deployment and Security](Deployment-and-Security)
- [Development](Development)

The source code and importable examples are in the [GitHub repository](https://github.com/mb132/llm-eval-dashboard). The running API reference is at `http://localhost:8000/docs`.
