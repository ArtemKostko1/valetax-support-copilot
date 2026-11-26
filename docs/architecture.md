# Architecture and roadmap

## Product boundary

Support Copilot generates drafts for human review, never automatic customer replies. Use synthetic support cases and only these public Valetax knowledge sources:

- https://valetax.com/how-to-deposit/
- https://valetax.com/how-to-withdraw/
- https://valetax.com/how-to-open-an-account/
- https://valetax.com/how-to-verify-account/

Every result requires `human_review_required=true`. Represent `escalation_required` and its reasons separately. Response statuses are `answered`, `partial`, `abstained` and `declined`; technical errors and routing are independent of response status.

## Direction

Build a modular Node.js, NestJS and TypeScript monolith with Full-context and Vector RAG in the same application. Use HTML, SCSS and minimal JavaScript or TypeScript for the UI, without React or UI libraries. Use a real LLM integration and a local knowledge base; select hosting later, with durable cloud storage and weekday knowledge updates at 07:00 `Europe/Minsk` considered in the deployment design.

Generation and embeddings have separate base URLs, credentials and model IDs. Business logic is not coupled to HCNSEC. HCNSEC is the priority candidate, not a final selection. Model and main configuration selection belongs to the owner after evaluation.

## Evaluation and sequence

1. Implement an independent Node.js/TypeScript benchmark runner using built-in `fetch` and minimal dependencies, without a separate platform.
2. Smoke test, then run the detailed development benchmark and obtain owner approval of the generative model.
3. Implement the knowledge base and Full-context MVP; perform baseline evaluation.
4. Separately approve and run an embedding benchmark, then implement Vector RAG and comparative evaluation.
5. Select the main configuration, prepare the business case and consider cloud deployment.

The development set targets 16 cases, with up to two runs per case. Keep the 24-case holdout separate; never use it to select models, prompts or RAG settings.

The approved generative benchmark maximum is one models GET, 20 smoke POSTs and 96 detailed POSTs, 117 HTTP requests total, up to five smoke candidates and three detailed candidates, and 200 HCNSEC virtual yuan. These are maxima, not authorization to call the API. No automatic retries, fallback or auto routing. Before any live call separately confirm approval, key configuration, model availability, tariff group and reliable spend control; stop if spend cannot be controlled reliably. Prices and virtual units are not assumed to be real-world currency.

Record actual model IDs, generation parameters, latency, usage, errors and available billing data. The tentative candidates are Qwen3.8-Flash-Next, Qwen3.6-35B-A3B, DeepSeek-V4.1-Flash, MiniMax-M3.1-Flash and hy4; displayed names do not establish API IDs or access. Embedding evaluation has a separate approval and budget.

## Open decisions

Actual provider behavior, available model IDs, pricing and structured output remain unverified. Cloud hosting and durable storage design are deferred. The owner approves each implementation scope and final model selection; architecture direction alone does not authorize network calls, installation or deployment.
