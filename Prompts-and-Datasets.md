# Prompts and Datasets

## Prompts

Create prompts from **Prompts**. Prompt content must contain `{{input}}` exactly once. A system prompt is optional. Editing prompt content creates a new immutable version; older versions remain available for later evaluations.

## Datasets

Create datasets from **Datasets**. A new dataset starts with a required test case. Each case needs an input and expected answer and can include a category and up to 20 flat metadata fields. A dataset retains at least one case and supports up to 500 cases.

Cases can be standard quality cases or security cases. Security cases also require a supported security test type. See [Understand Results](Understand-Results) for how each type is scored.

## Import and export

Import UTF-8 CSV or JSON from **Datasets → Import dataset**. The preview maps columns, reports row errors, and explains duplicate handling before writing data. Imports support up to 1,000 rows and 10 MiB.

Dataset and completed result downloads support canonical JSON and spreadsheet-safe CSV. Use JSON when a consumer needs exact typed metadata.

Example files are available in the repository's [`examples/imports`](https://github.com/mb132/llm-eval-dashboard/tree/master/examples/imports) directory; see [Example Datasets](Example-Datasets) for the matching prompts and guidance.
