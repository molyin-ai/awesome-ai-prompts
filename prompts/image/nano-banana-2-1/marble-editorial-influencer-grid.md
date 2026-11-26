---
slug: "marble-editorial-influencer-grid"
title: "Marble Editorial Influencer Grid"
media_type: "image"
model: "nano-banana-2-1"
model_name: "Nano Banana 2.1"
provider: "Google"
categories: ["cinematic", "fashion", "portrait"]
featured: false
ahaprompt_url: "https://ahaprompt.app/prompt/marble-editorial-influencer-grid?utm_source=github&utm_medium=awesome-ai-prompts"
source_url: "https://x.com/Gdgtify/status/2109548624887816574"
created_at: "2026-10-13"
---

[← Back to Home](../../../README.md) · [More Nano Banana 2.1 Prompts](../../../models/nano-banana-2-1.md)

# Marble Editorial Influencer Grid

[![Try in Molyin](https://img.shields.io/badge/⚡_Try_This_Prompt_in_Molyin-6D28D9?style=for-the-badge)](https://molyin.com/try?type=image&model=nano-banana-2-1&prompt=2x2+grid%2C+16%3A9%2C+do+this+for+4+young+female+influencers+in+very+different+settings+and+heart+stealing+poses+class+MarbleEditorial%3A+def+__init__%28self%2C+SUBJECT%2C+SETTING%29%3A+s+%3D+infer%28SUBJECT%2C+SETTING%29+self.s+%3D+s+assert+tasteful_coverage%28s.styling%29+and+adult%28s.subject%29%2C+%22E%E2%82%82%3A+coverage+gate%22+%23+resolved+pre%E2%80%91render+def+render%28self%29%3A+return+capture%28+styling%3Dself.s.styling%2C+scene%3Dself.s.scene%2C+pose%3Dself.s.pose%2C+light%3Dwindow_key%28cam_right%3DTrue%2C+fill_ev%3D-1.0%2C+neg_fill%3Dcam_left%2C+polarizer%3Dmarble_glare%29%2C+%23+E%E2%82%83+camera%3DCamera%28lens%3D50%2C+f%3D3.2%2C+height_m%3D1.15%2C+wb%3D5600%29%2C+%23+E%E2%82%84+frame%3Dsquare_1to1%28full_body_env%3DTrue%2C+verticals%3DTrue%2C+headroom%3D0.05%2C+no_cut_joints%3DTrue%29%2C+grade%3Dmatte_blacks%28toe%3D0.05%2C+skin_peak%3D0.92%29+%29+def+verify%28self%2C+img%29%3A+assert+one_language%28img%2C+self.s.concept%29+and+not+cluttered%28img%29%2C+%22E%E2%82%81%22+assert+coverage_held%28img%29+and+not+any%28negative_list%28img%29%29%2C+%22E%E2%82%82%3A+hard+gates%22+assert+shadow_direction%28img%29%3D%3Dcam_right+and+skin_peak%28img%29%3C%3D0.92+%5C+and+0.04%3C%3Dshadow_floor%28img%29%3C%3D0.06+and+marble_glare_tamed%28img%29%2C+%22E%E2%82%83%22+assert+verticals_straight%28img%29+and+headroom%28img%29%E2%89%880.05+and+aspect%28img%29%3D%3D%281%2C1%29+%5C+and+not+cut_joints%28img%29%2C+%22E%E2%82%84%22+assert+pose_geometry%28img%2C+self.s.pose%29+and+elegant_hands%28img%29%2C+%22E%E2%82%85%22+assert+fine_grain%28img%29+and+natural_skin%28img%29%2C+%22%CE%B7%22+MarbleEditorial%28SUBJECT%2C+SETTING%29.render%28%29&ref=github_prompts&utm_source=github&utm_medium=awesome-ai-prompts&utm_campaign=prompt-nano-banana-2-1) [![AhaPrompt](https://img.shields.io/badge/▶_View_Details_on_AhaPrompt-111827?style=for-the-badge)](https://ahaprompt.app/prompt/marble-editorial-influencer-grid?utm_source=github&utm_medium=awesome-ai-prompts)

## Preview

<a href="https://ahaprompt.app/prompt/marble-editorial-influencer-grid?utm_source=github&utm_medium=awesome-ai-prompts"><img src="https://cdn.ahaprompt.app/harvest-media/import-1791885701836-p3tbqz.jpg" width="520" alt="Marble Editorial Influencer Grid" /></a>

## Prompt

```text
2x2 grid, 16:9, do this for 4 young female influencers in very different settings and heart stealing poses class MarbleEditorial: def __init__(self, SUBJECT, SETTING): s = infer(SUBJECT, SETTING) self.s = s assert tasteful_coverage(s.styling) and adult(s.subject), "E₂: coverage gate" # resolved pre‑render def render(self): return capture( styling=self.s.styling, scene=self.s.scene, pose=self.s.pose, light=window_key(cam_right=True, fill_ev=-1.0, neg_fill=cam_left, polarizer=marble_glare), # E₃ camera=Camera(lens=50, f=3.2, height_m=1.15, wb=5600), # E₄ frame=square_1to1(full_body_env=True, verticals=True, headroom=0.05, no_cut_joints=True), grade=matte_blacks(toe=0.05, skin_peak=0.92) ) def verify(self, img): assert one_language(img, self.s.concept) and not cluttered(img), "E₁" assert coverage_held(img) and not any(negative_list(img)), "E₂: hard gates" assert shadow_direction(img)==cam_right and skin_peak(img)<=0.92 \ and 0.04<=shadow_floor(img)<=0.06 and marble_glare_tamed(img), "E₃" assert verticals_straight(img) and headroom(img)≈0.05 and aspect(img)==(1,1) \ and not cut_joints(img), "E₄" assert pose_geometry(img, self.s.pose) and elegant_hands(img), "E₅" assert fine_grain(img) and natural_skin(img), "η" MarbleEditorial(SUBJECT, SETTING).render()
```

## Metadata

- **Model:** [Nano Banana 2.1](../../../models/nano-banana-2-1.md) (Google)
- **Media Type:** `image`
- **Categories:** `Cinematic`, `Fashion`, `Portrait`
- **Full Page:** [AhaPrompt](https://ahaprompt.app/prompt/marble-editorial-influencer-grid?utm_source=github&utm_medium=awesome-ai-prompts)
- **Original Source:** https://x.com/Gdgtify/status/2109548624887816574
