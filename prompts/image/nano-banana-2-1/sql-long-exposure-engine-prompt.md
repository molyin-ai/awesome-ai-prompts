---
slug: "sql-long-exposure-engine-prompt"
title: "SQL Long Exposure Engine Prompt"
media_type: "image"
model: "nano-banana-2-1"
model_name: "Nano Banana 2.1"
provider: "Google"
categories: ["abstract", "cinematic", "digital-art"]
featured: false
ahaprompt_url: "https://ahaprompt.app/prompt/sql-long-exposure-engine-prompt?utm_source=github&utm_medium=awesome-ai-prompts"
source_url: "https://x.com/Gdgtify/status/2116363782058373324"
created_at: "2026-10-31"
---

[← Back to Home](../../../README.md) · [More Nano Banana 2.1 Prompts](../../../models/nano-banana-2-1.md)

# SQL Long Exposure Engine Prompt

[![Try in Molyin](https://img.shields.io/badge/⚡_Try_This_Prompt_in_Molyin-6D28D9?style=for-the-badge)](https://molyin.com/try?type=image&model=nano-banana-2-1&prompt=WITH+RECURSIVE%0Ainput%28static_anchor%2C+moving_elements%2C+duration%2C+capture_medium%2C+time_logic%29+AS%0A++%28+VALUES+%28+%3ASTATIC_ANCHOR%2C+%3AMOVING_ELEMENTS%2C+%3ADURATION%2C+%3ACAPTURE_MEDIUM%2C+%3ATIME_LOGIC+%29+%29%2C%0A%0A--+infer+the+photometric+gaps+from+CONTEXT+%28the+front%E2%80%91end+fills+them%3B+no+NULLs%29%0Acontext+AS+%28%0A++SELECT+i.*%2C+infer_lights%28moving_elements%29+AS+lights%2C%0A+++++++++infer_wind%28time_logic%29+AS+wind_dir%2C%0A+++++++++infer_ambient%28capture_medium%2C+duration%29+AS+ambient%2C%0A+++++++++infer_nd%28capture_medium%29+AS+nd%0A++FROM+input+i%0A%29%2C%0A%0A--+the+shutter+window%2C+discretised+into+sub%E2%80%91frames+%28the+integrand+rows%29%0Asubframes+AS+%28%0A++SELECT+generate_series%280%2C+63%29+AS+k%2C%0A+++++++++duration+*+generate_series%280%2C63%29%2F63.0+AS+t%2C%0A+++++++++render_movers%28moving_elements%2C+t%29+++++AS+mover_layer+++--+smeared+along+v+at+instant+t%0A++FROM+context%0A%29%2C%0A%0A--+E%E2%82%82%2FE%E2%82%81%3A+the+integral+%3D+SUM+over+the+window%3B+static+pulled+out+%28constant+in+t+%3D%3E+sharp%29%0Aintegrated+AS+%28%0A++SELECT+%28SELECT+render_sharp%28static_anchor%29+FROM+context%29++++++++++++++--+PSF+%3D+%CE%B4++%28E%E2%82%83%29%0A+++++++%2B++SUM%28mover_layer%29+++++++++++++++++++++++++++++++++++++++++++++--+%E2%88%AB+movers+%28E%E2%82%81%29%0A+++++++%2B++%28SELECT+ambient*duration+FROM+context%29+++++++++++++++++++++++--+night+over%E2%80%91bright+%28E%E2%82%82%29%0A+++++++++AS+raw%0A++FROM+subframes%0A%29%2C%0A%0A--+%CE%B7%3A+the+honesty+layer%0Ahonest+AS+%28%0A++SELECT+clip01%28raw%2F%28SELECT+duration+FROM+context%29%2F%28SELECT+nd+FROM+context%29%29%0A+++++++%2B++hot_pixels%281e-5%29+%2B+bloom_cores%280.98%29+%2B+vib_jitter%28capture_medium%29+AS+frame%0A++FROM+integrated%2C+context%0A%29%0A%0ASELECT+grade%28frame%2C+%27serene_otherworldly%27%29+AS+long_exposure%0AFROM+++honest%0A--+%3D%3D%3D%3D%3D%3D%3D%3D%3D%3D%3D%3D%3D%3D%3D%3D%3D%3D%3D%3D%3D++THE+SPEC+AS+CONSTRAINTS++%3D%3D%3D%3D%3D%3D%3D%3D%3D%3D%3D%3D%3D%3D%3D%3D%3D%3D%3D%3D%3D%0A--+E%E2%82%81+single%E2%80%91T%3A+every+moving+class+implies+the+SAME+duration%0A--+++CHECK+%28+%28SELECT+COUNT%28DISTINCT+implied_T%29+FROM+motion_signature%28frame%29%29+%3D+1+%29%0A--+E%E2%82%81+coupling%3A+silky+water+%E2%87%92+no+sharp+pedestrian%0A--+++CHECK+%28+NOT+%28state%28frame%2C%27water%27%29%3D%27SILKY%27+AND+state%28frame%2C%27peds%27%29%3D%27SHARP%27%29+%29%0A--+E%E2%82%82+trails+unbroken+%2B+correct+colour+by+direction%0A--+++CHECK+%28+every+trail+8%E2%80%91connected+AND+colour+%3D+%28dot%28v%2Cview%29%3C0+%3F+%27red%27+%3A+%27white%27%29+%29%0A--&ref=github_prompts&utm_source=github&utm_medium=awesome-ai-prompts&utm_campaign=prompt-nano-banana-2-1) [![AhaPrompt](https://img.shields.io/badge/▶_View_Details_on_AhaPrompt-111827?style=for-the-badge)](https://ahaprompt.app/prompt/sql-long-exposure-engine-prompt?utm_source=github&utm_medium=awesome-ai-prompts)

## Preview

<a href="https://ahaprompt.app/prompt/sql-long-exposure-engine-prompt?utm_source=github&utm_medium=awesome-ai-prompts"><img src="https://cdn.ahaprompt.app/harvest-media/import-1793441473332-2kxsfn.jpg" width="520" alt="SQL Long Exposure Engine Prompt" /></a>

## Prompt

```text
WITH RECURSIVE
input(static_anchor, moving_elements, duration, capture_medium, time_logic) AS
  ( VALUES ( :STATIC_ANCHOR, :MOVING_ELEMENTS, :DURATION, :CAPTURE_MEDIUM, :TIME_LOGIC ) ),

-- infer the photometric gaps from CONTEXT (the front‑end fills them; no NULLs)
context AS (
  SELECT i.*, infer_lights(moving_elements) AS lights,
         infer_wind(time_logic) AS wind_dir,
         infer_ambient(capture_medium, duration) AS ambient,
         infer_nd(capture_medium) AS nd
  FROM input i
),

-- the shutter window, discretised into sub‑frames (the integrand rows)
subframes AS (
  SELECT generate_series(0, 63) AS k,
         duration * generate_series(0,63)/63.0 AS t,
         render_movers(moving_elements, t)     AS mover_layer   -- smeared along v at instant t
  FROM context
),

-- E₂/E₁: the integral = SUM over the window; static pulled out (constant in t => sharp)
integrated AS (
  SELECT (SELECT render_sharp(static_anchor) FROM context)              -- PSF = δ  (E₃)
       +  SUM(mover_layer)                                             -- ∫ movers (E₁)
       +  (SELECT ambient*duration FROM context)                       -- night over‑bright (E₂)
         AS raw
  FROM subframes
),

-- η: the honesty layer
honest AS (
  SELECT clip01(raw/(SELECT duration FROM context)/(SELECT nd FROM context))
       +  hot_pixels(1e-5) + bloom_cores(0.98) + vib_jitter(capture_medium) AS frame
  FROM integrated, context
)

SELECT grade(frame, 'serene_otherworldly') AS long_exposure
FROM   honest
-- =====================  THE SPEC AS CONSTRAINTS  =====================
-- E₁ single‑T: every moving class implies the SAME duration
--   CHECK ( (SELECT COUNT(DISTINCT implied_T) FROM motion_signature(frame)) = 1 )
-- E₁ coupling: silky water ⇒ no sharp pedestrian
--   CHECK ( NOT (state(frame,'water')='SILKY' AND state(frame,'peds')='SHARP') )
-- E₂ trails unbroken + correct colour by direction
--   CHECK ( every trail 8‑connected AND colour = (dot(v,view)<0 ? 'red' : 'white') )
-- E₃ anchor sharp + level horizon (tripod)
--   CHECK ( edge_energy(frame, static_anchor) > τ  AND  horizon_tilt(frame) < 0.3 )
-- FORBIDDEN rows can never satisfy the SELECT (they violate a CHECK above):
--   sharp_ped+silky_water | frozen_clouds+streaked_traffic | dashed_trails | blurred_anchor | tilted_horizon
;
```

## Metadata

- **Model:** [Nano Banana 2.1](../../../models/nano-banana-2-1.md) (Google)
- **Media Type:** `image`
- **Categories:** `Abstract`, `Cinematic`, `Digital Art`
- **Full Page:** [AhaPrompt](https://ahaprompt.app/prompt/sql-long-exposure-engine-prompt?utm_source=github&utm_medium=awesome-ai-prompts)
- **Original Source:** https://x.com/Gdgtify/status/2116363782058373324
