---
slug: "ui-motion-design-morphing-shape-template"
title: "UI Motion Design Morphing Shape Template"
media_type: "video"
model: "claude-opus-5-5"
model_name: "Claude Opus 5.5"
provider: "Anthropic"
categories: ["advertising", "animation", "motion-graphics"]
featured: false
ahaprompt_url: "https://ahaprompt.app/prompt/ui-motion-design-morphing-shape-template?utm_source=github&utm_medium=awesome-ai-prompts"
source_url: "https://x.com/0xPontiuz/status/2112184288271556914"
created_at: "2026-10-20"
---

[← Back to Home](../../../README.md) · [More Claude Opus 5.5 Prompts](../../../models/claude-opus-5-5.md)

# UI Motion Design Morphing Shape Template

[![Try in Molyin](https://img.shields.io/badge/⚡_Try_This_Prompt_in_Molyin-6D28D9?style=for-the-badge)](https://molyin.com/try?type=video&prompt=%3Cinputs%3E%0AAsk+me+for%3A+8+to+12+UI+states+I+want+the+shape+to+become+%28e.g.+button%2C+loader%2C+player%2C+slider%2C+toggle%2C+tabs%2C+chart%2C+command+palette%2C+toast%29%2C+pure+black+and+white+or+one+accent+color%2C+and+a+royalty-free+song+around+120+BPM+%28e.g.+Mixkit%2C+free+for+commercial+use%29.%0A%3C%2Finputs%3E%0A%0A%3Cdirection%3E%0ADribbble-level+UI+motion.+One+shape%2C+never+cut%3A+every+state+is+the+same+element+morphing+its+size%2C+radius+and+color+while+its+content+swaps+with+a+short+blur.+A+cursor+drives+every+change+with+real+clicks+and+drags.+Light+warm-gray+canvas%2C+black+and+white+components%2C+one+clean+UI+font+%28Geist%29.+Springs+everywhere%2C+with+a+tiny+overshoot+at+most.+The+camera+zooms+so+each+state+fills+the+frame.+The+last+frame+matches+the+first%2C+so+it+loops.%0ABanned%3A+bouncy+easing%2C+particle+bursts%2C+glows%2C+gradients+on+UI+chrome%2C+mismatched+icon+strokes%2C+dead+time%2C+anything+that+feels+like+a+template.%0A%3C%2Fdirection%3E%0A%0A%3Cstructure%3E%0A120+BPM%2C+7+bars%2C+something+happens+on+every+beat.%0AButton+%E2%86%92+loader+%E2%86%92+check+%E2%86%92+dynamic+island+%E2%86%92+music+player+with+a+play%2Fpause+morph+%E2%86%92+scrub+the+progress+bar+%E2%86%92+it+becomes+a+volume+slider+that+stretches+when+dragged+past+max+%E2%86%92+a+toggle+flips+on+the+beat+%E2%86%92+the+knob+becomes+a+liquid+tab+indicator+%E2%86%92+the+tabs+open+into+a+chart+that+draws+itself%2C+with+a+tooltip+on+hover+%E2%86%92+it+collapses+into+%E2%8C%98K+%E2%86%92+type+to+filter+%E2%86%92+enter+%E2%86%92+toast+%E2%86%92+back+to+the+button.%0A%3C%2Fstructure%3E%0A%0A%3Cbuild%3E%0A1.+One+HTML+file%2C+square+1440x1440.+Every+style+is+computed+from+time+inside+seek%28t%29%3A+no+CSS+transitions%2C+no+timers%2C+no+state+carried+between+frames.%0A2.+Springs+are+closed-form+step+responses.+A+value+that+changes+target+many+times+is+the+sum+of+one+spring+per+change%2C+so+it+stays+a+pure+function+of+time.%0A3.+The+tab+indicator%27s+two+edges+ride+different+springs%2C+so+the+leading+edge+stretches+ahead+of+the+trailing+one.+Use+the+same+trick+for+the+toggle+knob.%0A4.+Drags+are+direct+manipulation%3A+while+the+cursor+is+held%2C+the+value+is+computed+from+its+position.+On+release+it+springs+back+from+wherever+it+was.%0A5.+Analyze+the+song+w&ref=github_prompts&utm_source=github&utm_medium=awesome-ai-prompts&utm_campaign=prompt-claude-opus-5-5) [![AhaPrompt](https://img.shields.io/badge/▶_Watch_HD_Video_on_AhaPrompt-111827?style=for-the-badge)](https://ahaprompt.app/prompt/ui-motion-design-morphing-shape-template?utm_source=github&utm_medium=awesome-ai-prompts)

## Preview

<a href="https://ahaprompt.app/prompt/ui-motion-design-morphing-shape-template?utm_source=github&utm_medium=awesome-ai-prompts"><img src="https://cdn.ahaprompt.app/harvest-media/import-1792469310573-cwzmnn.jpg" width="520" alt="UI Motion Design Morphing Shape Template" /></a>

> 🎬 Video preview (0:14). [Watch full HD video on AhaPrompt](https://ahaprompt.app/prompt/ui-motion-design-morphing-shape-template?utm_source=github&utm_medium=awesome-ai-prompts) or use the **Try This Prompt in Molyin** button above.

## Prompt

```text
<inputs>
Ask me for: 8 to 12 UI states I want the shape to become (e.g. button, loader, player, slider, toggle, tabs, chart, command palette, toast), pure black and white or one accent color, and a royalty-free song around 120 BPM (e.g. Mixkit, free for commercial use).
</inputs>

<direction>
Dribbble-level UI motion. One shape, never cut: every state is the same element morphing its size, radius and color while its content swaps with a short blur. A cursor drives every change with real clicks and drags. Light warm-gray canvas, black and white components, one clean UI font (Geist). Springs everywhere, with a tiny overshoot at most. The camera zooms so each state fills the frame. The last frame matches the first, so it loops.
Banned: bouncy easing, particle bursts, glows, gradients on UI chrome, mismatched icon strokes, dead time, anything that feels like a template.
</direction>

<structure>
120 BPM, 7 bars, something happens on every beat.
Button → loader → check → dynamic island → music player with a play/pause morph → scrub the progress bar → it becomes a volume slider that stretches when dragged past max → a toggle flips on the beat → the knob becomes a liquid tab indicator → the tabs open into a chart that draws itself, with a tooltip on hover → it collapses into ⌘K → type to filter → enter → toast → back to the button.
</structure>

<build>
1. One HTML file, square 1440x1440. Every style is computed from time inside seek(t): no CSS transitions, no timers, no state carried between frames.
2. Springs are closed-form step responses. A value that changes target many times is the sum of one spring per change, so it stays a pure function of time.
3. The tab indicator's two edges ride different springs, so the leading edge stretches ahead of the trailing one. Use the same trick for the toggle knob.
4. Drags are direct manipulation: while the cursor is held, the value is computed from its position. On release it springs back from wherever it was.
5. Analyze the song with numpy to get the beat grid and start on a downbeat. Place every UI sound by its measured peak.
6. Render with Playwright: 4 subframes per frame, blended with ffmpeg tmix for motion blur at 60fps.
7. Render one frame per beat before the full render. Fix anything off the grid, cramped or hard to read.
</build>

<gotchas>
Never put will-change on anything the camera scales, or the text renders blurry. Text that swaps inside a morphing container needs its own enter and exit timing, or it overlaps. Make the last frame identical to the first, cursor position and speed included, or the loop stutters.
</gotchas>

<start>
Ask me for the inputs, then show me the state list on the beat grid before you write any code.
</start>
```

## Metadata

- **Model:** [Claude Opus 5.5](../../../models/claude-opus-5-5.md) (Anthropic)
- **Media Type:** `video`
- **Categories:** `Advertising`, `Animation`, `Motion Graphics`
- **Full Page:** [AhaPrompt](https://ahaprompt.app/prompt/ui-motion-design-morphing-shape-template?utm_source=github&utm_medium=awesome-ai-prompts)
- **Original Source:** https://x.com/0xPontiuz/status/2112184288271556914
