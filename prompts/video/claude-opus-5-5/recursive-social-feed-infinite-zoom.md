---
slug: "recursive-social-feed-infinite-zoom"
title: "Recursive Social Feed Infinite Zoom"
media_type: "video"
model: "claude-opus-5-5"
model_name: "Claude Opus 5.5"
provider: "Anthropic"
categories: ["animation", "digital-art", "motion-graphics"]
featured: false
ahaprompt_url: "https://ahaprompt.app/prompt/recursive-social-feed-infinite-zoom?utm_source=github&utm_medium=awesome-ai-prompts"
source_url: "https://x.com/elixlune/status/2115839362910818814"
created_at: "2026-10-30"
---

[← Back to Home](../../../README.md) · [More Claude Opus 5.5 Prompts](../../../models/claude-opus-5-5.md)

# Recursive Social Feed Infinite Zoom

[![Try in Molyin](https://img.shields.io/badge/⚡_Try_This_Prompt_in_Molyin-6D28D9?style=for-the-badge)](https://molyin.com/try?type=video&prompt=Build+a+single+HTML+file+with+one+%3Ccanvas%3E%2C+1080x1350%2C+no+assets%2C+no+libraries.%0A%0ADraw+a+dark+social+feed%3A+top+bar+with+%22For+you%22+%2F+%22Following%22%2C%0Athree+posts+with+avatar%2C+name%2C+handle%2C+text+and+a+stats+row.%0A%0AThe+middle+post+has+a+video+frame.+Inside+that+frame%2C+draw+the+same+feed+again%2C%0Ascaled+down%2C+so+it+recurses+4+levels+deep.%0A%0AAnimate+an+infinite+zoom+into+the+video+frame%3A%0A-+the+zoom%27s+fixed+point+is+chosen+so+that+after+one+cycle%0A++the+nested+frame+exactly+fills+the+screen%0A-+ease+each+cycle+so+it+pauses+briefly+as+a+new+level+lands%0A-+the+end+of+each+cycle+must+match+the+start+pixel+for+pixel%2C+so+it+loops+seamlessly%0A%0AStart+with+a+1.5s+scroll+that+brings+the+post+into+place%2C+then+3+zoom+cycles+of+4s.%0ADrive+everything+from+render%28t%29+and+expose+window.renderAt.%0A%0AThe+trick+that+makes+it+loop%3A%0Apick+the+zoom%27s+fixed+point+so+the+video+frame%0Alands+exactly+where+the+screen+was.%0ALast+frame+%3D+first+frame.+No+cut.&ref=github_prompts&utm_source=github&utm_medium=awesome-ai-prompts&utm_campaign=prompt-claude-opus-5-5) [![AhaPrompt](https://img.shields.io/badge/▶_Watch_HD_Video_on_AhaPrompt-111827?style=for-the-badge)](https://ahaprompt.app/prompt/recursive-social-feed-infinite-zoom?utm_source=github&utm_medium=awesome-ai-prompts)

## Preview

<a href="https://ahaprompt.app/prompt/recursive-social-feed-infinite-zoom?utm_source=github&utm_medium=awesome-ai-prompts"><img src="https://cdn.ahaprompt.app/harvest-media/import-1793333500519-p3trj3.jpg" width="520" alt="Recursive Social Feed Infinite Zoom" /></a>

> 🎬 Video preview (0:14). [Watch full HD video on AhaPrompt](https://ahaprompt.app/prompt/recursive-social-feed-infinite-zoom?utm_source=github&utm_medium=awesome-ai-prompts) or use the **Try This Prompt in Molyin** button above.

## Prompt

```text
Build a single HTML file with one <canvas>, 1080x1350, no assets, no libraries.

Draw a dark social feed: top bar with "For you" / "Following",
three posts with avatar, name, handle, text and a stats row.

The middle post has a video frame. Inside that frame, draw the same feed again,
scaled down, so it recurses 4 levels deep.

Animate an infinite zoom into the video frame:
- the zoom's fixed point is chosen so that after one cycle
  the nested frame exactly fills the screen
- ease each cycle so it pauses briefly as a new level lands
- the end of each cycle must match the start pixel for pixel, so it loops seamlessly

Start with a 1.5s scroll that brings the post into place, then 3 zoom cycles of 4s.
Drive everything from render(t) and expose window.renderAt.

The trick that makes it loop:
pick the zoom's fixed point so the video frame
lands exactly where the screen was.
Last frame = first frame. No cut.
```

## Metadata

- **Model:** [Claude Opus 5.5](../../../models/claude-opus-5-5.md) (Anthropic)
- **Media Type:** `video`
- **Categories:** `Animation`, `Digital Art`, `Motion Graphics`
- **Full Page:** [AhaPrompt](https://ahaprompt.app/prompt/recursive-social-feed-infinite-zoom?utm_source=github&utm_medium=awesome-ai-prompts)
- **Original Source:** https://x.com/elixlune/status/2115839362910818814
