---
slug: "dots-and-codex-agent-workflow-setup"
title: "Dots and Codex Agent Workflow Setup"
media_type: "video"
model: "gpt-astra"
model_name: "GPT-6 Astra"
provider: "OpenAI"
categories: []
featured: false
ahaprompt_url: "https://ahaprompt.app/prompt/dots-and-codex-agent-workflow-setup?utm_source=github&utm_medium=awesome-ai-prompts"
source_url: "https://x.com/mika_systems/status/2106489337278034275"
created_at: "2026-10-04"
---

[← Back to Home](../../../README.md) · [More GPT-6 Astra Prompts](../../../models/gpt-astra.md)

# Dots and Codex Agent Workflow Setup

[![Try in Molyin](https://img.shields.io/badge/⚡_Try_This_Prompt_in_Molyin-6D28D9?style=for-the-badge)](https://molyin.com/try?type=video&prompt=Set+up+this+Dots+%2B+Codex+workflow+for+my+current+project%3A%0A%0A1.+Have+Codex+inspect+%7E%2F.codex%2Fagents+and+.codex%2Fagents+for+explorer%2C+researcher+and+worker+roles.+Read+the+applicable+AGENTS.md+instructions.+Reuse+compatible+agents%3B+list+conflicting+instructions+and+pinned+models+before+proposing+replacements.%0A%0A2.+Draft+valid+TOML+files+only+for+missing+roles%2C+including+name%2C+description+and+developer_instructions%3A%0A%0A%3E+explorer%3A+gpt-6-luna%2C+medium+effort+%E2%86%92+trace+relevant+files%2C+callers+and+existing+tests%3B+no+edits%0A%3E+researcher%3A+gpt-6-luna%2C+medium+effort+%E2%86%92+check+documentation+and+API+constraints%3B+no+edits%0A%3E+worker%3A+gpt-6.1-sol%2C+medium+effort+%E2%86%92+make+scoped+changes+and+run+targeted+tests%0A%0A3.+Draft+model+%3D+%27gpt-6.1-sol%27+and+model_reasoning_effort+%3D+%27high%27+in+%7E%2F.codex%2Fconfig.toml.+Check+overrides+%28project+config%2C+active+profiles%2C+shell+aliases%2C+launch+flags%2C+task+settings%2C+agents.default_subagent_model+and+agents.default_subagent_reasoning_effort%29.+Report+conflicts+without+changing+them.%0A%0A4.+Draft+one+workflow+rule+in+AGENTS.md%3A+delegate+independent+investigations+to+explorer+and+researcher%2C+give+worker+their+findings%2C+and+return+checkpoints+before+major+implementation%2C+after+a+repeated+failure+and+before+completion.+Review+those+checkpoints+yourself%2C+then+send+the+same+Codex+task+a+revised+plan%2C+a+targeted+investigation+or+remaining+corrections.%0A%0AShow+all+proposed+changes+as+diffs+first.+Apply+nothing+until+I+approve.+After+approval%2C+verify+the+roles+load+with+the+intended+models.+Preserve+existing+permissions%3B+do+not+merge+or+deploy.&ref=github_prompts&utm_source=github&utm_medium=awesome-ai-prompts&utm_campaign=prompt-gpt-astra) [![AhaPrompt](https://img.shields.io/badge/▶_Watch_HD_Video_on_AhaPrompt-111827?style=for-the-badge)](https://ahaprompt.app/prompt/dots-and-codex-agent-workflow-setup?utm_source=github&utm_medium=awesome-ai-prompts)

## Preview

<a href="https://ahaprompt.app/prompt/dots-and-codex-agent-workflow-setup?utm_source=github&utm_medium=awesome-ai-prompts"><img src="https://cdn.ahaprompt.app/harvest-media/import-1791086868596-vlwnwq.jpg" width="520" alt="Dots and Codex Agent Workflow Setup" /></a>

> 🎬 Video preview (0:30). [Watch full HD video on AhaPrompt](https://ahaprompt.app/prompt/dots-and-codex-agent-workflow-setup?utm_source=github&utm_medium=awesome-ai-prompts) or use the **Try This Prompt in Molyin** button above.

## Prompt

```text
Set up this Dots + Codex workflow for my current project:

1. Have Codex inspect ~/.codex/agents and .codex/agents for explorer, researcher and worker roles. Read the applicable AGENTS.md instructions. Reuse compatible agents; list conflicting instructions and pinned models before proposing replacements.

2. Draft valid TOML files only for missing roles, including name, description and developer_instructions:

> explorer: gpt-6-luna, medium effort → trace relevant files, callers and existing tests; no edits
> researcher: gpt-6-luna, medium effort → check documentation and API constraints; no edits
> worker: gpt-6.1-sol, medium effort → make scoped changes and run targeted tests

3. Draft model = 'gpt-6.1-sol' and model_reasoning_effort = 'high' in ~/.codex/config.toml. Check overrides (project config, active profiles, shell aliases, launch flags, task settings, agents.default_subagent_model and agents.default_subagent_reasoning_effort). Report conflicts without changing them.

4. Draft one workflow rule in AGENTS.md: delegate independent investigations to explorer and researcher, give worker their findings, and return checkpoints before major implementation, after a repeated failure and before completion. Review those checkpoints yourself, then send the same Codex task a revised plan, a targeted investigation or remaining corrections.

Show all proposed changes as diffs first. Apply nothing until I approve. After approval, verify the roles load with the intended models. Preserve existing permissions; do not merge or deploy.
```

## Metadata

- **Model:** [GPT-6 Astra](../../../models/gpt-astra.md) (OpenAI)
- **Media Type:** `video`
- **Full Page:** [AhaPrompt](https://ahaprompt.app/prompt/dots-and-codex-agent-workflow-setup?utm_source=github&utm_medium=awesome-ai-prompts)
- **Original Source:** https://x.com/mika_systems/status/2106489337278034275
