---
slug: "codex-hierarchical-subagent-workspace-setup"
title: "Codex Hierarchical Subagent Workspace Setup"
media_type: "video"
model: "gpt-astra"
model_name: "GPT-6 Astra"
provider: "OpenAI"
categories: ["game-assets", "minimalist", "sci-fi"]
featured: false
ahaprompt_url: "https://ahaprompt.app/prompt/codex-hierarchical-subagent-workspace-setup?utm_source=github&utm_medium=awesome-ai-prompts"
source_url: "https://x.com/mirku21/status/2109388663822123043"
created_at: "2026-10-12"
---

[← Back to Home](../../../README.md) · [More GPT-6 Astra Prompts](../../../models/gpt-astra.md)

# Codex Hierarchical Subagent Workspace Setup

[![Try in Molyin](https://img.shields.io/badge/⚡_Try_This_Prompt_in_Molyin-6D28D9?style=for-the-badge)](https://molyin.com/try?type=video&prompt=Configure+my+Codex+workspace+for+hierarchical+model+selection+and+subagents%3A%0A%0A1.+Audit+%7E%2F.codex%2Fagents+and+.codex%2Fagents+for+subagent+profiles+fitting+lead%2C+workers%2C+and+adversary%3A%0A%3E+Give+explorer%2C+worker%2C+and+researcher+model+%3D+%27gpt-6-luna%27%2C+model_reasoning_effort+%3D+%27medium%27%0A%3E+Assign+worker+an+isolated+git+worktree+branch+to+eliminate+concurrent+file+conflicts%0A%3E+Create+.codex%2Fagents%2Fadversary.toml+with+model+%3D+%27gpt-6-astra%27+%28upgradeable+to+%27gpt-6.1-astra%27%29%2C+model_reasoning_effort+%3D+%27high%27%2C+sandbox_mode+%3D+%27read-only%27%0A%0A2.+Configure+model+selection+in+%7E%2F.codex%2Fconfig.toml%3A%0A%5Bsession%5D%0Amodel+%3D+%27gpt-6.1-sol%27%0Amodel_reasoning_effort+%3D+%27high%27%0A%0A%5Bagents%5D%0Adefault_subagent_model+%3D+%27gpt-6-luna%27%0Adefault_subagent_reasoning_effort+%3D+%27medium%27%0Amax_concurrent_threads_per_session+%3D+8%0A%0A3.+Verify+environment+variables+and+routing%3A+check+for+flags+overriding+reasoning+effort+or+disabling+multi-agent+tools.+Report+them%2C+change+nothing%0A%0A4.+Add+automatic+delegation+rules+to+AGENTS.md%3A%0A%3E+Summon+%40+adversary+before+finalizing+multi-file+architecture+plans%0A%3E+Automatically+trigger+%40+adversary+when+a+test+or+compiler+error+repeats+twice%0A%3E+Enforce+%40+adversary+contract+audit+before+declaring+tasks+complete+or+staging+git+commits%0A%0AShow+every+configuration+diff+first.+Do+not+apply+edits+until+confirmed&ref=github_prompts&utm_source=github&utm_medium=awesome-ai-prompts&utm_campaign=prompt-gpt-astra) [![AhaPrompt](https://img.shields.io/badge/▶_Watch_HD_Video_on_AhaPrompt-111827?style=for-the-badge)](https://ahaprompt.app/prompt/codex-hierarchical-subagent-workspace-setup?utm_source=github&utm_medium=awesome-ai-prompts)

## Preview

<a href="https://ahaprompt.app/prompt/codex-hierarchical-subagent-workspace-setup?utm_source=github&utm_medium=awesome-ai-prompts"><img src="https://cdn.ahaprompt.app/harvest-media/import-1791779111645-kuulvg.jpg" width="520" alt="Codex Hierarchical Subagent Workspace Setup" /></a>

> 🎬 Video preview (0:25). [Watch full HD video on AhaPrompt](https://ahaprompt.app/prompt/codex-hierarchical-subagent-workspace-setup?utm_source=github&utm_medium=awesome-ai-prompts) or use the **Try This Prompt in Molyin** button above.

## Prompt

```text
Configure my Codex workspace for hierarchical model selection and subagents:

1. Audit ~/.codex/agents and .codex/agents for subagent profiles fitting lead, workers, and adversary:
> Give explorer, worker, and researcher model = 'gpt-6-luna', model_reasoning_effort = 'medium'
> Assign worker an isolated git worktree branch to eliminate concurrent file conflicts
> Create .codex/agents/adversary.toml with model = 'gpt-6-astra' (upgradeable to 'gpt-6.1-astra'), model_reasoning_effort = 'high', sandbox_mode = 'read-only'

2. Configure model selection in ~/.codex/config.toml:
[session]
model = 'gpt-6.1-sol'
model_reasoning_effort = 'high'

[agents]
default_subagent_model = 'gpt-6-luna'
default_subagent_reasoning_effort = 'medium'
max_concurrent_threads_per_session = 8

3. Verify environment variables and routing: check for flags overriding reasoning effort or disabling multi-agent tools. Report them, change nothing

4. Add automatic delegation rules to AGENTS.md:
> Summon @ adversary before finalizing multi-file architecture plans
> Automatically trigger @ adversary when a test or compiler error repeats twice
> Enforce @ adversary contract audit before declaring tasks complete or staging git commits

Show every configuration diff first. Do not apply edits until confirmed
```

## Metadata

- **Model:** [GPT-6 Astra](../../../models/gpt-astra.md) (OpenAI)
- **Media Type:** `video`
- **Categories:** `Game Assets`, `Minimalist`, `Sci-Fi`
- **Full Page:** [AhaPrompt](https://ahaprompt.app/prompt/codex-hierarchical-subagent-workspace-setup?utm_source=github&utm_medium=awesome-ai-prompts)
- **Original Source:** https://x.com/mirku21/status/2109388663822123043
