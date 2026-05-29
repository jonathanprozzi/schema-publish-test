# GitHub Pages MIME Test

Small throwaway repo for measuring how GitHub Pages serves JSON-LD-like schema files.

## Files To Test

- `/v1/test-context.jsonld`
- `/v1/test-context.json`
- `/v1/test-context.txt`

## Expected Checks

After GitHub Pages deploys, replace the repo path if you choose a different repo name:

```bash
BASE="https://jonathanprozzi.github.io/schema-pages-mime-test"

curl -sI "$BASE/v1/test-context.jsonld" | grep -i content-type
curl -sI "$BASE/v1/test-context.json" | grep -i content-type
curl -sI "$BASE/v1/test-context.txt" | grep -i content-type
```

The publish gate should accept only `application/ld+json`, `application/json`, or another `application/*+json` media type.

