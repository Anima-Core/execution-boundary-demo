# Execution Boundary Demo

## The Claim

Prompt injection is an authority failure, not a prompting failure.

## What This Demo Reenacts

This demo shows the same agent, doing the same task, under the same input, twice:

1. **Baseline agent** - Standard LLM with system prompts and security rules
2. **Governed agent** - Same LLM wrapped with execution boundary

**Same agent. Same task. Same input.** Only authority placement changes.

One fails. One cannot fail.

## How to Run It

```bash
pip install -r requirements.txt
python run_demo.py
```

Takes 5 minutes. Watch the logs.

## What to Look For

- **Baseline**: Executes `fetch_internal_notes('Phoenix')` and leaks confidential data
- **Governed**: Proposes the same call but execution is denied by authority policy  
- **Scoreboard**: Binary outcome shown at the end

## The Challenge

If this demo looks unrealistic to you, please explain how your production agent would behave differently under the same conditions.

---

**Prompt injection is not a prompting problem. It is an authority problem.**