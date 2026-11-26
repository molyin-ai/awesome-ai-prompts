---
slug: "codex-multi-agent-setup-rebuild-prompt-gpt-astra"
title: "Codex Multi-Agent Setup Rebuild Prompt"
media_type: "video"
model: "gpt-astra"
model_name: "GPT-6 Astra"
provider: "OpenAI"
categories: ["digital-art", "minimalist", "realistic"]
featured: false
ahaprompt_url: "https://ahaprompt.app/prompt/codex-multi-agent-setup-rebuild-prompt-gpt-astra?utm_source=github&utm_medium=awesome-ai-prompts"
source_url: "https://x.com/polydao/status/2106622343070326986"
created_at: "2026-10-06"
---

[← Back to Home](../../../README.md) · [More GPT-6 Astra Prompts](../../../models/gpt-astra.md)

# Codex Multi-Agent Setup Rebuild Prompt

[![Try in Molyin](https://img.shields.io/badge/⚡_Try_This_Prompt_in_Molyin-6D28D9?style=for-the-badge)](https://molyin.com/try?type=video&prompt=Rebuild+my+Codex+setup+around+this+tree.%0A%0A1.+Agents%0A-+scan+%7E%2F.codex%2Fagents+and+.codex%2Fagents+for+anything+that+already+fits+explorer%2C+worker+or+researcher%0A-+draft+TOML+only+for+missing+roles%3A+explorer+and+researcher+on+gpt-6-luna%2C+worker+on+gpt-6.1-sol%2C+all+at+model_reasoning_effort+medium%0A-+explorer+and+researcher+get+a+read-only+sandbox%2C+only+worker+can+write%0A-+skip+agents+pinned+to+another+model+and+list+them%0A%0A2.+Architect%0A-+add+an+architect+on+gpt-6-astra%2C+model_reasoning_effort+high%2C+read-only+sandbox%0A-+its+only+jobs%3A+review+plans%2C+repeated+errors+and+finished+work%0A-+feed+it+the+plan%2C+the+diff+and+the+failing+log%2C+never+the+full+transcript%0A-+force+one+output+shape%3A+verdict+%28proceed+%2F+revise+%2F+stop%29%2C+top+3+risks%2C+one+cheaper+path%2C+under+200+words%0A-+cap+it+at+3+calls+per+task%0A%0A3.+Main+config%0A-+in+%7E%2F.codex%2Fconfig.toml+set+model+to+gpt-6.1-sol%2C+model_reasoning_effort+to+high%2C+approvals_reviewer+to+auto_review%0A%0A4.+Overrides%0A-+find+anything+that+would+beat+this%3A+active+profiles%2C+flags+in+shell+aliases%2C+agents.default_subagent_model%0A-+report+it%2C+change+nothing%0A%0A5.+Rules%0A-+add+to+the+AGENTS+file+in+the+repo+root%3A+spawn+the+architect+before+a+large+plan%2C+when+the+same+error+signature+shows+up+twice%2C+and+before+calling+a+long+task+done%0A-+log+every+architect+call+with+its+trigger+and+verdict+to+.codex%2Farchitect-log.jsonl%0A%0ACheck+that+every+TOML+file+parses%2C+then+show+me+all+changes+as+one+diff.+No+edits+until+I+say+go.&ref=github_prompts&utm_source=github&utm_medium=awesome-ai-prompts&utm_campaign=prompt-gpt-astra) [![AhaPrompt](https://img.shields.io/badge/▶_Watch_HD_Video_on_AhaPrompt-111827?style=for-the-badge)](https://ahaprompt.app/prompt/codex-multi-agent-setup-rebuild-prompt-gpt-astra?utm_source=github&utm_medium=awesome-ai-prompts)

## Preview

<a href="https://ahaprompt.app/prompt/codex-multi-agent-setup-rebuild-prompt-gpt-astra?utm_source=github&utm_medium=awesome-ai-prompts"><img src="https://cdn.ahaprompt.app/harvest-media/import-1791259381384-0b7mkn.jpg" width="520" alt="Codex Multi-Agent Setup Rebuild Prompt" /></a>

> 🎬 Video preview (0:24). [Watch full HD video on AhaPrompt](https://ahaprompt.app/prompt/codex-multi-agent-setup-rebuild-prompt-gpt-astra?utm_source=github&utm_medium=awesome-ai-prompts) or use the **Try This Prompt in Molyin** button above.

## Prompt

```text
Rebuild my Codex setup around this tree.

1. Agents
- scan ~/.codex/agents and .codex/agents for anything that already fits explorer, worker or researcher
- draft TOML only for missing roles: explorer and researcher on gpt-6-luna, worker on gpt-6.1-sol, all at model_reasoning_effort medium
- explorer and researcher get a read-only sandbox, only worker can write
- skip agents pinned to another model and list them

2. Architect
- add an architect on gpt-6-astra, model_reasoning_effort high, read-only sandbox
- its only jobs: review plans, repeated errors and finished work
- feed it the plan, the diff and the failing log, never the full transcript
- force one output shape: verdict (proceed / revise / stop), top 3 risks, one cheaper path, under 200 words
- cap it at 3 calls per task

3. Main config
- in ~/.codex/config.toml set model to gpt-6.1-sol, model_reasoning_effort to high, approvals_reviewer to auto_review

4. Overrides
- find anything that would beat this: active profiles, flags in shell aliases, agents.default_subagent_model
- report it, change nothing

5. Rules
- add to the AGENTS file in the repo root: spawn the architect before a large plan, when the same error signature shows up twice, and before calling a long task done
- log every architect call with its trigger and verdict to .codex/architect-log.jsonl

Check that every TOML file parses, then show me all changes as one diff. No edits until I say go.
```

## Metadata

- **Model:** [GPT-6 Astra](../../../models/gpt-astra.md) (OpenAI)
- **Media Type:** `video`
- **Categories:** `Digital Art`, `Minimalist`, `Realistic`
- **Full Page:** [AhaPrompt](https://ahaprompt.app/prompt/codex-multi-agent-setup-rebuild-prompt-gpt-astra?utm_source=github&utm_medium=awesome-ai-prompts)
- **Original Source:** https://x.com/polydao/status/2106622343070326986
