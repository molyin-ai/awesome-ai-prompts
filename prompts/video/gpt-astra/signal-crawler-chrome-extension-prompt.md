---
slug: "signal-crawler-chrome-extension-prompt"
title: "Signal Crawler Chrome Extension Prompt"
media_type: "video"
model: "gpt-astra"
model_name: "GPT-6 Astra"
provider: "OpenAI"
categories: ["advertising", "animation", "motion-graphics"]
featured: false
ahaprompt_url: "https://ahaprompt.app/prompt/signal-crawler-chrome-extension-prompt?utm_source=github&utm_medium=awesome-ai-prompts"
source_url: "https://x.com/Prompt0Guy/status/2106285333964849282"
created_at: "2026-10-04"
---

[← Back to Home](../../../README.md) · [More GPT-6 Astra Prompts](../../../models/gpt-astra.md)

# Signal Crawler Chrome Extension Prompt

[![Try in Molyin](https://img.shields.io/badge/⚡_Try_This_Prompt_in_Molyin-6D28D9?style=for-the-badge)](https://molyin.com/try?type=video&prompt=Build+a+Chrome+extension+called+Signal+Crawler+using+Manifest+V3.%0A%0AThe+extension+should+help+me+find+business+problems+in+public+web+pages.+It+must+work+on+the+page+I+have+open%2C+not+silently+crawl+other+sites.%0A%0ACORE+EXPERIENCE%0A%0AWhen+I+click+the+extension+icon%2C+a+small+animated+crawler+appears+on+the+page.+It+moves+between+readable+text+blocks%2C+visually+scans+them+and+highlights+useful+passages.+A+floating+panel+shows+what+it+has+found+in+real+time.%0A%0AClicking+the+icon+again+removes+the+crawler%2C+panel%2C+highlights+and+all+changes+to+the+page.%0A%0AWHAT+TO+ANALYZE%0A%0ASupport+three+source+types%3A%0A%0A1.+Job+posts%3A+look+for+manual%2C+repetitive+work%2C+slow+workflows+and+tasks+that+could+be+automated.%0A2.+Customer+reviews%3A+look+for+repeated+complaints%2C+workarounds%2C+missing+features+and+problems+that+cost+the+customer+time+or+money.%0A3.+Product+and+company+pages%3A+look+for+what+the+business+sells%2C+who+it+serves+and+how+a+proposed+fix+could+fit+its+existing+workflow.%0A%0AIgnore+navigation%2C+ads%2C+cookie+banners%2C+forms%2C+code+blocks+and+hidden+text.+Handle+pages+that+load+more+content+while+scrolling.%0A%0ATHE+CRAWLER%0A%0ADraw+the+crawler+on+a+transparent+canvas+above+the+page+without+blocking+clicks+or+text+selection.+Give+it+a+compact+body%2C+eight+jointed+legs+and+visible+stepping+motion.%0A%0AIt+should+move+automatically+from+one+relevant+text+block+to+another.+When+it+finds+a+useful+passage%2C+pause+briefly%2C+place+a+foot+near+it%2C+highlight+the+passage+and+send+a+small+animated+signal+from+that+passage+to+the+floating+panel.%0A%0AUse+a+restrained+visual+style%3A+warm+yellow+for+findings%2C+white+for+the+body%2C+dark+outlines+and+a+subtle+glow.+Movement+should+feel+quick+and+alive%2C+but+the+text+must+remain+readable.%0A%0ASIGNAL+BOARD%0A%0AFor+each+finding%2C+show%3A%0A%0A-+the+exact+quote%0A-+the+page+title+and+URL%0A-+the+type+of+signal%0A-+the+problem+it+suggests%0A-+how+many+similar+signals+have+been+found%0A%0AGroup+related+findings+into+clusters.+Do+not+treat+one+isolated+sentence+as+a+proven+market.+Make+repeated+evidence+visually+more+prom&ref=github_prompts&utm_source=github&utm_medium=awesome-ai-prompts&utm_campaign=prompt-gpt-astra) [![AhaPrompt](https://img.shields.io/badge/▶_Watch_HD_Video_on_AhaPrompt-111827?style=for-the-badge)](https://ahaprompt.app/prompt/signal-crawler-chrome-extension-prompt?utm_source=github&utm_medium=awesome-ai-prompts)

## Preview

<a href="https://ahaprompt.app/prompt/signal-crawler-chrome-extension-prompt?utm_source=github&utm_medium=awesome-ai-prompts"><img src="https://cdn.ahaprompt.app/harvest-media/import-1791086869222-msvx71.jpg" width="520" alt="Signal Crawler Chrome Extension Prompt" /></a>

> 🎬 Video preview (0:47). [Watch full HD video on AhaPrompt](https://ahaprompt.app/prompt/signal-crawler-chrome-extension-prompt?utm_source=github&utm_medium=awesome-ai-prompts) or use the **Try This Prompt in Molyin** button above.

## Prompt

```text
Build a Chrome extension called Signal Crawler using Manifest V3.

The extension should help me find business problems in public web pages. It must work on the page I have open, not silently crawl other sites.

CORE EXPERIENCE

When I click the extension icon, a small animated crawler appears on the page. It moves between readable text blocks, visually scans them and highlights useful passages. A floating panel shows what it has found in real time.

Clicking the icon again removes the crawler, panel, highlights and all changes to the page.

WHAT TO ANALYZE

Support three source types:

1. Job posts: look for manual, repetitive work, slow workflows and tasks that could be automated.
2. Customer reviews: look for repeated complaints, workarounds, missing features and problems that cost the customer time or money.
3. Product and company pages: look for what the business sells, who it serves and how a proposed fix could fit its existing workflow.

Ignore navigation, ads, cookie banners, forms, code blocks and hidden text. Handle pages that load more content while scrolling.

THE CRAWLER

Draw the crawler on a transparent canvas above the page without blocking clicks or text selection. Give it a compact body, eight jointed legs and visible stepping motion.

It should move automatically from one relevant text block to another. When it finds a useful passage, pause briefly, place a foot near it, highlight the passage and send a small animated signal from that passage to the floating panel.

Use a restrained visual style: warm yellow for findings, white for the body, dark outlines and a subtle glow. Movement should feel quick and alive, but the text must remain readable.

SIGNAL BOARD

For each finding, show:

- the exact quote
- the page title and URL
- the type of signal
- the problem it suggests
- how many similar signals have been found

Group related findings into clusters. Do not treat one isolated sentence as a proven market. Make repeated evidence visually more prominent than single mentions.

ASTRA ANALYSIS

Add an optional GPT Astra analysis step. The user enters their own API key and model name in the extension settings. Store the key locally and make API requests from the background service worker, never from the page.

For each cluster, ask Astra to produce:

- a plain-English description of the problem
- who experiences it
- evidence for why it matters
- the smallest plausible fix
- a short draft offer
- what still needs human verification

Astra must not invent quotes, companies, prices or customer counts. Every conclusion in the panel should link back to its source passages.

PANEL CONTROLS

Include Pause, Resume, Analyze, Copy Findings, Export JSON, Clear and Close.

The panel should show scanning progress, the number of passages checked, findings collected and clusters formed. Let me open any finding and jump back to its original position on the page.

QUALITY REQUIREMENTS

The extension must not break scrolling, links, page layout or text selection. It should not send messages, contact companies or publish anything automatically.

On Close, remove every canvas element, highlight, listener, observer and timer. Support reduced-motion preferences. Handle API failures by keeping the collected evidence visible.

Use plain JavaScript, HTML and CSS. Provide every file needed for a working Manifest V3 extension, then give me clear installation and testing steps.
```

## Metadata

- **Model:** [GPT-6 Astra](../../../models/gpt-astra.md) (OpenAI)
- **Media Type:** `video`
- **Categories:** `Advertising`, `Animation`, `Motion Graphics`
- **Full Page:** [AhaPrompt](https://ahaprompt.app/prompt/signal-crawler-chrome-extension-prompt?utm_source=github&utm_medium=awesome-ai-prompts)
- **Original Source:** https://x.com/Prompt0Guy/status/2106285333964849282
