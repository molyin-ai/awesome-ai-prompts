---
slug: "apple-grade-product-page-react-component"
title: "Apple-Grade Product Page React Component"
media_type: "video"
model: "gpt-astra"
model_name: "GPT-6 Astra"
provider: "OpenAI"
categories: ["3d-render", "animation", "motion-graphics"]
featured: false
ahaprompt_url: "https://ahaprompt.app/prompt/apple-grade-product-page-react-component?utm_source=github&utm_medium=awesome-ai-prompts"
source_url: "https://x.com/21st_dev/status/2099159169467359619"
created_at: "2026-09-14"
---

[← Back to Home](../../../README.md) · [More GPT-6 Astra Prompts](../../../models/gpt-astra.md)

# Apple-Grade Product Page React Component

[![Try in Molyin](https://img.shields.io/badge/⚡_Try_This_Prompt_in_Molyin-6D28D9?style=for-the-badge)](https://molyin.com/try?type=video&prompt=You+are+given+a+task+to+integrate+an+existing+React+component+in+the+codebase%0A%0AThe+codebase+should+support%3A%0A-+shadcn+project+structure++%0A-+Tailwind+CSS%0A-+Typescript%0A%0AIf+it+doesn%27t%2C+provide+instructions+on+how+to+setup+project+via+shadcn+CLI%2C+install+Tailwind+or+Typescript.%0A%0ADetermine+the+default+path+for+components+and+styles.+%0AIf+default+path+for+components+is+not+%2Fcomponents%2Fui%2C+provide+instructions+on+why+it%27s+important+to+create+this+folder%0ACopy-paste+this+component+to+%2Fcomponents%2Fui+folder%3A%0A%60%60%60tsx%0Amac-book-neo-hero.tsx%0A%22use+client%22%3B%0A%0Aimport+*+as+React+from+%22react%22%3B%0Aimport+%7B+useEffect%2C+useRef%2C+useState+%7D+from+%22react%22%3B%0A%0Aexport+type+FrameSequenceStep+%3D+%7B%0A++from%3A+number%3B%0A++to%3A+number%3B%0A++color%3A+string%3B%0A++num%3A+string%3B%0A++total%3A+string%3B%0A++icon%3F%3A+React.ReactNode%3B%0A++title%3A+string%3B%0A++description%3A+string%3B%0A++label%3A+string%3B%0A%7D%3B%0A%0Aexport+type+FrameSequenceHeroProps+%3D+%7B%0A++frameCount%3A+number%3B%0A++framePath%3A+%28i%3A+number%29+%3D%3E+string%3B%0A++eagerCount%3F%3A+number%3B%0A++scrollHeight%3F%3A+string%3B%0A++brand%3F%3A+React.ReactNode%3B%0A++navLinks%3F%3A+%7B+label%3A+string%3B+href%3A+string+%7D%5B%5D%3B%0A++ctaLabel%3F%3A+string%3B%0A++ctaHref%3F%3A+string%3B%0A++title%3A+React.ReactNode%3B%0A++subtitle%3F%3A+string%3B%0A++steps%3A+FrameSequenceStep%5B%5D%3B%0A++className%3F%3A+string%3B%0A%7D%3B%0A%0Aconst+cx+%3D+%28...c%3A+%28string+%7C+false+%7C+null+%7C+undefined%29%5B%5D%29+%3D%3E%0A++c.filter%28Boolean%29.join%28%22+%22%29%3B%0A%0Aexport+function+FrameSequenceHero%28%7B%0A++frameCount%2C%0A++framePath%2C%0A++eagerCount+%3D+140%2C%0A++scrollHeight+%3D+%22600vh%22%2C%0A++brand%2C%0A++navLinks+%3D+%5B%5D%2C%0A++ctaLabel%2C%0A++ctaHref+%3D+%22%23%22%2C%0A++title%2C%0A++subtitle%2C%0A++steps%2C%0A++className%2C%0A%7D%3A+FrameSequenceHeroProps%29+%7B%0A++const+spacerRef+%3D+useRef%3CHTMLDivElement+%7C+null%3E%28null%29%3B%0A%0A++const+cacheRef+%3D+useRef%3CHTMLImageElement%5B%5D%3E%28new+Array%28frameCount%29%29%3B%0A++const+loadedRef+%3D+useRef%280%29%3B%0A++const+targetFrameRef+%3D+useRef%280%29%3B%0A++const+displayFrameRef+%3D+useRef%280%29%3B%0A++const+lastShownRef+%3D+useRef%28-1%29%3B%0A++const+rafActiveRef+%3D+useRef%28false%29%3B%0A%0A++const+%5BloadPct%2C+setLoadPct%5D+%3D+useState%280%29%3B%0A++const+%5BloaderDone%2C+setLoaderDone%5D+%3D+useState%28false%29%3B%0A++const+%5BnavScrolled%2C+setNavScrolled%5D+%3D+useState%28false%29%3B%0A++const+%5BsubHi&ref=github_prompts&utm_source=github&utm_medium=awesome-ai-prompts&utm_campaign=prompt-gpt-astra) [![AhaPrompt](https://img.shields.io/badge/▶_Watch_HD_Video_on_AhaPrompt-111827?style=for-the-badge)](https://ahaprompt.app/prompt/apple-grade-product-page-react-component?utm_source=github&utm_medium=awesome-ai-prompts)

## Preview

<a href="https://ahaprompt.app/prompt/apple-grade-product-page-react-component?utm_source=github&utm_medium=awesome-ai-prompts"><img src="https://cdn.ahaprompt.app/harvest-media/import-1789368914974-oo8g8l.jpg" width="520" alt="Apple-Grade Product Page React Component" /></a>

> 🎬 Video preview (0:13). [Watch full HD video on AhaPrompt](https://ahaprompt.app/prompt/apple-grade-product-page-react-component?utm_source=github&utm_medium=awesome-ai-prompts) or use the **Try This Prompt in Molyin** button above.

## Prompt

````text
You are given a task to integrate an existing React component in the codebase

The codebase should support:
- shadcn project structure  
- Tailwind CSS
- Typescript

If it doesn't, provide instructions on how to setup project via shadcn CLI, install Tailwind or Typescript.

Determine the default path for components and styles. 
If default path for components is not /components/ui, provide instructions on why it's important to create this folder
Copy-paste this component to /components/ui folder:
```tsx
mac-book-neo-hero.tsx
"use client";

import * as React from "react";
import { useEffect, useRef, useState } from "react";

export type FrameSequenceStep = {
  from: number;
  to: number;
  color: string;
  num: string;
  total: string;
  icon?: React.ReactNode;
  title: string;
  description: string;
  label: string;
};

export type FrameSequenceHeroProps = {
  frameCount: number;
  framePath: (i: number) => string;
  eagerCount?: number;
  scrollHeight?: string;
  brand?: React.ReactNode;
  navLinks?: { label: string; href: string }[];
  ctaLabel?: string;
  ctaHref?: string;
  title: React.ReactNode;
  subtitle?: string;
  steps: FrameSequenceStep[];
  className?: string;
};

const cx = (...c: (string | false | null | undefined)[]) =>
  c.filter(Boolean).join(" ");

export function FrameSequenceHero({
  frameCount,
  framePath,
  eagerCount = 140,
  scrollHeight = "600vh",
  brand,
  navLinks = [],
  ctaLabel,
  ctaHref = "#",
  title,
  subtitle,
  steps,
  className,
}: FrameSequenceHeroProps) {
  const spacerRef = useRef<HTMLDivElement | null>(null);

  const cacheRef = useRef<HTMLImageElement[]>(new Array(frameCount));
  const loadedRef = useRef(0);
  const targetFrameRef = useRef(0);
  const displayFrameRef = useRef(0);
  const lastShownRef = useRef(-1);
  const rafActiveRef = useRef(false);

  const [loadPct, setLoadPct] = useState(0);
  const [loaderDone, setLoaderDone] = useState(false);
  const [navScrolled, setNavScrolled] = useState(false);
  const [subHidden, setSubHidden] = useState(false);
  const [activeIdx, setActiveIdx] = useState<number>(-1);
  const [progress, setProgress] = useState(0);
  const [stepLocal, setStepLocal] = useState(0);
  const [currentSrc, setCurrentSrc] = useState<string>(() => framePath(1));

  const showFrame = (i: number) => {
    if (i === lastShownRef.current) return;
    setCurrentSrc(framePath(i + 1));
    lastShownRef.current = i;
  };

  const loop = () => {
    if (rafActiveRef.current) return;
    rafActiveRef.current = true;
    const tick = () => {
      const diff = targetFrameRef.current - displayFrameRef.current;
      if (Math.abs(diff) < 0.08) displayFrameRef.current = targetFrameRef.current;
      else displayFrameRef.current += diff * 0.28;
      const idx = Math.max(0, Math.min(frameCount - 1, Math.round(displayFrameRef.current)));
      if (idx !== lastShownRef.current) showFrame(idx);
      if (displayFrameRef.current !== targetFrameRef.current) requestAnimationFrame(tick);
      else rafActiveRef.current = false;
    };
    requestAnimationFrame(tick);
  };

  useEffect(() => {
    const eager = Math.min(eagerCount, frameCount);
    const loadOne = (i: number) => {
      const img = new Image();
      img.decoding = "async";
      img.src = framePath(i + 1);
      const onSettle = () => {
        loadedRef.current += 1;
        const pct = Math.round((loadedRef.current / frameCount) * 100);
        setLoadPct(pct);
        if (loadedRef.current === eager) {
          setLoaderDone(true);
          for (let j = eager; j < frameCount; j++) loadOne(j);
        }
      };
      img.onload = onSettle;
      img.onerror = onSettle;
      cacheRef.current[i] = img;
    };
    for (let i = 0; i < eager; i++) loadOne(i);
    // eslint-disable-next-line react-hooks/exhaustive-deps
  }, [frameCount, eagerCount]);

  const onScroll = () => {
    const spacer = spacerRef.current;
    if (!spacer) return;
    const total = spacer.offsetHeight - window.innerHeight;
    const p = Math.max(0, Math.min(1, window.scrollY / Math.max(1, total)));
    targetFrameRef.current = p * (frameCount - 1);
    loop();
    setProgress(p);
    setNavScrolled(window.scrollY > 4);
    setSubHidden(window.scrollY > 8);
    let idx = -1;
    let local = 0;
    for (let i = 0; i < steps.length; i++) {
      const s = steps[i];
      if (p >= s.from && p < https://t.co/tBfuq2C5YL) {
        idx = i;
        local = (p - s.from) / (https://t.co/tBfuq2C5YL - s.from);
        break;
      }
    }
    setActiveIdx(idx);
    setStepLocal(Math.max(0, Math.min(1, local)));
  };

  useEffect(() => {
    window.addEventListener("scroll", onScroll, { passive: true });
    window.addEventListener("resize", onScroll);
    onScroll();
    return () => {
      window.removeEventListener("scroll", onScroll);
      window.removeEventListener("resize", onScroll);
    };
    // eslint-disable-next-line react-hooks/exhaustive-deps
  }, [steps, frameCount]);

  return (
    <div className={cx("fsh-root", className)}>
      <div aria-hidden className={cx("fsh-loader", loaderDone && "fsh-loader-done")}>
        <div className="fsh-loader-text">
          {loadPct < 100 ? `Loading · ${loadPct}%` : "Ready"}
        </div>
        <div className="fsh-loader-track">
          <span className="fsh-loader-fill" style={{ width: `${loadPct}%` }} />
        </div>
      </div>

      <nav className={cx("fsh-nav", navScrolled && "fsh-nav-scrolled")}>
        <div className="fsh-brand">{brand}</div>
        {navLinks.length > 0 && (
          <div className="fsh-nav-links">
            {https://t.co/tSkQpsSthN((l) => (
              <a key={l.label} href={l.href}>{l.label}</a>
            ))}
          </div>
        )}
````

## Metadata

- **Model:** [GPT-6 Astra](../../../models/gpt-astra.md) (OpenAI)
- **Media Type:** `video`
- **Categories:** `3D Render`, `Animation`, `Motion Graphics`
- **Full Page:** [AhaPrompt](https://ahaprompt.app/prompt/apple-grade-product-page-react-component?utm_source=github&utm_medium=awesome-ai-prompts)
- **Original Source:** https://x.com/21st_dev/status/2099159169467359619
