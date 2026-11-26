---
slug: "kurzgesagt-style-animated-explainer-in-code"
title: "Kurzgesagt-style animated explainer in code"
media_type: "video"
model: "claude-opus-5-5"
model_name: "Claude Opus 5.5"
provider: "Anthropic"
categories: ["animation", "motion-graphics", "space"]
featured: false
ahaprompt_url: "https://ahaprompt.app/prompt/kurzgesagt-style-animated-explainer-in-code?utm_source=github&utm_medium=awesome-ai-prompts"
source_url: "https://x.com/finnardley/status/2114305886420086817"
created_at: "2026-10-26"
---

[← Back to Home](../../../README.md) · [More Claude Opus 5.5 Prompts](../../../models/claude-opus-5-5.md)

# Kurzgesagt-style animated explainer in code

[![Try in Molyin](https://img.shields.io/badge/⚡_Try_This_Prompt_in_Molyin-6D28D9?style=for-the-badge)](https://molyin.com/try?type=video&prompt=Ask+me+for%3A+one+topic+as+a+%22what+if%22+question+%28default%3A+%22What+if+the+Sun+vanished%3F%22%29%2C+the+length+%28default+30+seconds%29%2C+and+whether+I+have+an+ElevenLabs+key+%28if+not%2C+use+a+free+local+voice%29.%0A%0AA+Kurzgesagt-style+animated+explainer+at+1920x1080%2C+30fps%2C+drawn+entirely+in+code%3A+one+2D+canvas+plus+one+WebGL+canvas+for+planets.%0ASpace%3A+a+vertical+gradient+%23081d2c+to+%23102348%2C+five+huge+parallax+nebula+blobs+%28teal+rgb+24%2C150%2C160+at+20%25%2C+blue+40%2C95%2C195+at+16%25%2C+coral+220%2C95%2C110+at+10%25%2C+indigo+60%2C70%2C175+at+15%25%29%2C+three+star+layers+at+parallax+depths+.12%2F.35%2F.6+that+twinkle%2C+40%25+of+the+near+stars+drawn+as+4-point+sparkles.%0AThe+Sun%3A+radius+300px%2C+half+off+the+left+edge.+A+radial+gradient+%23fff7dc+to+%23ffc857+to+%23ff8f4a+with+an+offset+highlight%2C+additive+halo+rings+at+1.23%2F1.48%2F1.76%2F2.1x+the+radius%2C+18+faint+rotating+ray+wedges%2C+28+drifting+glowing+granules+on+its+surface.%0AEarth%3A+an+orthographic+sphere+in+a+fragment+shader%2C+4x+supersampled%2C+from+a+2048x1024+map+painted+from+longitude%2Flatitude+polygons%3A+land+%235fc47a%2C+forest+%2348ad6b%2C+desert+%23f5c75f%2C+rainforest+%233a9d62%2C+ice+%23f1f8ff%2C+ocean+gradient+%234dc7eb+to+%231a66b8%2C+white+capsule+clouds.+Tilt+.26+rad%2C+spin+.55+degrees+per+second.+Day%2Fnight+uses+smoothstep%28-.12%2C+.24%2C+N%C2%B7L%29+with+the+light+direction+recomputed+from+Sun+to+Earth+every+frame.+Navy+night+side+with+%7E380+warm+city+lights%2C+a+coral+band+on+the+terminator%2C+a+cyan+rim%2C+ocean+specular%2C+an+atmosphere+halo+that+is+stronger+on+the+lit+side.%0AA+small+astronaut+mascot+%28%7E180px%29+built+from+rounded+rectangles%3A+suit+%23f3f7fb%2C+orange+%23ff8f4a+boots%2C+a+visor+gradient+%231f5a73+to+%230a1c2c+with+glowing+cyan+eyes+that+look+at+whatever+matters%2C+a+blinking+antenna+light%2C+an+idle+bob%2C+squash+and+stretch+on+every+pose.%0AType%3A+Fredoka+600%2F700+only.+Captions+in+caps+with+3-6px+letter+spacing+in+teal+%238fd8e6%2C+gold+%23ffd98a+or+white%2C+sitting+in+rounded+pills+of+rgb%286%2C20%2C40%29+at+62%25.+Every+line+of+text+rises+1.3x+its+own+height+through+a+clip+on+an+ease-out-quint.%0AFinish%3A+a+vignette+to+rgba%284%2C4%2C20%2C.45%29+and+a+6%25+fi&ref=github_prompts&utm_source=github&utm_medium=awesome-ai-prompts&utm_campaign=prompt-claude-opus-5-5) [![AhaPrompt](https://img.shields.io/badge/▶_Watch_HD_Video_on_AhaPrompt-111827?style=for-the-badge)](https://ahaprompt.app/prompt/kurzgesagt-style-animated-explainer-in-code?utm_source=github&utm_medium=awesome-ai-prompts)

## Preview

<a href="https://ahaprompt.app/prompt/kurzgesagt-style-animated-explainer-in-code?utm_source=github&utm_medium=awesome-ai-prompts"><img src="https://cdn.ahaprompt.app/harvest-media/import-1792988524767-f7mhk9.jpg" width="520" alt="Kurzgesagt-style animated explainer in code" /></a>

> 🎬 Video preview (0:30). [Watch full HD video on AhaPrompt](https://ahaprompt.app/prompt/kurzgesagt-style-animated-explainer-in-code?utm_source=github&utm_medium=awesome-ai-prompts) or use the **Try This Prompt in Molyin** button above.

## Prompt

```text
Ask me for: one topic as a "what if" question (default: "What if the Sun vanished?"), the length (default 30 seconds), and whether I have an ElevenLabs key (if not, use a free local voice).

A Kurzgesagt-style animated explainer at 1920x1080, 30fps, drawn entirely in code: one 2D canvas plus one WebGL canvas for planets.
Space: a vertical gradient #081d2c to #102348, five huge parallax nebula blobs (teal rgb 24,150,160 at 20%, blue 40,95,195 at 16%, coral 220,95,110 at 10%, indigo 60,70,175 at 15%), three star layers at parallax depths .12/.35/.6 that twinkle, 40% of the near stars drawn as 4-point sparkles.
The Sun: radius 300px, half off the left edge. A radial gradient #fff7dc to #ffc857 to #ff8f4a with an offset highlight, additive halo rings at 1.23/1.48/1.76/2.1x the radius, 18 faint rotating ray wedges, 28 drifting glowing granules on its surface.
Earth: an orthographic sphere in a fragment shader, 4x supersampled, from a 2048x1024 map painted from longitude/latitude polygons: land #5fc47a, forest #48ad6b, desert #f5c75f, rainforest #3a9d62, ice #f1f8ff, ocean gradient #4dc7eb to #1a66b8, white capsule clouds. Tilt .26 rad, spin .55 degrees per second. Day/night uses smoothstep(-.12, .24, N·L) with the light direction recomputed from Sun to Earth every frame. Navy night side with ~380 warm city lights, a coral band on the terminator, a cyan rim, ocean specular, an atmosphere halo that is stronger on the lit side.
A small astronaut mascot (~180px) built from rounded rectangles: suit #f3f7fb, orange #ff8f4a boots, a visor gradient #1f5a73 to #0a1c2c with glowing cyan eyes that look at whatever matters, a blinking antenna light, an idle bob, squash and stretch on every pose.
Type: Fredoka 600/700 only. Captions in caps with 3-6px letter spacing in teal #8fd8e6, gold #ffd98a or white, sitting in rounded pills of rgb(6,20,40) at 62%. Every line of text rises 1.3x its own height through a clip on an ease-out-quint.
Finish: a vignette to rgba(4,4,20,.45) and a 6% film grain re-randomized 24 times per second.
Banned: outlines, flares or loops on the Sun's edge, static infographic strips, full stops in on-screen text, text that fades in whole, AI images or AI video, Kurzgesagt's own characters, bird or music.

30 seconds, every line of narration gets a camera move or a transformation, nothing ever holds still.
Tight on the Sun at 2.25x (0s) → on the word "vanished" it swells 6% for 0.22s, collapses in 0.33s, then a white flash and a shockwave ring (1s) → pull back to 1x revealing Earth still lit and the astronaut staring at the empty spot (1.6-3s) → on "eight" an 8:20 countdown slams in from 1.7x to 1x and starts ticking, a "LAST LIGHT" label rides the edge of the growing dark disc (3.2s) → dive to 2.3x on Earth with light streaks flowing in (5.6s) → on "you" a YOU pin drops (7s) → on "left" a photon lands on the pin with "THIS LIGHT LEFT THE SUN / 8 MIN 20 SEC AGO" (7.5s) → on "play" the pin morphs into a play button, "YOU PRESSED PLAY / 15 SEC AGO" (8.8s) → one pull-back from 2.4x to a 0.3x orbit view, "LAST LIGHT" and "GRAVITY" riding the ring (9.6-12.5s) → on "nothing" a dotted circle at the empty centre (13.4s) → on "hits" the darkness sweeps Earth in 0.7s, city lights pop on, the countdown turns gold at 0:00 (15.8s) → on "black" the background fades almost to black (17.4s) → Jupiter appears, "STILL SHINING FOR 1 HOUR+" (17.9s) → zoom out, a dashed tangent line, "30 KM/S" as Earth flies straight off (20.8s) → a thermometer counts 15 to -70°C while frost grows from the poles (22.8s) → a 0.8s rewind on a separate story clock (24.3s) → sunglasses drop onto the astronaut (25.2s) → a photon tagged "8:20 OLD", then the title (27.7s).
For any other topic, keep the same shape: the event happens on its word, pull back to show scale, dive in to make it personal ("you"), pull back out, the consequence with a live counter, an escalation, a funny beat with the mascot, a callback and the title.

1. One HTML file. Every frame is a pure function of time: https://t.co/lT4Z2IvSIB(t) draws frame t. No timers, no CSS animation.
2. Camera moves on easeInOutCubic, zoom is interpolated in log space, every pop is a damped spring (damping .42-.5, frequency 12-16).
3. Voice: ElevenLabs eleven_v4 with a designed voice (calm, warm, curious male, late 30s, crisp, light neutral European English), stability .5, similarity .75, generated with timestamps. Without a key, use kokoro-onnx locally and get word times with faster-whisper. Every animation event fires on its word. About 165 words per minute, 0.24s between sentences, a 0.36s beat before the big reveal.
4. The darkness front: any pixel within the front's radius from the Sun turns to night with a 30px soft edge. The front moves at ~47px/s and ramps to 700px/s near Earth.
5. Keep two clocks: ambient time for twinkle, spin and bob, and a separate story clock for events, so a rewind stays consistent.
6. Render with Playwright in headless Edge with the GPU: seek every frame at 30fps and blend 2 subframes (shutter 0.6) for motion blur, then encode with libx264 at CRF 16 for the master and CRF 20 for delivery.
7. Sound: a calm royalty-free space music bed 7dB under the voice, timed so its natural ending lands on the title, swelling 5dB under the title. One downloaded royalty-free sound effect per event kind (collapse, impact, pull-back whoosh, countdown tick, dive, pin tap, photon land, play click, light hit, reveal, frost, rewind), each peak-aligned to its frame and 4-10dB under the voice. Master with gain plus a limiter to -14 LUFS, -2.2dB true peak.
```

## Metadata

- **Model:** [Claude Opus 5.5](../../../models/claude-opus-5-5.md) (Anthropic)
- **Media Type:** `video`
- **Categories:** `Animation`, `Motion Graphics`, `Space`
- **Full Page:** [AhaPrompt](https://ahaprompt.app/prompt/kurzgesagt-style-animated-explainer-in-code?utm_source=github&utm_medium=awesome-ai-prompts)
- **Original Source:** https://x.com/finnardley/status/2114305886420086817
