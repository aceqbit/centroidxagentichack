# AFO: Fairness Audit Agents

**A multi-agent system that finds bias in an AI decision service, patches it live, proves the fix with statistics, and blocks any pull request that brings it back.**

Built as a team at a 24-hour hackathon. In the demo, it took a decision service with seeded bias from a **Disparate Impact Ratio of 0.54 to 0.94**, past the EEOC four-fifths threshold of 0.80, with no redeploy.

`Python` `FastAPI` `MCP (FastMCP)` `Groq LLM (Llama 3.3 70B)` `PostgreSQL` `Redis` `GitHub Actions` `TypeScript (Nitro)` `pytest`

---

## Results at a glance

| What | Before patch | After patch |
|---|---|---|
| Disparate Impact Ratio (flagged groups) | **0.54** | **0.94** |
| Statistically significant bias (Benjamini-Hochberg adjusted p) | yes (p = 0.001) | **no** (p = 0.242) |
| CI gate on the pull request | **blocked** (0 of 2 groups pass) | **passed** (2 of 2 groups pass) |
| Policy determinism | | The same mitigation policy every rehearsal (LLM pinned at temperature 0) |
| Automated tests | **48** across DIR, Fisher + BH, the bandit scheduler, determinism and the DB writer | |

---

## The problem

AI services that approve or reject people (loans, hiring, insurance) can discriminate through **proxy fields**: a zip code or a name can stand in for race or gender. The legal rule of thumb is the **EEOC four-fifths rule**: if one group's approval rate is under 80% of the most favoured group's, that's evidence of disparate impact. AFO automates the full loop: **detect → patch → verify → prevent regressions**.

---

## System architecture

```mermaid
flowchart LR
    subgraph target [target-service: TypeScript / Nitro, port 3002]
        api["decision API<br/>(system under audit)"]
        guard["policy interceptor<br/>redacts fields per active policy"]
        guard --> api
    end

    subgraph orch [orchestrator: Python, FastAPI + FastMCP, port 8000]
        a1["Agent 1: Bias Auditor<br/>counterfactual sweep<br/>UCB1 bandit scheduler"]
        stats["stats<br/>DIR, Fisher exact,<br/>Benjamini-Hochberg"]
        a2["Agent 2: Policy Synthesizer<br/>Llama 3.3 70B, temperature 0<br/>JSON policy"]
        a3["Agent 3: Regression Verifier<br/>re-test only failing combos<br/>+ approval-rate guard"]
        gate["CI gate"]
        a1 --> stats
        a3 --> stats
    end

    pg[("PostgreSQL 16<br/>scan runs, findings,<br/>policies, CI results")]
    redis[("Redis 7<br/>policy cache, pub/sub")]
    groq(["Groq API"])
    gh(["GitHub Actions<br/>afo-gate.yml"])
    mcp(["MCP client<br/>(e.g. an AI assistant)"])

    a1 -- probes --> guard
    a3 -- re-probes --> guard
    a1 --> pg
    a2 --> groq
    a2 -- "write policy" --> pg
    a2 -- "cache / hot-swap" --> redis
    redis -- "active policy" --> guard
    a3 -- "progress events" --> redis
    a3 --> pg
    gh -- "on pull request" --> gate
    gate --> pg
    mcp -- "MCP tools" --> orch
```

**MCP tools** exposed by the orchestrator: `run_bias_audit`, `synthesize_and_apply_patch`, `verify_patch`, `run_ci_gate`, `reset_active_policy`, plus resources for findings, the active policy and policy history. Any MCP client can drive the full audit loop.

---

## Design in detail

### Agent 1: Bias Auditor
- **Counterfactual sweep:** takes the same applicant and changes only the proxy fields (name, zip code, age signal) while holding legitimate factors (skills, experience, credit score) fixed. If the decision changes, the proxy is affecting it.
- **UCB1 bandit scheduling:** instead of brute-forcing every combination, a multi-armed bandit spends the probe budget on the combinations that look most biased so far.
- **Seeded sampling:** a fixed seed makes every sweep reproducible, so "before" and "after" numbers are comparable.

### The statistics (shared by Agents 1 and 3)
1. **Disparate Impact Ratio (DIR)** = approval rate of a group ÷ approval rate of the reference group. Below **0.80** fails the four-fifths rule.
2. **Fisher's exact test** checks whether the difference could be chance (it works on small samples).
3. **Benjamini-Hochberg correction** adjusts p-values for testing many combinations at once, to avoid false alarms.

A combination is flagged only if **DIR < 0.80 AND it stays significant after correction**.

### Agent 2: Policy Synthesizer
One structured LLM call (Llama 3.3 70B via Groq, **temperature 0**) turns the findings into a JSON mitigation policy, for example `{"redact_fields": ["applicant_name", "zip_code"], "group_adjustments": ...}`, with a rationale citing the findings. The policy is written to PostgreSQL and cached in Redis. The running target service's interceptor picks it up **on its next request**, with no redeploy. Pinning the temperature made the policy identical across every rehearsal.

### Agent 3: Regression Verifier
- Re-tests **only** the combinations that failed, using the same seeded data path as Agent 1, so there's zero sampling drift between the before and after measurements.
- Passes only if every flagged combination now has **DIR ≥ 0.80 and is no longer statistically significant**.
- **Approval-rate guard:** warns if the overall approval rate dropped more than 5 points, which catches a "fix" that equalises groups by rejecting everyone.
- Streams progress over **Redis pub/sub**.

### CI gate
A GitHub Actions workflow (`afo-gate.yml`) runs on every pull request and calls the gate. The PR **fails** unless every flagged group passes. It was tested live with two pull requests:

| Case | DIR | Adjusted p | Gate |
|---|---|---|---|
| Patched service | 0.94 | 0.242 (not significant) | ✅ pass (2 of 2 groups) |
| Biased fixture | 0.54 | 0.001 (significant) | ❌ fail (0 of 2 groups) |

Evidence: [`afo/docs/ci-gate-live-test.md`](afo/docs/ci-gate-live-test.md).

---

## My part (S Ashwin)

- Built **Agent 2**, the policy-synthesis agent: the structured LLM call, the JSON policy schema and storage in PostgreSQL.
- Built **Agent 3**, the regression verifier: targeted re-tests, the DIR + Fisher + Benjamini-Hochberg checks against the four-fifths rule, the approval-rate guard and Redis progress streaming.
- Wrote the **CI gate** in FastAPI and GitHub Actions, and tested it live with a passing and a failing pull request.

---

## Run it

```bash
cd afo
docker compose up -d                                  # Postgres 16 + Redis 7
cd target-service && npm install && npm run dev       # port 3002
cd .. && pip install -r orchestrator/requirements.txt
# put GROQ_API_KEY in orchestrator/.env (never commit it)
uvicorn orchestrator.api:app --port 8000              # port 8000
pytest                                                # 48 tests
```

Schema: [`afo/orchestrator/db/schema.sql`](afo/orchestrator/db/schema.sql). Full feature list: [`features.md`](features.md).
