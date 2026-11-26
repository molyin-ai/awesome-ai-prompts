---
slug: "luxury-handbag-campaign-generator"
title: "Luxury Handbag Campaign Generator"
media_type: "image"
model: "gpt-image-2"
model_name: "GPT Image 2"
provider: "OpenAI"
categories: ["advertising", "product-photography"]
featured: false
ahaprompt_url: "https://ahaprompt.app/prompt/luxury-handbag-campaign-generator?utm_source=github&utm_medium=awesome-ai-prompts"
source_url: "https://x.com/Maercihh/status/2091090991159939387"
created_at: "2026-08-23"
---

[← Back to Home](../../../README.md) · [More GPT Image 2 Prompts](../../../models/gpt-image-2.md)

# Luxury Handbag Campaign Generator

[![Try in Molyin](https://img.shields.io/badge/⚡_Try_This_Prompt_in_Molyin-6D28D9?style=for-the-badge)](https://molyin.com/try?type=image&model=gpt-image-2&prompt=%7B%0A++%22input%22%3A+%7B%0A++++%22product_name%22%3A+%22%7B%7BBAG_NAME_OPTIONAL%7D%7D%22%2C%0A++++%22reference_image%22%3A+%22%7B%7BUPLOAD_BAG_REFERENCE_OPTIONAL%7D%7D%22%2C%0A%0A++++%22primary_rule%22%3A+%22The+supplied+product+name+or+reference+image+is+the+single+source+of+truth+for+the+handbag.+Every+creative+decision+must+be+derived+from+the+handbag%27s+identity%2C+design+language%2C+color%2C+material%2C+silhouette%2C+hardware%2C+proportions%2C+intended+use+and+overall+luxury+character.%22%0A++%7D%2C%0A%0A++%22product_analysis%22%3A+%7B%0A++++%22if_reference_image_exists%22%3A+%7B%0A++++++%22instruction%22%3A+%22Analyze+the+uploaded+handbag+before+generating+the+scene.%22%2C%0A++++++%22extract%22%3A+%5B%0A++++++++%22exact+silhouette%22%2C%0A++++++++%22bag+category%22%2C%0A++++++++%22dimensions+and+proportions%22%2C%0A++++++++%22primary+color%22%2C%0A++++++++%22secondary+colors%22%2C%0A++++++++%22material%22%2C%0A++++++++%22texture%22%2C%0A++++++++%22finish%22%2C%0A++++++++%22hardware+color%22%2C%0A++++++++%22hardware+design%22%2C%0A++++++++%22handle+structure%22%2C%0A++++++++%22strap+structure%22%2C%0A++++++++%22closure%22%2C%0A++++++++%22logo+or+emblem%22%2C%0A++++++++%22stitching%22%2C%0A++++++++%22distinctive+design+elements%22%2C%0A++++++++%22overall+aesthetic%22%2C%0A++++++++%22luxury+positioning%22%0A++++++%5D%2C%0A++++++%22priority%22%3A+%22Preserve+the+recognizable+identity+of+the+supplied+handbag.%22%0A++++%7D%2C%0A%0A++++%22if_only_product_name_exists%22%3A+%7B%0A++++++%22instruction%22%3A+%22Infer+or+create+the+most+appropriate+luxury+handbag+design+associated+with+the+supplied+product+name.+Do+not+invent+unrelated+design+characteristics.%22%0A++++%7D%0A++%7D%2C%0A%0A++%22creative_direction%22%3A+%7B%0A++++%22derived_from_product%22%3A+true%2C%0A%0A++++%22instruction%22%3A+%22Once+the+handbag+is+analyzed%2C+automatically+build+the+entire+fashion+campaign+around+its+identity.+Do+not+use+a+predetermined+model+styling%2C+pose%2C+environment%2C+composition+or+handbag+placement.%22%2C%0A%0A++++%22derive%22%3A+%7B%0A++++++%22model_styling%22%3A+%22Select+clothing%2C+hairstyle%2C+makeup+and+accessories+that+complement+the+handbag.%22%2C%0A++++++%22color_palette%22%3A+%22Build+the+surrounding+palette+from+the+handbag%27s+colors+while+maintaining+a+predominantly+white%2C+ivory+and+cream+luxury+aesthetic+where+visually+appropriate.%22%2C%0A++++++%22pose%22%3A+%22Choose+a+sophisticated+editor&ref=github_prompts&utm_source=github&utm_medium=awesome-ai-prompts&utm_campaign=prompt-gpt-image-2) [![AhaPrompt](https://img.shields.io/badge/▶_View_Details_on_AhaPrompt-111827?style=for-the-badge)](https://ahaprompt.app/prompt/luxury-handbag-campaign-generator?utm_source=github&utm_medium=awesome-ai-prompts)

## Preview

<a href="https://ahaprompt.app/prompt/luxury-handbag-campaign-generator?utm_source=github&utm_medium=awesome-ai-prompts"><img src="https://cdn.ahaprompt.app/harvest-media/import-1787456904810-1ih08f.jpg" width="520" alt="Luxury Handbag Campaign Generator" /></a>

## Prompt

```text
{
  "input": {
    "product_name": "{{BAG_NAME_OPTIONAL}}",
    "reference_image": "{{UPLOAD_BAG_REFERENCE_OPTIONAL}}",

    "primary_rule": "The supplied product name or reference image is the single source of truth for the handbag. Every creative decision must be derived from the handbag's identity, design language, color, material, silhouette, hardware, proportions, intended use and overall luxury character."
  },

  "product_analysis": {
    "if_reference_image_exists": {
      "instruction": "Analyze the uploaded handbag before generating the scene.",
      "extract": [
        "exact silhouette",
        "bag category",
        "dimensions and proportions",
        "primary color",
        "secondary colors",
        "material",
        "texture",
        "finish",
        "hardware color",
        "hardware design",
        "handle structure",
        "strap structure",
        "closure",
        "logo or emblem",
        "stitching",
        "distinctive design elements",
        "overall aesthetic",
        "luxury positioning"
      ],
      "priority": "Preserve the recognizable identity of the supplied handbag."
    },

    "if_only_product_name_exists": {
      "instruction": "Infer or create the most appropriate luxury handbag design associated with the supplied product name. Do not invent unrelated design characteristics."
    }
  },

  "creative_direction": {
    "derived_from_product": true,

    "instruction": "Once the handbag is analyzed, automatically build the entire fashion campaign around its identity. Do not use a predetermined model styling, pose, environment, composition or handbag placement.",

    "derive": {
      "model_styling": "Select clothing, hairstyle, makeup and accessories that complement the handbag.",
      "color_palette": "Build the surrounding palette from the handbag's colors while maintaining a predominantly white, ivory and cream luxury aesthetic where visually appropriate.",
      "pose": "Choose a sophisticated editorial pose that naturally showcases the handbag.",
      "handbag_position": "Automatically determine the most attractive product-focused placement.",
      "environment": "Create a luxury environment whose architecture, textures and atmosphere complement the handbag.",
      "lighting": "Adapt lighting to reveal the handbag's material, texture, shape and hardware.",
      "camera": "Choose the most flattering fashion-advertising perspective for the specific handbag.",
      "composition": "Build the composition around the handbag as the hero product."
    }
  },

  "model": {
    "type": "high-fashion female model",
    "appearance": "striking, elegant, sophisticated",
    "styling_rule": "Automatically style the model according to the handbag.",
    "clothing_rule": "Create an elegant white or ivory outfit unless another neutral variation better complements the handbag.",
    "accessories_rule": "Use only accessories that enhance rather than compete with the handbag.",
    "expression": "confident, effortless, sophisticated"
  },

  "pose": {
    "automatic": true,
    "instruction": "Generate a natural high-fashion editorial pose specifically chosen to showcase the supplied handbag.",
    "requirements": [
      "handbag remains clearly visible",
      "handbag is never obscured by the model",
      "natural body proportions",
      "elegant fashion posture",
      "knees remain covered",
      "no awkward anatomy",
      "no exaggerated posing"
    ]
  },

  "handbag": {
    "priority": "absolute hero product",
    "source": "supplied reference image or product name",
    "instruction": "The handbag must remain the most important visual element after the model. Preserve all recognizable product characteristics derived from the input.",
    "placement": "automatically determined from the bag's silhouette and campaign composition",
    "presentation": "premium luxury product photography",
    "detail": "highly realistic material, stitching, construction and hardware"
  },

  "environment": {
    "automatic": true,
    "instruction": "Design the environment specifically around the supplied handbag rather than using a generic background.",
    "style": "minimal luxury editorial",
    "palette": "predominantly white, ivory and cream with subtle tones derived from the handbag",
    "background_images": false,
    "clutter": "minimal"
  },

  "editorial_typography": {
    "brand_text": "{{BAG_NAME}}",
    "instruction": "Use the supplied bag name as the primary oversized editorial text in the background.",
    "placement": "behind the model at approximately head level",
    "style": "large refined luxury-fashion typography",
    "depth": "subtle raised 3D lettering with realistic shadows",
    "color": "white, ivory or a subtle tonal variation that remains elegant against the background",

    "secondary_quote": {
      "automatic": true,
      "length": "2–3 words",
      "instruction": "Generate a fresh, eye-catching luxury-fashion phrase that complements the specific handbag. Do not use generic filler and do not copy the examples.",
      "examples_for_style_reference_only": [
        "Own The Moment",
        "Made Iconic",
        "Quiet Power",
        "Stay Untouchable"
      ]
    }
  },

  "lighting": {
    "automatic": true,
    "instruction": "Adapt the lighting specifically to the handbag's material and finish.",
    "style": "cinematic luxury fashion photography",
    "priority": [
      "reveal handbag texture",
      "highlight hardware",
      "create dimensionality",
      "maintain natural skin",
      "produce soft premium shadows"
    ]
  },

  "camera": {
    "automatic": true,
    "instruction": "Select the camera angle, focal length and framing that best present the specific handbag.",
    "style": "high-end fashion campaign photography",
    "perspective": "natural proportions",
    "composition": "product-focused editorial"
  },

  "overall_aesthetic": {
    "fixed": [
```

## Metadata

- **Model:** [GPT Image 2](../../../models/gpt-image-2.md) (OpenAI)
- **Media Type:** `image`
- **Categories:** `Advertising`, `Product Photography`
- **Full Page:** [AhaPrompt](https://ahaprompt.app/prompt/luxury-handbag-campaign-generator?utm_source=github&utm_medium=awesome-ai-prompts)
- **Original Source:** https://x.com/Maercihh/status/2091090991159939387
