---
slug: "chibi-war-movie-word-dioramas"
title: "Chibi War Movie Word Dioramas"
media_type: "image"
model: "nano-banana-2-1"
model_name: "Nano Banana 2.1"
provider: "Google"
categories: ["3d-render", "cartoon", "cinematic"]
featured: false
ahaprompt_url: "https://ahaprompt.app/prompt/chibi-war-movie-word-dioramas?utm_source=github&utm_medium=awesome-ai-prompts"
source_url: "https://x.com/Gdgtify/status/2112533040664658249"
created_at: "2026-10-21"
---

[← Back to Home](../../../README.md) · [More Nano Banana 2.1 Prompts](../../../models/nano-banana-2-1.md)

# Chibi War Movie Word Dioramas

[![Try in Molyin](https://img.shields.io/badge/⚡_Try_This_Prompt_in_Molyin-6D28D9?style=for-the-badge)](https://molyin.com/try?type=image&model=nano-banana-2-1&prompt=2x2+grid%2C+16%3A9%2C+do+this+for+4+famous+war+movies%3A+class+ChibiWordCrewDiorama%3A%0A++++def+__init__%28self%2C+topic%29%3A%0A++++++++self.topic+%3D+topic%0A++++++++self.word+%3D+derive_short_display_word%28topic%29%0A%0A++++++++self.crew+%3D+infer_topic_archetypes%28%0A++++++++++++topic%2C%0A++++++++++++count%3D%22adaptive+3..7%22%0A++++++++%29%0A%0A++++++++self.letter_material+%3D+infer_material_dna%28topic%29%0A++++++++self.palette+%3D+infer_color_palette%28topic%29%0A++++++++self.props+%3D+infer_miniature_props%28topic%29%0A++++++++self.wardrobe+%3D+infer_collectible_outfits%28topic%29%0A++++++++self.poses+%3D+infer_playful_interactions%28topic%29%0A%0A++++def+typography%28self%29%3A%0A++++++++return+%7B%0A++++++++++++%22text%22%3A+self.word%2C%0A++++++++++++%22form%22%3A+%22oversized+freestanding+block+letters%22%2C%0A++++++++++++%22material%22%3A+self.letter_material%2C%0A++++++++++++%22surface%22%3A+%22topic-derived+wear%2C+stickers%2C+paint%2C+dents%2C+patches%2C+seams%2C+marks%22%0A++++++++%7D%0A%0A++++def+figures%28self%29%3A%0A++++++++return+%5B%0A++++++++++++%7B%0A++++++++++++++++%22role%22%3A+archetype%2C%0A++++++++++++++++%22pose%22%3A+infer_pose_for_role%28archetype%29%2C%0A++++++++++++++++%22outfit%22%3A+infer_outfit_for_role%28archetype%2C+self.topic%29%2C%0A++++++++++++++++%22prop%22%3A+infer_prop_for_role%28archetype%2C+self.topic%29%2C%0A++++++++++++++++%22expression%22%3A+infer_expression_for_role%28archetype%29%0A++++++++++++%7D%0A++++++++++++for+archetype+in+self.crew%0A++++++++%5D%0A%0A++++def+render%28self%29%3A%0A++++++++return+%22%22%22%0A++++++++Render+as+a+premium+chibi+collectible+word-diorama%3A%0A++++++++oversized+tactile+typography%2C+cute+expressive+crew+figures%2C%0A++++++++tiny+props%2C+dark+studio+lighting%2C+shallow+toy-photography+depth.%0A++++++++%22%22%22&ref=github_prompts&utm_source=github&utm_medium=awesome-ai-prompts&utm_campaign=prompt-nano-banana-2-1) [![AhaPrompt](https://img.shields.io/badge/▶_View_Details_on_AhaPrompt-111827?style=for-the-badge)](https://ahaprompt.app/prompt/chibi-war-movie-word-dioramas?utm_source=github&utm_medium=awesome-ai-prompts)

## Preview

<a href="https://ahaprompt.app/prompt/chibi-war-movie-word-dioramas?utm_source=github&utm_medium=awesome-ai-prompts"><img src="https://cdn.ahaprompt.app/harvest-media/import-1792557857170-mujit8.jpg" width="520" alt="Chibi War Movie Word Dioramas" /></a>

## Prompt

```text
2x2 grid, 16:9, do this for 4 famous war movies: class ChibiWordCrewDiorama:
    def __init__(self, topic):
        self.topic = topic
        self.word = derive_short_display_word(topic)

        self.crew = infer_topic_archetypes(
            topic,
            count="adaptive 3..7"
        )

        self.letter_material = infer_material_dna(topic)
        self.palette = infer_color_palette(topic)
        self.props = infer_miniature_props(topic)
        self.wardrobe = infer_collectible_outfits(topic)
        self.poses = infer_playful_interactions(topic)

    def typography(self):
        return {
            "text": self.word,
            "form": "oversized freestanding block letters",
            "material": self.letter_material,
            "surface": "topic-derived wear, stickers, paint, dents, patches, seams, marks"
        }

    def figures(self):
        return [
            {
                "role": archetype,
                "pose": infer_pose_for_role(archetype),
                "outfit": infer_outfit_for_role(archetype, self.topic),
                "prop": infer_prop_for_role(archetype, self.topic),
                "expression": infer_expression_for_role(archetype)
            }
            for archetype in self.crew
        ]

    def render(self):
        return """
        Render as a premium chibi collectible word-diorama:
        oversized tactile typography, cute expressive crew figures,
        tiny props, dark studio lighting, shallow toy-photography depth.
        """
```

## Metadata

- **Model:** [Nano Banana 2.1](../../../models/nano-banana-2-1.md) (Google)
- **Media Type:** `image`
- **Categories:** `3D Render`, `Cartoon`, `Cinematic`
- **Full Page:** [AhaPrompt](https://ahaprompt.app/prompt/chibi-war-movie-word-dioramas?utm_source=github&utm_medium=awesome-ai-prompts)
- **Original Source:** https://x.com/Gdgtify/status/2112533040664658249
