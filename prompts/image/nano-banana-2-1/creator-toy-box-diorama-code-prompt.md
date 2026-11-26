---
slug: "creator-toy-box-diorama-code-prompt"
title: "Creator Toy Box Diorama Code Prompt"
media_type: "image"
model: "nano-banana-2-1"
model_name: "Nano Banana 2.1"
provider: "Google"
categories: ["3d-render", "digital-art", "product-photography"]
featured: false
ahaprompt_url: "https://ahaprompt.app/prompt/creator-toy-box-diorama-code-prompt?utm_source=github&utm_medium=awesome-ai-prompts"
source_url: "https://x.com/Gdgtify/status/2115914571861127563"
created_at: "2026-10-31"
---

[← Back to Home](../../../README.md) · [More Nano Banana 2.1 Prompts](../../../models/nano-banana-2-1.md)

# Creator Toy Box Diorama Code Prompt

[![Try in Molyin](https://img.shields.io/badge/⚡_Try_This_Prompt_in_Molyin-6D28D9?style=for-the-badge)](https://molyin.com/try?type=image&model=nano-banana-2-1&prompt=class+CreatorToyBoxDiorama%3A%0A++++def+__init__%28self%2C+CREATOR%29%3A%0A++++++++s+%3D+infer%28CREATOR%29+++++++++++++++++++++%23+figure%2C+box%2C+escapees%2C+artifacts%2C+present%0A++++++++self.s+%3D+s%0A%0A++++def+render%28self%29%3A%0A++++++++return+collectible_render%28%0A++++++++++++figure%3Dvinyl_figure%28self.s.figure%2C+at%3Dself.s.station%2C+pose%3DWORKING%29%2C++++++%23+B%E2%82%81%0A++++++++++++box%3Dretail_box%28title%3Dself.s.title%2C+art%3Ddepicts%28self.s.figure%29%29%2C+++++++++++%23+B%E2%82%82%0A++++++++++++escapees%3D%5B+burst_from%28e%2C+origin%3Dself.+s.+box.+art%2C+into%3DSPACE%2C+dynamic%3DTrue%29%0A+++++++++++++++++++++++for+e+in+self.s.escapees+%5D%2C++++++++++++++++++++++++++++++++++++%23+B%E2%82%83%0A++++++++++++artifacts%3Dsuspended%28self.s.artifacts%2C+ground_contact%3DNONE%29%2C+++++++++++++++%23+B%E2%82%84%0A++++++++++++studio%3Dneutral_bg%28soft_light%3DTrue%2C+title_legible%3DTrue%29+%29++++++++++++++++++%23+B%E2%82%85%0A%0A++++def+verify%28self%2C+img%29%3A%0A++++++++assert+figure_at_craft%28img%29+and+toy_material%28img.figure%29%2C+++++++++++++++%22B%E2%82%81%3A+realistic%2Fidle%22%0A++++++++assert+box_present%28img%29+and+design_equal%28img.+box.+art.figure%2C+img.figure%29%2C+%22B%E2%82%82%3A+mismatch%22%0A++++++++assert+len%28img.escapees%29+%3E%3D+2+and+all%28origin_on%28e%2C+img+.box.+art%29+and+body_outside%28e%2C+img.+box%29%0A++++++++++++++++++++++++++++++++++++++++++++++for+e+in+img.escapees%29%2C+++++++++++%22B%E2%82%83%3A+static+on+box%22%0A++++++++assert+all%28no_ground_contact%28a%29+for+a+in+img.artifacts%29%2C++++++++++++++++%22B%E2%82%84%3A+resting+props%22%0A++++++++assert+neutral_bg%28img%29+and+legible%28img+.+box.title%29+and+collectible_quality%28img%29%2C+%22B%E2%82%85%22%0A%0ACreatorToyBoxDiorama%28CREATOR%29.render%28%29&ref=github_prompts&utm_source=github&utm_medium=awesome-ai-prompts&utm_campaign=prompt-nano-banana-2-1) [![AhaPrompt](https://img.shields.io/badge/▶_View_Details_on_AhaPrompt-111827?style=for-the-badge)](https://ahaprompt.app/prompt/creator-toy-box-diorama-code-prompt?utm_source=github&utm_medium=awesome-ai-prompts)

## Preview

<a href="https://ahaprompt.app/prompt/creator-toy-box-diorama-code-prompt?utm_source=github&utm_medium=awesome-ai-prompts"><img src="https://cdn.ahaprompt.app/harvest-media/import-1793441538402-8o3rib.jpg" width="520" alt="Creator Toy Box Diorama Code Prompt" /></a>

## Prompt

```text
class CreatorToyBoxDiorama:
    def __init__(self, CREATOR):
        s = infer(CREATOR)                     # figure, box, escapees, artifacts, present
        self.s = s

    def render(self):
        return collectible_render(
            figure=vinyl_figure(self.s.figure, at=self.s.station, pose=WORKING),      # B₁
            box=retail_box(title=self.s.title, art=depicts(self.s.figure)),           # B₂
            escapees=[ burst_from(e, origin=self. s. box. art, into=SPACE, dynamic=True)
                       for e in self.s.escapees ],                                    # B₃
            artifacts=suspended(self.s.artifacts, ground_contact=NONE),               # B₄
            studio=neutral_bg(soft_light=True, title_legible=True) )                  # B₅

    def verify(self, img):
        assert figure_at_craft(img) and toy_material(img.figure),               "B₁: realistic/idle"
        assert box_present(img) and design_equal(img. box. art.figure, img.figure), "B₂: mismatch"
        assert len(img.escapees) >= 2 and all(origin_on(e, img .box. art) and body_outside(e, img. box)
                                              for e in img.escapees),           "B₃: static on box"
        assert all(no_ground_contact(a) for a in img.artifacts),                "B₄: resting props"
        assert neutral_bg(img) and legible(img . box.title) and collectible_quality(img), "B₅"

CreatorToyBoxDiorama(CREATOR).render()
```

## Metadata

- **Model:** [Nano Banana 2.1](../../../models/nano-banana-2-1.md) (Google)
- **Media Type:** `image`
- **Categories:** `3D Render`, `Digital Art`, `Product Photography`
- **Full Page:** [AhaPrompt](https://ahaprompt.app/prompt/creator-toy-box-diorama-code-prompt?utm_source=github&utm_medium=awesome-ai-prompts)
- **Original Source:** https://x.com/Gdgtify/status/2115914571861127563
