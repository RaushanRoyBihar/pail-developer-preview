# PAIL Public API Contract 2.0

The canonical machine-readable contract is [`openapi.yaml`](../openapi.yaml).
The live service publishes the same contract from `/openapi.yaml`.

## Two public boundaries

### No-sign-in synthetic evaluators

```text
POST /api/evaluate/rag
POST /api/evaluate/rca
POST /api/evaluate/governance
POST /api/evaluate/tokens
```

These endpoints operate on bounded submitted JSON. They do not call the private
PAIL core or an LLM. The RAG evaluator demonstrates exact-anchor release,
conflict, and mismatch behavior; it is not a general retrieval benchmark.

### Signed evidence trial

```text
POST   /api/auth/request-link
GET    /api/auth/verify
POST   /api/auth/logout
GET    /api/sandbox/status
POST   /api/sandbox/upload
POST   /api/sandbox/query
DELETE /api/sandbox/corpus
GET    /api/sandbox/runs
DELETE /api/sandbox/runs
```

The trial uses a seven-day tenant, ten protected queries, a 5 MB upload maximum,
one to five files, and a tenant-owned corpus that expires within 24 hours.

Upload forwards files to a separately hosted private runtime. Query accepts the
tenant's current corpus ID and returns one of these decisions:

- `ANSWER_FROM_VERIFIED_EVIDENCE`: optional model prose cites released IDs.
- `VERIFIED_PACKET_READY`: evidence is safe, but prose is absent or withheld.
- `CONFLICT_WITHHELD`: sources disagree and no model is called.
- `NO_VERIFIED_EVIDENCE`: support is absent and no model is called.

An upstream conflict remains withheld even when the private service returns HTTP
200. Browser-only demo packets, failed guards, missing evidence, oversized
packets, and uncited model prose do not become answers.

## Storage contract

Cloudflare D1 stores tenant/auth metadata, quota, corpus pointer and expiry,
SHA-256 query digest, and a bounded result summary. It does not store the raw
file body or raw query text in run history. The private runtime stores the
isolated parsed corpus until deletion or expiry.

## Compatibility aliases

`POST /api/ingest` and `POST /api/query` currently map to the authenticated trial
operations. They are not anonymous upload or query routes.
