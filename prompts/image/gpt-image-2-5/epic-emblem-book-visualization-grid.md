---
slug: "epic-emblem-book-visualization-grid"
title: "Epic Emblem Book Visualization Grid"
media_type: "image"
model: "gpt-image-2-5"
model_name: "GPT Image 2.5"
provider: "OpenAI"
categories: ["historical", "mythology", "poster"]
featured: false
ahaprompt_url: "https://ahaprompt.app/prompt/epic-emblem-book-visualization-grid?utm_source=github&utm_medium=awesome-ai-prompts"
source_url: "https://x.com/Gdgtify/status/2109963609497329833"
created_at: "2026-10-16"
---

[← Back to Home](../../../README.md) · [More GPT Image 2.5 Prompts](../../../models/gpt-image-2-5.md)

# Epic Emblem Book Visualization Grid

[![Try in Molyin](https://img.shields.io/badge/⚡_Try_This_Prompt_in_Molyin-6D28D9?style=for-the-badge)](https://molyin.com/try?type=image&model=gpt-image-2-5-flare&prompt=2x2+grid%2C+do+this+for+shahnameh+and+non-copyrighted+public+space+books%3A+WITH%0Ainput%28work%29+AS+%28+VALUES+%28%3AWORK%29+%29%2C%0Aspec+AS+%28+SELECT+title%28work%29+tt%2C+iconic_figure%28work%29+fg%2C+integration_mode%28work%29+md%2C%0A+++++++++++++++++negative_lines%28work%29+ng%2C+caption%28work%29+cp+FROM+input+%29%2C%0Amark+AS+%28+SELECT+fuse%28fg%2C+tt%2C+md%29+AS+m+FROM+spec+%29%0A%0ASELECT+emblem_render%28+m%2C+carve_negatives%28m%2C+ng%29%2C+ink%3D%3E%27black%27%2C+ground%3D%3E%27neutral%27%2C+caption%3D%3Eserif_caps%28cp%29+%29%0A+++++++AS+epic_emblem%0AFROM+spec%2C+mark%0A--+E%E2%82%81%3A+CHECK+%28+integration+mode+applied+AND+connected%28S+%E2%88%AA+W%29+%3D+1+%29%0A--+E%E2%82%82%3A+CHECK+%28+figure+iconic+of+work+AND+heraldic+pose+%29%0A--+E%E2%82%83%3A+CHECK+%28+binary+ink+AND+negative+lines+interior+%29%0A--+E%E2%82%84%3A+CHECK+%28+word+legible+AND+silhouette+coherent+%29%0A--+E%E2%82%85%3A+CHECK+%28+serif+caps+caption+AND+neutral+ground+%29%0A--+forbidden+rows+%28word+beside+figure+%2F+generic+figure+%2F+gray+%2F+illegible+%2F+no+caption%29+violate+CHECKs%0A%3B&ref=github_prompts&utm_source=github&utm_medium=awesome-ai-prompts&utm_campaign=prompt-gpt-image-2-5) [![AhaPrompt](https://img.shields.io/badge/▶_View_Details_on_AhaPrompt-111827?style=for-the-badge)](https://ahaprompt.app/prompt/epic-emblem-book-visualization-grid?utm_source=github&utm_medium=awesome-ai-prompts)

## Preview

<a href="https://ahaprompt.app/prompt/epic-emblem-book-visualization-grid?utm_source=github&utm_medium=awesome-ai-prompts"><img src="https://cdn.ahaprompt.app/harvest-media/import-1792125665567-elmrzq.jpg" width="520" alt="Epic Emblem Book Visualization Grid" /></a>

## Prompt

```text
2x2 grid, do this for shahnameh and non-copyrighted public space books: WITH
input(work) AS ( VALUES (:WORK) ),
spec AS ( SELECT title(work) tt, iconic_figure(work) fg, integration_mode(work) md,
                 negative_lines(work) ng, caption(work) cp FROM input ),
mark AS ( SELECT fuse(fg, tt, md) AS m FROM spec )

SELECT emblem_render( m, carve_negatives(m, ng), ink=>'black', ground=>'neutral', caption=>serif_caps(cp) )
       AS epic_emblem
FROM spec, mark
-- E₁: CHECK ( integration mode applied AND connected(S ∪ W) = 1 )
-- E₂: CHECK ( figure iconic of work AND heraldic pose )
-- E₃: CHECK ( binary ink AND negative lines interior )
-- E₄: CHECK ( word legible AND silhouette coherent )
-- E₅: CHECK ( serif caps caption AND neutral ground )
-- forbidden rows (word beside figure / generic figure / gray / illegible / no caption) violate CHECKs
;
```

## Metadata

- **Model:** [GPT Image 2.5](../../../models/gpt-image-2-5.md) (OpenAI)
- **Media Type:** `image`
- **Categories:** `Historical`, `Mythology`, `Poster`
- **Full Page:** [AhaPrompt](https://ahaprompt.app/prompt/epic-emblem-book-visualization-grid?utm_source=github&utm_medium=awesome-ai-prompts)
- **Original Source:** https://x.com/Gdgtify/status/2109963609497329833
