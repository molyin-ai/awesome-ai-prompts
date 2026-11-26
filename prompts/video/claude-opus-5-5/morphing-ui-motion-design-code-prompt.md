---
slug: "morphing-ui-motion-design-code-prompt"
title: "Morphing UI Motion Design Code Prompt"
media_type: "video"
model: "claude-opus-5-5"
model_name: "Claude Opus 5.5"
provider: "Anthropic"
categories: ["animation", "minimalist", "motion-graphics"]
featured: false
ahaprompt_url: "https://ahaprompt.app/prompt/morphing-ui-motion-design-code-prompt?utm_source=github&utm_medium=awesome-ai-prompts"
source_url: "https://x.com/0xMareep/status/2112179570854047778"
created_at: "2026-10-20"
---

[← Back to Home](../../../README.md) · [More Claude Opus 5.5 Prompts](../../../models/claude-opus-5-5.md)

# Morphing UI Motion Design Code Prompt

[![Try in Molyin](https://img.shields.io/badge/⚡_Try_This_Prompt_in_Molyin-6D28D9?style=for-the-badge)](https://molyin.com/try?type=video&prompt=Ask+me+for%3A+8+to+12+UI+states+I+want+the+shape+to+morph+into+%28e.g.+button%2C+loader%2C+player%2C+slider%2C+toggle%2C+tabs%2C+chart%2C+command+palette%2C+toast%29%2C+black+and+white+or+a+single+accent+color%2C+and+a+royalty-free+song+around+120+BPM+%28e.g.+Mixkit%2C+free+for+commercial+use%29.%0A%0A%3Cdirection%3E%0ADribbble-level+UI+motion.+One+shape%2C+zero+cuts%3A+every+state+is+the+same+element+morphing+its+size%2C+radius+and+color+while+its+content+swaps+with+a+short+blur.%0AA+cursor+drives+every+change+with+real+clicks+and+drags.+Light+warm-gray+canvas%2C+black+and+white+components%2C+one+clean+UI+font+%28Geist%29.%0ASprings+everywhere%2C+with+just+a+tiny+overshoot.+The+camera+zooms+so+each+state+fills+the+entire+frame.+The+final+frame+matches+the+first+frame%2C+so+it+loops+perfectly.%0ABanned%3A+bouncy+easing%2C+particle+bursts%2C+glows%2C+gradients+on+UI+chrome%2C+mismatched+icon+strokes%2C+dead+time%2C+anything+that+looks+like+a+template.%0A%3C%2Fdirection%3E%0A%0A%3Cstructure%3E%0A120+BPM%2C+7+bars%2C+something+happens+on+every+beat.%0AButton+%E2%86%92+loader+%E2%86%92+check+%E2%86%92+dynamic+island+%E2%86%92+music+player+with+a+play%2Fpause+morph+%E2%86%92+scrub+the+progress+bar+%E2%86%92+it+transforms+into+a+volume+slider+that+stretches+when+dragged+past+max+%E2%86%92+a+toggle+flips+on+the+beat+%E2%86%92+the+knob+becomes+a+liquid+tab+indicator+%E2%86%92+the+tabs+expand+into+a+chart+that+draws+itself%2C+with+a+tooltip+on+hover+%E2%86%92+it+collapses+into+%E2%8C%98K+%E2%86%92+type+to+filter+%E2%86%92+enter+%E2%86%92+toast+%E2%86%92+back+to+the+button.%0A%3C%2Fstructure%3E%0A%0A%3Cbuild%3E%0AOne+HTML+file%2C+square+1440x1440.+Every+style+is+computed+from+time+inside+seek%28t%29%3A+no+CSS+transitions%2C+no+timers%2C+no+state+carried+between+frames.%0ASprings+use+closed-form+step+responses.+A+value+that+changes+targets+multiple+times+is+the+sum+of+one+spring+per+change%2C+so+it+stays+a+pure+function+of+time.%0AThe+tab+indicator%27s+two+edges+follow+separate+springs%2C+so+the+leading+edge+stretches+ahead+of+the+trailing+one.+Use+the+same+trick+for+the+toggle+knob.%0ADrags+use+direct+manipulation%3A+while+the+cursor+is+held%2C+the+value+is+calculated+from+its+position.+On+release+it+springs+back+from+wherever+it+was.%0AAnalyze+t&ref=github_prompts&utm_source=github&utm_medium=awesome-ai-prompts&utm_campaign=prompt-claude-opus-5-5) [![AhaPrompt](https://img.shields.io/badge/▶_Watch_HD_Video_on_AhaPrompt-111827?style=for-the-badge)](https://ahaprompt.app/prompt/morphing-ui-motion-design-code-prompt?utm_source=github&utm_medium=awesome-ai-prompts)

## Preview

<a href="https://ahaprompt.app/prompt/morphing-ui-motion-design-code-prompt?utm_source=github&utm_medium=awesome-ai-prompts"><img src="https://cdn.ahaprompt.app/harvest-media/import-1792469325749-q9d9i4.jpg" width="520" alt="Morphing UI Motion Design Code Prompt" /></a>

> 🎬 Video preview (0:14). [Watch full HD video on AhaPrompt](https://ahaprompt.app/prompt/morphing-ui-motion-design-code-prompt?utm_source=github&utm_medium=awesome-ai-prompts) or use the **Try This Prompt in Molyin** button above.

## Prompt

```text
Ask me for: 8 to 12 UI states I want the shape to morph into (e.g. button, loader, player, slider, toggle, tabs, chart, command palette, toast), black and white or a single accent color, and a royalty-free song around 120 BPM (e.g. Mixkit, free for commercial use).

<direction>
Dribbble-level UI motion. One shape, zero cuts: every state is the same element morphing its size, radius and color while its content swaps with a short blur.
A cursor drives every change with real clicks and drags. Light warm-gray canvas, black and white components, one clean UI font (Geist).
Springs everywhere, with just a tiny overshoot. The camera zooms so each state fills the entire frame. The final frame matches the first frame, so it loops perfectly.
Banned: bouncy easing, particle bursts, glows, gradients on UI chrome, mismatched icon strokes, dead time, anything that looks like a template.
</direction>

<structure>
120 BPM, 7 bars, something happens on every beat.
Button → loader → check → dynamic island → music player with a play/pause morph → scrub the progress bar → it transforms into a volume slider that stretches when dragged past max → a toggle flips on the beat → the knob becomes a liquid tab indicator → the tabs expand into a chart that draws itself, with a tooltip on hover → it collapses into ⌘K → type to filter → enter → toast → back to the button.
</structure>

<build>
One HTML file, square 1440x1440. Every style is computed from time inside seek(t): no CSS transitions, no timers, no state carried between frames.
Springs use closed-form step responses. A value that changes targets multiple times is the sum of one spring per change, so it stays a pure function of time.
The tab indicator's two edges follow separate springs, so the leading edge stretches ahead of the trailing one. Use the same trick for the toggle knob.
Drags use direct manipulation: while the cursor is held, the value is calculated from its position. On release it springs back from wherever it was.
Analyze the song with numpy to find the beat grid and start on a downbeat. Align every UI sound by its measured peak.
Render with Playwright: 4 subframes per frame, blended with ffmpeg tmix for motion blur at 60fps.
Render one frame per beat before the full render. Fix anything off the grid, cramped or hard to read.
</build>

<gotchas>
Never put will-change on anything the camera scales or the text renders blurry.
Text that swaps inside a morphing container needs its own enter and exit timing or it overlaps.
Make the last frame identical to the first, including cursor position and speed, or the loop stutters.
</gotchas>

<start>
Ask me for the inputs, then show me the state list on the beat grid before writing any code.
</start>
```

## Metadata

- **Model:** [Claude Opus 5.5](../../../models/claude-opus-5-5.md) (Anthropic)
- **Media Type:** `video`
- **Categories:** `Animation`, `Minimalist`, `Motion Graphics`
- **Full Page:** [AhaPrompt](https://ahaprompt.app/prompt/morphing-ui-motion-design-code-prompt?utm_source=github&utm_medium=awesome-ai-prompts)
- **Original Source:** https://x.com/0xMareep/status/2112179570854047778
