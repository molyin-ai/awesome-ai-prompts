---
slug: "sql-style-totem-timeline-t-shirt-mockup"
title: "SQL-style totem timeline t-shirt mockup"
media_type: "image"
model: "nano-banana-2-1"
model_name: "Nano Banana 2.1"
provider: "Google"
categories: ["fashion", "product-photography", "vintage"]
featured: false
ahaprompt_url: "https://ahaprompt.app/prompt/sql-style-totem-timeline-t-shirt-mockup?utm_source=github&utm_medium=awesome-ai-prompts"
source_url: "https://x.com/Gdgtify/status/2112870765314089083"
created_at: "2026-10-22"
---

[← Back to Home](../../../README.md) · [More Nano Banana 2.1 Prompts](../../../models/nano-banana-2-1.md)

# SQL-style totem timeline t-shirt mockup

[![Try in Molyin](https://img.shields.io/badge/⚡_Try_This_Prompt_in_Molyin-6D28D9?style=for-the-badge)](https://molyin.com/try?type=image&model=nano-banana-2-1&prompt=WITH+input%28topic%29+AS+%28VALUES+%28%3ATOPIC%29%29%2C%0Aspec+AS+%28SELECT+chronological_eras%28topic%29+er%2C+mascot%28topic%29+ma%2C+spine_word%28topic%29+sp%2C%0A++++++++++++++++two_inks%28topic%29+ik+FROM+input%29%0ASELECT+tee_mockup%28totem%3D%3Estack%28er%2C+ma%2C+sp%29%2C+inks%3D%3Eik%2C+negative%3D%3E0.5%2C%0A++++++++++++++++++garment%3D%3Efabric_realism%28weave%3D%3ETRUE%29%29+AS+totem_timeline_tee+FROM+spec%0A--+T%E2%82%81%3A+CHECK+%28+tiers+chronological+AND+connected+silhouette+%29%0A--+T%E2%82%82%3A+CHECK+%28+mascot+present+AND+spine+legible+%29%0A--+T%E2%82%83%3A+CHECK+%28+two+inks+AND+negative+%E2%89%88+0.5+%29%0A--+T%E2%82%84%3A+CHECK+%28+garment+mockup+with+weave+%29%0A--+T%E2%82%85%3A+CHECK+%28+era+cues+match+years+%29&ref=github_prompts&utm_source=github&utm_medium=awesome-ai-prompts&utm_campaign=prompt-nano-banana-2-1) [![AhaPrompt](https://img.shields.io/badge/▶_View_Details_on_AhaPrompt-111827?style=for-the-badge)](https://ahaprompt.app/prompt/sql-style-totem-timeline-t-shirt-mockup?utm_source=github&utm_medium=awesome-ai-prompts)

## Preview

<a href="https://ahaprompt.app/prompt/sql-style-totem-timeline-t-shirt-mockup?utm_source=github&utm_medium=awesome-ai-prompts"><img src="https://cdn.ahaprompt.app/harvest-media/import-1792642287694-kybnjz.jpg" width="520" alt="SQL-style totem timeline t-shirt mockup" /></a>

## Prompt

```text
WITH input(topic) AS (VALUES (:TOPIC)),
spec AS (SELECT chronological_eras(topic) er, mascot(topic) ma, spine_word(topic) sp,
                two_inks(topic) ik FROM input)
SELECT tee_mockup(totem=>stack(er, ma, sp), inks=>ik, negative=>0.5,
                  garment=>fabric_realism(weave=>TRUE)) AS totem_timeline_tee FROM spec
-- T₁: CHECK ( tiers chronological AND connected silhouette )
-- T₂: CHECK ( mascot present AND spine legible )
-- T₃: CHECK ( two inks AND negative ≈ 0.5 )
-- T₄: CHECK ( garment mockup with weave )
-- T₅: CHECK ( era cues match years )
```

## Metadata

- **Model:** [Nano Banana 2.1](../../../models/nano-banana-2-1.md) (Google)
- **Media Type:** `image`
- **Categories:** `Fashion`, `Product Photography`, `Vintage`
- **Full Page:** [AhaPrompt](https://ahaprompt.app/prompt/sql-style-totem-timeline-t-shirt-mockup?utm_source=github&utm_medium=awesome-ai-prompts)
- **Original Source:** https://x.com/Gdgtify/status/2112870765314089083
