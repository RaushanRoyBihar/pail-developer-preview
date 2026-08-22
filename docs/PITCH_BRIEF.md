# PAIL Pitch Brief

## One sentence

PAIL is an evidence runtime between retrieval and generation that verifies which
records belong together, exposes contradictions, and stops unsupported AI
answers before a model speaks.

## Thirty-second explanation

A vector database is good at finding information that looks similar. In
payments, operations, policy, and other record-heavy workflows, similarity is
not enough: the transaction ID, customer relationship, timestamp, source, and
state must agree. PAIL keeps the existing retriever and model, checks the
candidate evidence, then returns a verified packet, a visible conflict, or an
honest refusal. The LLM is optional and never receives evidence authority.

## What is different

- It separates candidate retrieval from evidence authority.
- It prioritizes exact identity and typed relations over vague similarity.
- It makes conflict and missing evidence first-class outputs.
- It can make bounded decisions without an LLM.
- It preserves provenance and measures the exact packet sent downstream.
- It can operate locally for offline or data-residency-sensitive workflows.

## What not to claim

- Do not say PAIL eliminates every hallucination.
- Do not say synthetic benchmarks prove customer production performance.
- Do not say citation checking proves every generated sentence is true.
- Do not say Panini grammar replaces multilingual semantic models.
- Do not claim certification, customer deployment, or production SLA.

## Best evaluation ask

"Give us one workflow where your current RAG joins the wrong entity, hides a
source conflict, or answers when evidence is absent. Provide held-out labeled
questions. We will compare your current path with the same path plus PAIL on
wrong releases, retained answer coverage, conflict recall, latency, and tokens."

## Who to contact first

- RAG or agent platform teams with record-level retrieval failures.
- Payment, support, or operations teams investigating transaction timelines.
- Teams running local or air-gapped assistants over structured evidence.
- AI governance teams that need machine-readable release/refusal decisions.
- System integrators building customer-specific RAG pipelines.

## Position beside orchestration platforms

PAIL is not another agent framework or observability dashboard. LangChain-style
frameworks can orchestrate retrieval, tools, and models; observability products
can trace and evaluate runs. PAIL is the evidence decision step inside that
flow: retriever output enters, a typed evidence decision leaves.
