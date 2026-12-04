---
slug: "ring-carousel-motion-graphic"
title: "Ring Carousel Motion Graphic"
media_type: "video"
model: "claude-opus-5-5"
model_name: "Claude Opus 5.5"
provider: "Anthropic"
categories: ["3d-render", "animation", "motion-graphics"]
featured: false
ahaprompt_url: "https://ahaprompt.app/prompt/ring-carousel-motion-graphic?utm_source=github&utm_medium=awesome-ai-prompts"
source_url: "https://x.com/treyscalez/status/2127349747153297619"
created_at: "2026-11-30"
---

[← Back to Home](../../../README.md) · [More Claude Opus 5.5 Prompts](../../../models/claude-opus-5-5.md)

# Ring Carousel Motion Graphic

[![Try in Molyin](https://img.shields.io/badge/⚡_Try_This_Prompt_in_Molyin-6D28D9?style=for-the-badge)](https://molyin.com/try?type=video&prompt=%3Cinputs%3E%0A-+My+images%3A+the+4+to+10+images+I+attach+to+this+chat.+Use+every+one%2C+in+the+order+I+attach+them.%0A-+Output%3A+one+MP4%2C+1080x1350+%284%3A5%29%2C+30+fps%2C+about+9+seconds%2C+no+sound.%0A-+Background%3A+flat+light+grey+%28%23D9DDE2%29+unless+I+name+another+color.%0A-+If+I+attach+no+images%2C+ask+me+for+them+and+do+nothing+else.%0A%3C%2Finputs%3E%0A%0A%3Cdirection%3E%0AMake+a+%22ring+carousel%22+motion+graphic+using+only+code.+No+After+Effects%2C+no+AI+video+tools%2C+no+stock+footage.%0AThe+look%3A+my+images+become+square+cards+with+rounded+corners%2C+arranged+in+a+circle.+The+whole+ring+spins+like+a+Ferris+wheel%2C+so+every+card+travels+around+the+circle+but+always+stays+upright+and+facing+forward.+The+ring+is+tilted+back+in+3D+perspective%2C+and+the+spins+are+fast+whips+with+motion+blur+that+settle+into+a+calm+drift.%0AIt+should+feel+like+a+clean+designer+portfolio+reel%3A+soft+shadows%2C+lots+of+empty+space%2C+nothing+else+on+screen.%0A%3C%2Fdirection%3E%0A%0A%3Cstructure%3E%0A0.0+to+0.9+s%3A+the+cards+pop+in+one+after+another+%28about+0.08+s+apart%29%2C+each+scaling+up+from+nothing+with+a+small+overshoot.%0A0.9+to+3.1+s%3A+whip+spin+1%2C+one+full+360+degree+turn.%0A3.1+to+3.5+s%3A+calm+drift.%0A3.5+to+5.5+s%3A+whip+spin+2%2C+one+full+turn%2C+while+the+tilt+of+the+ring+eases+to+a+new+angle.%0A5.5+to+6.0+s%3A+calm+drift.%0A6.0+to+8.2+s%3A+whip+spin+3%2C+one+full+turn%2C+while+the+tilt+eases+to+a+third+angle.%0A8.2+to+9.0+s%3A+calm+drift%2C+then+end.%0AThe+ring+never+fully+stops%3A+it+keeps+turning+slowly+%28about+18+degrees+per+second%29+the+whole+time.%0A%3C%2Fstructure%3E%0A%0A%3Cbuild%3E%0A1.+Use+Python+with+OpenCV+and+NumPy.+Pipe+raw+frames+straight+into+ffmpeg+%28libx264%2C+crf+17%2C+yuv420p%29.+Do+not+save+a+PNG+per+frame.%0A2.+Cards%3A+crop+each+image+to+a+square+around+its+most+interesting+area%2C+resize+to+380+px%2C+round+the+corners+%28radius+about+13%25+of+the+card%29%2C+and+add+a+soft+dark+drop+shadow+below+it+%28blur+about+18+px%2C+35+to+40%25+opacity%29.%0A3.+Ring%3A+place+the+cards+on+a+circle+of+radius+370+px%2C+spaced+360+%2F+%28number+of+cards%29+degrees+apart%2C+on+a+flat+transparent+canvas+of+1500x1500.+Neighbouring+cards+should+overlap+sli&ref=github_prompts&utm_source=github&utm_medium=awesome-ai-prompts&utm_campaign=prompt-claude-opus-5-5) [![AhaPrompt](https://img.shields.io/badge/▶_Watch_HD_Video_on_AhaPrompt-111827?style=for-the-badge)](https://ahaprompt.app/prompt/ring-carousel-motion-graphic?utm_source=github&utm_medium=awesome-ai-prompts)

## Preview

<a href="https://ahaprompt.app/prompt/ring-carousel-motion-graphic?utm_source=github&utm_medium=awesome-ai-prompts"><img src="https://cdn.ahaprompt.app/harvest-media/import-1796076488973-u0f72j.jpg" width="520" alt="Ring Carousel Motion Graphic" /></a>

> 🎬 Video preview (0:09). [Watch full HD video on AhaPrompt](https://ahaprompt.app/prompt/ring-carousel-motion-graphic?utm_source=github&utm_medium=awesome-ai-prompts) or use the **Try This Prompt in Molyin** button above.

## Prompt

```text
<inputs>
- My images: the 4 to 10 images I attach to this chat. Use every one, in the order I attach them.
- Output: one MP4, 1080x1350 (4:5), 30 fps, about 9 seconds, no sound.
- Background: flat light grey (#D9DDE2) unless I name another color.
- If I attach no images, ask me for them and do nothing else.
</inputs>

<direction>
Make a "ring carousel" motion graphic using only code. No After Effects, no AI video tools, no stock footage.
The look: my images become square cards with rounded corners, arranged in a circle. The whole ring spins like a Ferris wheel, so every card travels around the circle but always stays upright and facing forward. The ring is tilted back in 3D perspective, and the spins are fast whips with motion blur that settle into a calm drift.
It should feel like a clean designer portfolio reel: soft shadows, lots of empty space, nothing else on screen.
</direction>

<structure>
0.0 to 0.9 s: the cards pop in one after another (about 0.08 s apart), each scaling up from nothing with a small overshoot.
0.9 to 3.1 s: whip spin 1, one full 360 degree turn.
3.1 to 3.5 s: calm drift.
3.5 to 5.5 s: whip spin 2, one full turn, while the tilt of the ring eases to a new angle.
5.5 to 6.0 s: calm drift.
6.0 to 8.2 s: whip spin 3, one full turn, while the tilt eases to a third angle.
8.2 to 9.0 s: calm drift, then end.
The ring never fully stops: it keeps turning slowly (about 18 degrees per second) the whole time.
</structure>

<build>
1. Use Python with OpenCV and NumPy. Pipe raw frames straight into ffmpeg (libx264, crf 17, yuv420p). Do not save a PNG per frame.
2. Cards: crop each image to a square around its most interesting area, resize to 380 px, round the corners (radius about 13% of the card), and add a soft dark drop shadow below it (blur about 18 px, 35 to 40% opacity).
3. Ring: place the cards on a circle of radius 370 px, spaced 360 / (number of cards) degrees apart, on a flat transparent canvas of 1500x1500. Neighbouring cards should overlap slightly; if they don't, shrink the radius.
4. Upright cards: move each card's position around the circle, but never rotate the card with the ring. Add only a small lean into the spin, proportional to spin speed and capped at 14 degrees.
5. Spin easing: for each whip, add 360 degrees using a sharp ease in and out (a power 5 in-out curve), so it starts slowly, snaps through the middle, and settles slowly.
6. 3D tilt: warp the whole flat canvas with a perspective transform, as if it were tilted back about its horizontal axis and rolled slightly. Use these poses (tilt, roll): (36, -12), then (24, 10), then (40, -9). Focal length about 2300 px, overall scale about 0.86, centred in the frame.
7. Motion blur: render 10 sub-frames spread over half of each frame's duration and average them.
8. Before the full render, draw 4 test frames (pop-in, mid-whip, between whips, final) and look at them. Fix anything off, then render once.
</build>

<gotchas>
- If the cards spin on their own axis and end up sideways or upside down, step 4 is wrong. They must stay upright.
- Do not skip the motion blur. Without it the whips look like stutter, not speed.
- Composite with premultiplied alpha, or the shadows and card edges get dark halos.
- Do not tilt more than about 45 degrees. Past that the cards flatten into slivers.
- Do not stretch images to fit the square. Crop them.
- Small or low-resolution images are fine, but never upscale a card beyond 380 px.
- No text, logos, borders or extra effects unless I ask.
- Keep the same card order throughout. Do not reshuffle between spins.
</gotchas>

<start>
Check that my images are attached. Then build the test frames, show me nothing until the final video is rendered, and send the MP4 with one line on the specs. After that, ask me if I want changes to speed, tilt, card size or format.
</start>
```

## Metadata

- **Model:** [Claude Opus 5.5](../../../models/claude-opus-5-5.md) (Anthropic)
- **Media Type:** `video`
- **Categories:** `3D Render`, `Animation`, `Motion Graphics`
- **Full Page:** [AhaPrompt](https://ahaprompt.app/prompt/ring-carousel-motion-graphic?utm_source=github&utm_medium=awesome-ai-prompts)
- **Original Source:** https://x.com/treyscalez/status/2127349747153297619
