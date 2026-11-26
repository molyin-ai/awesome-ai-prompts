---
slug: "beat-synced-product-launch-video-prompt"
title: "Beat-Synced Product Launch Video Prompt"
media_type: "video"
model: "claude-opus-5-5"
model_name: "Claude Opus 5.5"
provider: "Anthropic"
categories: ["advertising", "cinematic", "minimalist"]
featured: false
ahaprompt_url: "https://ahaprompt.app/prompt/beat-synced-product-launch-video-prompt?utm_source=github&utm_medium=awesome-ai-prompts"
source_url: "https://x.com/0xAiky/status/2112177025699942555"
created_at: "2026-10-20"
---

[← Back to Home](../../../README.md) · [More Claude Opus 5.5 Prompts](../../../models/claude-opus-5-5.md)

# Beat-Synced Product Launch Video Prompt

[![Try in Molyin](https://img.shields.io/badge/⚡_Try_This_Prompt_in_Molyin-6D28D9?style=for-the-badge)](https://molyin.com/try?type=video&prompt=%3Cinputs%3E%0AAsk+me+for%3A+the+product+name+and+a+one-line+promise%2C+3+to+5+UI+moments+to+show%2C+one+accent+color%2C+10+to+20+real+vertical+clips+I+own%2C+and+a+royalty-free+song+with+a+clear+drop+%28e.g.+Mixkit%2C+free+for+commercial+use%29.%0A%3C%2Finputs%3E%0A%0A%3Cdirection%3E%0AHigh-end+minimal.+One+idea+per+shot%2C+plenty+of+empty+space%2C+one+accent+color%2C+one+clean+sans+%28Geist+or+Inter%29+with+tight+tracking.%0AMasked+type+reveals%2C+match+cuts%2C+one+consistent+camera+language.%0AReal+footage+only%2C+never+placeholder+cards.+No+full+stops+in+on-screen+text.%0ABanned%3A+shockwave+rings%2C+particle+bursts%2C+RGB+split%2C+camera+shake%2C+lens+flares%2C+neon+glows%2C+grid+floors%2C+flashing+backgrounds%2C+bouncy+easing.%0A%3C%2Fdirection%3E%0A%0A%3Cstructure%3E%0A10+bars+at+120+BPM%2C+2+seconds+each.%0ABar+1%3A+the+hook+appears+word+by+word+on+the+beats.%0ABar+2%3A+one+hook+word+morphs+into+the+product+UI.+A+cursor+types+and+clicks.%0AThe+drop%3A+a+circle+expands+out+of+the+button+into+a+dark+scene.%0AThen+one+move+per+bar%3A%0Aa+wall+of+real+clips+with+a+scan+line+and+3+winners%0Athe+key+output+revealed+as+big+type%0Aa+3D+carousel+of+real+videos+with+floor+reflections+and+a+motion-blurred+whip+onto+one+hero+clip%0Athe+hero+inside+a+phone+next+to+a+panel+that+flips+into+results%0Abig+stats+on+push+cuts%0Aa+3-word+ticker%0Aa+logo+reveal%0Aa+fade+to+black%0A%3C%2Fstructure%3E%0A%0A%3Cbuild%3E%0AOne+HTML+file+at+1920x1080.+Every+style+is+calculated+from+time+inside+https%3A%2F%2Ft.co%2FknoJJfMFI5%28t%29%3A+no+CSS+animations%2C+no+timers%2C+no+state+between+frames.%0AReal+video%3A+extract+clips+into+30fps+JPEG+sequences+with+ffmpeg+and+swap+img+sources+per+frame.+seek+awaits+the+image+decodes.%0AAnalyze+the+song+with+numpy%3A+tempo%2C+beat+grid%2C+energy+per+bar%2C+and+the+drop.+Calibrate+the+grid+to+the+actual+kick+hits.+Every+cut+lands+on+a+downbeat%2C+every+UI+hit+on+a+beat.%0ARender+with+Playwright%3A+3+subframes+per+frame+at+t+minus%2C+at%2C+and+plus+1%2F240s%2C+then+blend+with+ffmpeg+tmix+for+real+motion+blur+at+60fps.%0APlace+every+sound+effect+so+its+measured+peak%2C+not+its+file+start%2C+lands+on+the+event.+Keep+the+effects+quiet+beneath+the+musi&ref=github_prompts&utm_source=github&utm_medium=awesome-ai-prompts&utm_campaign=prompt-claude-opus-5-5) [![AhaPrompt](https://img.shields.io/badge/▶_Watch_HD_Video_on_AhaPrompt-111827?style=for-the-badge)](https://ahaprompt.app/prompt/beat-synced-product-launch-video-prompt?utm_source=github&utm_medium=awesome-ai-prompts)

## Preview

<a href="https://ahaprompt.app/prompt/beat-synced-product-launch-video-prompt?utm_source=github&utm_medium=awesome-ai-prompts"><img src="https://cdn.ahaprompt.app/harvest-media/import-1792469343316-jgwno0.jpg" width="520" alt="Beat-Synced Product Launch Video Prompt" /></a>

> 🎬 Video preview (0:20). [Watch full HD video on AhaPrompt](https://ahaprompt.app/prompt/beat-synced-product-launch-video-prompt?utm_source=github&utm_medium=awesome-ai-prompts) or use the **Try This Prompt in Molyin** button above.

## Prompt

```text
<inputs>
Ask me for: the product name and a one-line promise, 3 to 5 UI moments to show, one accent color, 10 to 20 real vertical clips I own, and a royalty-free song with a clear drop (e.g. Mixkit, free for commercial use).
</inputs>

<direction>
High-end minimal. One idea per shot, plenty of empty space, one accent color, one clean sans (Geist or Inter) with tight tracking.
Masked type reveals, match cuts, one consistent camera language.
Real footage only, never placeholder cards. No full stops in on-screen text.
Banned: shockwave rings, particle bursts, RGB split, camera shake, lens flares, neon glows, grid floors, flashing backgrounds, bouncy easing.
</direction>

<structure>
10 bars at 120 BPM, 2 seconds each.
Bar 1: the hook appears word by word on the beats.
Bar 2: one hook word morphs into the product UI. A cursor types and clicks.
The drop: a circle expands out of the button into a dark scene.
Then one move per bar:
a wall of real clips with a scan line and 3 winners
the key output revealed as big type
a 3D carousel of real videos with floor reflections and a motion-blurred whip onto one hero clip
the hero inside a phone next to a panel that flips into results
big stats on push cuts
a 3-word ticker
a logo reveal
a fade to black
</structure>

<build>
One HTML file at 1920x1080. Every style is calculated from time inside https://t.co/knoJJfMFI5(t): no CSS animations, no timers, no state between frames.
Real video: extract clips into 30fps JPEG sequences with ffmpeg and swap img sources per frame. seek awaits the image decodes.
Analyze the song with numpy: tempo, beat grid, energy per bar, and the drop. Calibrate the grid to the actual kick hits. Every cut lands on a downbeat, every UI hit on a beat.
Render with Playwright: 3 subframes per frame at t minus, at, and plus 1/240s, then blend with ffmpeg tmix for real motion blur at 60fps.
Place every sound effect so its measured peak, not its file start, lands on the event. Keep the effects quiet beneath the music. Loudnorm to -14 LUFS.
Check 20 or more frames before the full render. Fix anything cluttered, overlapping, or difficult to read.
</build>

<gotchas>
Never set opacity or filter on a preserve-3d element, because it flattens and both faces become visible.
Fade its wrapper instead.
Measure element positions at runtime for accurate match cuts.
Only use music and sound effects with licenses that allow commercial use.
</gotchas>

<start>
Ask me for the inputs, then show me a storyboard with every timing mapped to the beat grid before writing any code.
</start>
```

## Metadata

- **Model:** [Claude Opus 5.5](../../../models/claude-opus-5-5.md) (Anthropic)
- **Media Type:** `video`
- **Categories:** `Advertising`, `Cinematic`, `Minimalist`
- **Full Page:** [AhaPrompt](https://ahaprompt.app/prompt/beat-synced-product-launch-video-prompt?utm_source=github&utm_medium=awesome-ai-prompts)
- **Original Source:** https://x.com/0xAiky/status/2112177025699942555
