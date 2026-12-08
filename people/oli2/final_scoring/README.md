# Final scoring for Tables 9 and 10

These files reproduce the metadata and retrieval results in the Barclays–CMU financial document parsing report. They pair the saved predictions and BM25 rankings from the 12-report run with the final, post-hoc corrected references.

| Report table | References | Saved outputs |
| --- | --- | --- |
| 9 · Metadata extraction | [60 field references, including 58 eligible for exact match](./table-9-references.json) | [Rule, LLM and hybrid predictions for every field](./table-9-field-scores.json) |
| 10 · Evidence retrieval | [36 questions and their corrected evidence groups](./table-10-evidence-groups.json) | [144 retrieval records across both search scopes and both chunk types](./table-10-retrieval-scores.json) |

## Reproduce the tables

[Download the offline scoring package](./tables-9-10.zip?raw=1). From the download directory, run these commands with Python 3.

```sh
python3 -m zipfile -e tables-9-10.zip tables-9-10
python3 tables-9-10/verify_tables.py tables-9-10.zip
```

The verifier checks the file hashes and prints both tables. The ZIP preserves the four original input files, their directory structure and Oscar’s verification script. The full handoff retains the source page images.

Reference versions are `posthoc-metadata-reference-1.0.0` for Table 9 and `posthoc-corrected-retrieval-1.0.0` for Table 10.
