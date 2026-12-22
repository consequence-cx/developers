# Consequence Developer Center

Public developer documentation for the Consequence API, published with Mintlify at `developers.consequence.cx`.

## Development

Install the Mintlify CLI:

```bash
npm i -g mint
```

Run the local preview from the repository root:

```bash
mint dev
```

Validate the OpenAPI JSON before pushing:

```bash
python3 -m json.tool api-reference/openapi.json >/dev/null
```

## Publishing

Changes are deployed by the Mintlify GitHub integration after merging to the default branch.
