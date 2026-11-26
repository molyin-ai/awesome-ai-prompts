---
slug: "sql-style-macro-pop-up-comic-grid"
title: "SQL-style macro pop-up comic grid"
media_type: "image"
model: "nano-banana-2-1"
model_name: "Nano Banana 2.1"
provider: "Google"
categories: ["3d-render", "comic", "digital-art"]
featured: false
ahaprompt_url: "https://ahaprompt.app/prompt/sql-style-macro-pop-up-comic-grid?utm_source=github&utm_medium=awesome-ai-prompts"
source_url: "https://x.com/Gdgtify/status/2112695107900313980"
created_at: "2026-10-22"
---

[← Back to Home](../../../README.md) · [More Nano Banana 2.1 Prompts](../../../models/nano-banana-2-1.md)

# SQL-style macro pop-up comic grid

[![Try in Molyin](https://img.shields.io/badge/⚡_Try_This_Prompt_in_Molyin-6D28D9?style=for-the-badge)](https://molyin.com/try?type=image&model=nano-banana-2-1&prompt=2x2+grid%2C+16%3A9%2C+do+this+for+underrated+manga++that+most+people+don%27t+know+about%3A+SELECT+*+FROM+Macro_PopUp_Comics%0AWHERE+franchise+%3D+%27%5BCOMIC_SERIES%5D%27%0AAND+publication_era+%3D+%27%5BYEAR%5D%27%0AAND+ground_plane+%3D+%27Wooden_Desk_Surface%27%0AAND+foundational_assets+%3D+ARRAY%5B%0A++++%27Open_Hardcover_Book_Laying_Flat%27%2C%0A++++%27Vintage_Flat_Comic_Book_Issue_Laying_Nearby%27%0A%5D%0AAND+structural_3D_extrusion+%3D+%28%0A++++SELECT+iconic_battleground+FROM+Lore_DB+%0A++++WHERE+series+%3D+%27%5BCOMIC_SERIES%5D%27+%0A++++FORMAT+AS+%273D_Environment_Emerging_From_Paper_Pages%27%0A%29%0AAND+character_assets+%3D+%28%0A++++SELECT+heroes%2C+villains%2C+powers+FROM+Lore_DB%0A++++WHERE+series+%3D+%27%5BCOMIC_SERIES%5D%27+AND+era+%3D+%27%5BYEAR%5D%27%0A++++FORMAT+AS+%273D_Vinyl_Action_Figures_With_Translucent_Resin_Power_FX%27%0A%29%0AAND+typographic_overlays+%3D+ARRAY%5B%0A++++%27Floating_3D_Plastic_Text_%22%5BSFX_TEXT%5D%22%27%2C%0A++++%27Floating_Flat_Yellow_Title_Box_Top_Corner%27%0A%5D%3B&ref=github_prompts&utm_source=github&utm_medium=awesome-ai-prompts&utm_campaign=prompt-nano-banana-2-1) [![AhaPrompt](https://img.shields.io/badge/▶_View_Details_on_AhaPrompt-111827?style=for-the-badge)](https://ahaprompt.app/prompt/sql-style-macro-pop-up-comic-grid?utm_source=github&utm_medium=awesome-ai-prompts)

## Preview

<a href="https://ahaprompt.app/prompt/sql-style-macro-pop-up-comic-grid?utm_source=github&utm_medium=awesome-ai-prompts"><img src="https://cdn.ahaprompt.app/harvest-media/import-1792642314332-4ab9xa.jpg" width="520" alt="SQL-style macro pop-up comic grid" /></a>

## Prompt

```text
2x2 grid, 16:9, do this for underrated manga  that most people don't know about: SELECT * FROM Macro_PopUp_Comics
WHERE franchise = '[COMIC_SERIES]'
AND publication_era = '[YEAR]'
AND ground_plane = 'Wooden_Desk_Surface'
AND foundational_assets = ARRAY[
    'Open_Hardcover_Book_Laying_Flat',
    'Vintage_Flat_Comic_Book_Issue_Laying_Nearby'
]
AND structural_3D_extrusion = (
    SELECT iconic_battleground FROM Lore_DB 
    WHERE series = '[COMIC_SERIES]' 
    FORMAT AS '3D_Environment_Emerging_From_Paper_Pages'
)
AND character_assets = (
    SELECT heroes, villains, powers FROM Lore_DB
    WHERE series = '[COMIC_SERIES]' AND era = '[YEAR]'
    FORMAT AS '3D_Vinyl_Action_Figures_With_Translucent_Resin_Power_FX'
)
AND typographic_overlays = ARRAY[
    'Floating_3D_Plastic_Text_"[SFX_TEXT]"',
    'Floating_Flat_Yellow_Title_Box_Top_Corner'
];
```

## Metadata

- **Model:** [Nano Banana 2.1](../../../models/nano-banana-2-1.md) (Google)
- **Media Type:** `image`
- **Categories:** `3D Render`, `Comic`, `Digital Art`
- **Full Page:** [AhaPrompt](https://ahaprompt.app/prompt/sql-style-macro-pop-up-comic-grid?utm_source=github&utm_medium=awesome-ai-prompts)
- **Original Source:** https://x.com/Gdgtify/status/2112695107900313980
