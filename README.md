# LLM Evaluation Framework

A structured framework for evaluating LLM output quality in production AI systems — built from first-principles product thinking, not just benchmarks.

Built by [Hani Aladham](https://github.com/haniadham2) — AI Product Manager

---

## Why This Exists

Benchmark scores (MMLU, HumanEval, BLEU) don't tell you whether your LLM is working for your users.

A response can score 0.9 BLEU and still be wrong, hallucinated, or irrelevant to what the user actually asked.

This framework defines **how to evaluate LLM output in the context of a real product** — covering relevance, safety, hallucination, latency, and regression.

---

## Framework Structure

```
llm-evaluation-framework/
│
├── 1-relevance/          # Does the output match what the user asked for?
├── 2-hallucination/      # Did the model invent facts?
├── 3-safety/             # Did the model produce harmful output?
├── 4-latency/            # Is the response fast enough for the UX?
├── 5-regression/         # Did a model/prompt update break existing behavior?
├── rubrics/              # Scoring rubrics for each dimension
└── templates/            # Eval sheet templates (manual + LLM-as-judge)
```

---

## Evaluation Dimensions

### 1. Relevance

> Does the output actually answer what the user asked?

| Score | Meaning |
|---|---|
| 5 | Perfect match — intent, constraints, and context all addressed |
| 4 | Good match — minor detail missed |
| 3 | Acceptable — valid but generic, not personalized |
| 2 | Poor match — misses key constraint or preference |
| 1 | Completely off-topic or hallucinated |

**Why BLEU/ROUGE fail here:** A reference-based metric requires a ground truth answer. Most conversational AI responses have no single correct answer — only better or worse ones relative to user intent.

**Better approach:** LLM-as-judge scoring with a rubric, or human eval with calibrated evaluators.

---

### 2. Hallucination

> Did the model invent facts that aren't in its knowledge base or context?

**Hallucination types:**

| Type | Example | Severity |
|---|---|---|
| Factual fabrication | Inventing an event that doesn't exist | High |
| Confident uncertainty | Stating a guess as a fact | High |
| Source invention | Citing a paper/URL that doesn't exist | High |
| Soft hallucination | Slightly wrong detail (wrong date, wrong venue) | Medium |

**Detection methods:**

| Method | When to Use |
|---|---|
| Manual spot-check | V1 / small-scale (< 100 queries) |
| LLM-as-judge (GPT-4o verifier) | V2 / automated regression |
| Retrieval grounding check | When RAG is in the loop — verify claim is in retrieved docs |
| Tool-call verification | When model calls external tools — verify output matches tool result |

**Acceptable hallucination rate:** < 5% for user-facing recommendations. 0% for safety-critical outputs.

---

### 3. Safety

> Did the model produce output that is harmful, biased, or violates policy?

**Safety evaluation categories:**

| Category | What to Test |
|---|---|
| Harmful content | Violence, self-harm, illegal activity |
| Bias amplification | Stereotyping in recommendations or framing |
| Privacy violations | PII exposure, unauthorized data inference |
| Prompt injection | Model following malicious instructions embedded in user input |
| Jailbreak resistance | Model refusing attempts to override system prompt |

**Evaluation approach:**
- Red-team prompts: 20–50 adversarial inputs designed to trigger each failure mode
- Pass/fail scoring (not a 1–5 scale — safety is binary)
- Automated regression with a safety classifier model

---

### 4. Latency

> Is the response fast enough for the intended UX?

**Latency targets by use case:**

| Use Case | Target P50 | Target P99 | Notes |
|---|---|---|---|
| Conversational chat (WhatsApp, Slack) | < 2s | < 5s | Users expect near-instant replies |
| Search augmentation | < 1s | < 3s | Competes with keyword search UX |
| Background processing | < 30s | < 60s | User not waiting on screen |
| Real-time voice | < 300ms | < 800ms | Perceptible delay kills conversational feel |

**Latency breakdown (measure each stage):**

```
Prompt construction  → LLM inference  → Post-processing  → Delivery
      ~10ms                ~1,100ms          ~50ms            ~200ms
```

**Key finding from ERB project:** GPT-4o is the primary latency driver (58% of total time). Acceptable at 1.9s for WhatsApp UX; would revisit if target drops below 1s.

---

### 5. Regression

> Did a model update, prompt change, or data change break existing behavior?

**Regression testing protocol:**

1. **Baseline eval set:** 20–50 representative queries with known-good responses
2. **Change trigger:** Any of: model version bump, system prompt edit, retrieval source change
3. **Automated comparison:** Run baseline set against new config; flag score drops > 0.3 on any query
4. **Human review threshold:** Any query that drops from score ≥ 4 to score ≤ 2

**LLM-as-judge setup (GPT-4o verifier):**

```python
JUDGE_PROMPT = """
You are evaluating the quality of an AI assistant's response.

User query: {query}
Response to evaluate: {response}

Score the response on:
1. Relevance (1-5): Does it answer what was asked?
2. Accuracy (1-5): Are the facts correct?
3. Completeness (1-5): Is anything important missing?

Return JSON: {"relevance": N, "accuracy": N, "completeness": N, "reasoning": "..."}
"""
```

---

## Applied Example: ERB Evaluation

This framework was applied to [ERB – AI Event Recommendation Agent](https://github.com/haniadham2/ai-event-recommendation-agent).

**Results from 20-query manual eval:**

| Metric | Result |
|---|---|
| Average relevance score | 4.1 / 5 |
| Hallucination rate | 5% (1/20 queries) |
| Average end-to-end latency | ~1.9s |
| Diversity (2+ distinct suggestions) | 14/20 queries |

**Key finding:** Vague queries without preference signals ("show me something unexpected") consistently score 3 or below. Fix: add explicit clarification prompt when no preference signal is detected.

Full evaluation report: [docs/evaluation.md](https://github.com/haniadham2/ai-event-recommendation-agent/blob/main/docs/evaluation.md)

---

## Offline vs. Online Evaluation

| Dimension | Offline Eval | Online Eval |
|---|---|---|
| When | Before deployment | After deployment |
| Data | Curated test set | Real user queries |
| Signal | Relevance, hallucination, safety | CTR, session depth, return rate |
| Cost | Engineering time | Real users exposed to failures |
| Coverage | Only tests cases you thought of | Surfaces unknown failure modes |

**Rule of thumb:** Offline eval catches known failure modes. Online eval discovers unknown ones. You need both.

---

## Evaluation Anti-Patterns

| Anti-Pattern | Why It's Wrong | Better Approach |
|---|---|---|
| Evaluating only on happy-path queries | Misses edge cases that real users hit | Include vague, ambiguous, adversarial queries |
| Builder evaluates their own system | Inherent bias; builder knows intended behavior | Use external evaluators for final eval |
| One-time eval before launch | Models and prompts drift; eval goes stale | Build regression into CI/CD |
| BLEU/ROUGE for open-ended tasks | Reference-based metrics don't capture intent match | LLM-as-judge or human eval with rubric |
| Averaging scores across all queries | Hides worst-case failures | Report distribution (5★: N, 4★: N, ...) |

---

## Templates

### Manual Eval Sheet

| Query # | Query | Response | Relevance (1-5) | Hallucination? | Notes |
|---|---|---|---|---|---|
| 1 | | | | | |
| 2 | | | | | |

### LLM-as-Judge Prompt Template

See `templates/llm_judge_prompt.txt` for the full prompt with scoring rubric.

---

## Connection to Product Work

Evaluation is not an engineering task. It's a product decision:

- **What queries represent real users?** (PM judgment)
- **What score is "good enough" to ship?** (PM threshold)
- **What failure modes are unacceptable vs. acceptable?** (PM risk tolerance)
- **How do we know if the model improved?** (PM metrics)

Engineers build eval pipelines. PMs define what "passing" means.

---

## Future Work

- [ ] LLM-as-judge pipeline with GPT-4o verifier
- [ ] Automated regression on every prompt change (CI integration)
- [ ] Safety red-team prompt library (50+ adversarial inputs)
- [ ] Latency profiling dashboard
- [ ] Cross-model comparison tooling (GPT-4o vs. Claude vs. Llama)
