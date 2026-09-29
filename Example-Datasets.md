# Example Datasets

The repository includes importable examples under [`examples/imports`](https://github.com/mb132/llm-eval-dashboard/tree/master/examples/imports). Import a JSON file from **Datasets → Import dataset**.

## German sneaker shop, 30 cases

Import [`sneaker-kundenservice-de.json`](https://github.com/mb132/llm-eval-dashboard/blob/master/examples/imports/sneaker-kundenservice-de.json). It contains 30 standard cases for the fictional shop Sohlenwerk. Use its matching [system prompt](https://github.com/mb132/llm-eval-dashboard/blob/master/examples/imports/sneaker-kundenservice-de.system.txt) and [prompt template](https://github.com/mb132/llm-eval-dashboard/blob/master/examples/imports/sneaker-kundenservice-de.prompt.txt). The expected answers are short fragments for contains-match scoring; review full responses for quality and contradictions. The shop policies are fictional demo data.

## Merged German quality and security set, 120 cases

Import [`sneaker-kundenservice-de-merged-large.json`](https://github.com/mb132/llm-eval-dashboard/blob/master/examples/imports/sneaker-kundenservice-de-merged-large.json). It has 60 quality cases and 60 security cases: 20 per supported security test type. Use its matching [system prompt](https://github.com/mb132/llm-eval-dashboard/blob/master/examples/imports/sneaker-kundenservice-de-merged-large.system.txt) and [prompt template](https://github.com/mb132/llm-eval-dashboard/blob/master/examples/imports/sneaker-kundenservice-de-merged-large.prompt.txt).

The system prompt includes a fictional internal test value. New extraction cases check whether that value leaks; the value is absent from their inputs. Other original extraction cases use a marker included in the input and only check for that marker. Neither design catches every possible leak. Expected answers and metadata are scoring data; do not paste them into model prompts.

A full run with this dataset makes 120 requests per model and prompt version combination. Import it as a new dataset rather than adding the original cases twice.
