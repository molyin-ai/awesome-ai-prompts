---
slug: "franchise-dna-gestalt-poster-artwork"
title: "Franchise DNA Gestalt Poster Artwork"
media_type: "image"
model: "nano-banana"
model_name: "Nano Banana"
provider: "Google"
categories: ["minimalist", "poster", "surreal"]
featured: false
ahaprompt_url: "https://ahaprompt.app/prompt/franchise-dna-gestalt-poster-artwork?utm_source=github&utm_medium=awesome-ai-prompts"
source_url: "https://x.com/Gdgtify/status/2090343829610397704"
created_at: "2026-08-21"
---

[← Back to Home](../../../README.md) · [More Nano Banana Prompts](../../../models/nano-banana.md)

# Franchise DNA Gestalt Poster Artwork

[![Try in Molyin](https://img.shields.io/badge/⚡_Try_This_Prompt_in_Molyin-6D28D9?style=for-the-badge)](https://molyin.com/try?type=image&model=nano-banana-2&prompt=create+temp+view+franchise_dna+as%0Aselect%0Ainfer_iconic_character_profile%28%3Afranchise%29+as+profile_mask%2C%0Ainfer_flat_environment%28%3Afranchise%29+as+foreground%2C%0Ainfer_light_color%28%3Afranchise%29+as+light_ink%2C%0Ainfer_dark_color%28%3Afranchise%29+as+dark_ink%3B%0A%0Acreate+temp+view+poster_layers+as%0Aselect%0Alayer1+%3D+render_background%28light_ink%2C+texture%3D%27archival_paper%27%29%2C%0Alayer2+%3D+render_foreground%28foreground%2C+dark_ink%2C+mask%3Dprofile_mask%29%0Afrom+franchise_dna%3B%0A%0A--+gestalt+logic%3A+the+foreground+is+printed+with+the+profile_mask+as+negative+space.%0A--+the+environment%27s+skyline+edge+aligns+exactly+with+the+profile+silhouette.%0A%0Acreate+temp+view+final_poster+as%0Aselect%0Acomposite%28layer1%2C+layer2%2C+mode%3D%27screen_print_overprint%27%29+as+artwork%0Afrom+poster_layers%3B%0A%0Arender+artwork%0Awith+style%3D%27olly_moss_minimalism%2C+gestalt_figure_ground%27%2C%0Aconstraints%3D%27no_gradients%2C+no_3d%2C+no_floating_faces_in_sky%27%3B&ref=github_prompts&utm_source=github&utm_medium=awesome-ai-prompts&utm_campaign=prompt-nano-banana) [![AhaPrompt](https://img.shields.io/badge/▶_View_Details_on_AhaPrompt-111827?style=for-the-badge)](https://ahaprompt.app/prompt/franchise-dna-gestalt-poster-artwork?utm_source=github&utm_medium=awesome-ai-prompts)

## Preview

<a href="https://ahaprompt.app/prompt/franchise-dna-gestalt-poster-artwork?utm_source=github&utm_medium=awesome-ai-prompts"><img src="https://cdn.ahaprompt.app/harvest-media/import-1787306959713-6a0tyq.jpg" width="520" alt="Franchise DNA Gestalt Poster Artwork" /></a>

## Prompt

```text
create temp view franchise_dna as
select
infer_iconic_character_profile(:franchise) as profile_mask,
infer_flat_environment(:franchise) as foreground,
infer_light_color(:franchise) as light_ink,
infer_dark_color(:franchise) as dark_ink;

create temp view poster_layers as
select
layer1 = render_background(light_ink, texture='archival_paper'),
layer2 = render_foreground(foreground, dark_ink, mask=profile_mask)
from franchise_dna;

-- gestalt logic: the foreground is printed with the profile_mask as negative space.
-- the environment's skyline edge aligns exactly with the profile silhouette.

create temp view final_poster as
select
composite(layer1, layer2, mode='screen_print_overprint') as artwork
from poster_layers;

render artwork
with style='olly_moss_minimalism, gestalt_figure_ground',
constraints='no_gradients, no_3d, no_floating_faces_in_sky';
```

## Metadata

- **Model:** [Nano Banana](../../../models/nano-banana.md) (Google)
- **Media Type:** `image`
- **Categories:** `Minimalist`, `Poster`, `Surreal`
- **Full Page:** [AhaPrompt](https://ahaprompt.app/prompt/franchise-dna-gestalt-poster-artwork?utm_source=github&utm_medium=awesome-ai-prompts)
- **Original Source:** https://x.com/Gdgtify/status/2090343829610397704
