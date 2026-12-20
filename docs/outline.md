# Outline

Learning plan for this repo, mapped to the goals in [about.md](./about.md). Each phase is a small, shippable slice: the `server/` (FastAPI) and `web/` (React + TS) apps are the playground.

Work top to bottom. Tick items off as we go, and add new ideas at the bottom.

## 0. Baseline

Goal: a chat request flows end to end, no AI yet.

- [ ] Add `POST /api/chat` to `server/main.py` that echoes the user message.
- [ ] Add a chat panel in `web/src/App.tsx` that calls it.
- [ ] Add request IDs and structured logs (method, path, duration, request ID).

## 1. Reliable AI features (TypeScript / Python)

Goal: call a real model and handle the messy parts.

- [ ] Add a provider client (NVIDIA endpoint from `opencode.jsonc`) reading `NVIDIA_API_KEY` from env.
- [ ] Implement timeouts, retries with backoff, and a clear error shape.
- [ ] Add streaming responses (`text/event-stream`) and consume them in React.
- [ ] Add a health/readiness check that reports model connectivity.

## 2. Structured outputs with schemas

Goal: stop parsing free text; make the model return data.

- [ ] Define a Pydantic model (e.g. `WorkshopTopic`) and request JSON output.
- [ ] Validate the response; return a typed error when parsing fails.
- [ ] Mirror the schema in TS with Zod and validate on the client.
- [ ] Build one feature that needs structure (e.g. "extract tasks from a note").

## 3. Automated evals in CI

Goal: know when a change makes the AI worse.

- [ ] Create `evals/cases.jsonl` with 10–20 input/expected pairs.
- [ ] Write a runner script that calls the model and scores results.
- [ ] Add a GitHub Actions workflow that runs evals on every PR.
- [ ] Fail the build on regressions; store results as an artifact.

## 4. Model comparison: quality, cost, latency

Goal: choose models with evidence, not vibes.

- [ ] Add a model registry/config (name, provider, price per token).
- [ ] Write a benchmark script: latency p50/p95, tokens, estimated cost.
- [ ] Run the same eval set across 2–3 models.
- [ ] Publish a markdown report and pick a default with documented trade-offs.

## 5. Context engineering, routing, observability

Goal: control what the model sees and what it costs.

- [ ] Build a prompt template: system prompt, few-shot examples, context budget.
- [ ] Add context trimming/summarization for long conversations.
- [ ] Implement a simple router: cheap model for easy tasks, strong model for hard ones.
- [ ] Log tokens, latency, cost, and model per request; show them in the UI.
- [ ] Add tracing (OpenTelemetry or a simple span log) across server and client.

## 6. Guardrails and prompt injection

Goal: assume the input is hostile.

- [ ] Add input limits (length, rate) and sanitization.
- [ ] Write red-team cases in `evals/`: instruction override, data exfiltration, jailbreaks.
- [ ] Add output filtering / allowlists where the app takes actions.
- [ ] Restrict tool/function calls with an explicit permission list.
- [ ] Document a threat model in `docs/`.

## Ideas / next steps

- [ ] Example: draft the workshop outline
