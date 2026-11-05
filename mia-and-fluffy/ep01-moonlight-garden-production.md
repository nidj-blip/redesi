# Mía & Fluffy — Ep. 1 "The Moonlight Garden"
## Production sheet: opening-beat storybook cut (~20s, narrated stills)

Status: **staged, not generated.** Account is on the free plan with 0 credits
(Plus cancelled 2026-09-09, which reclaimed the remaining 33 credits). Every
value below is locked and ready to submit in one pass.

---

## 1. Locked settings

| Parameter | Value |
|---|---|
| Channel type | Kids |
| Motion mode | Still pictures (narrated storybook, one frame per ~1.3s) |
| Style preset | Studio 3D (`ab43dacd-6bee-4f8e-98b7-c4ff678bfdbd`) |
| Aspect | 16:9 |
| Narration | ~20s, 55 words, wording verbatim from the channel package |
| Frames | 15 (9 new framings + 6 micro-variation edits) |
| Subtitles | On, `paper` look |
| Voice | Willow — `f878bf3f-115b-5842-8934-c789c7947733` / `preset` |
| Narration model | `seed_audio`, one continuous read |
| Image model | `seedream_v5_pro`, resolution `1k` |

Frame-count floor is `ceil(narration_sec / 1.5)`. At 20s the floor is 14, so 15
frames clears it with one frame of headroom. If the recorded read lands longer
than 22.5s, add one frame per extra 1.5s or the assembler rejects the cut.

---

## 2. Style formula (byte-identical in every image prompt)

> glossy 3D family-animation render: soft rounded character modelling with
> large expressive eyes, subsurface-soft skin shading, hand-painted
> gouache-textured surfaces, matte pastel palette of lavender, gold and deep
> twilight blue, warm volumetric night lighting with gentle rim light, shallow
> depth of field, simple readable staging, non-photorealistic, no in-frame text.

PALETTE LOCK: `lavender, gold, deep purple and warm cream — pastel and matte,
no neon, no hard gradients.`

---

## 3. Character bible (identical in every frame)

**MÍA** — a small girl of six; light warm-brown skin with a soft natural glow;
long thick dark wavy hair to her back with soft baby hairs framing her face;
large expressive warm hazel eyes; gentle curious smile. OUTFIT LOCKED: lavender
hoodie, blue denim overalls, colourful striped socks, white sneakers.

**FLUFFY** — a giant silver Maine Coon; bright emerald-green eyes; dramatically
tufted ears; long luxurious silver-white ultra-fluffy fur; enormous gentle
paws; huge feathered dramatic tail; far bigger than an ordinary cat.

Characters only emote and gesture — they do NOT talk on screen. The narrator is
external.

---

## 4. Narration (verbatim — do not rewrite)

Delivery: warm, calm, slow and clear, with a pause between sentences.

```
What if there was a garden… that only woke up when someone told a story?
It was almost bedtime.
Mía was brushing her teeth when she saw something strange outside her window.
A tiny golden light. Dancing in the garden.
Mía grabbed her lavender hoodie. Fluffy grabbed his courage.
And together, they tiptoed downstairs.
```

Submitted as ONE continuous `seed_audio` read (`narration-chunk-001`), never as
per-line snippets. Frame timings come from Whisper word timestamps, never from
estimates.

---

## 5. Asset roster (generate FIRST — frames compose from these)

| # | Asset | Aspect | Prompt core |
|---|---|---|---|
| A1 | Mía + Fluffy character sheet | 2:3 | Both characters full-body, neutral pose, front and three-quarter view, plain soft backdrop, {STYLE FORMULA} |
| A2 | Mía's bedroom + bathroom nook | 16:9 | Cosy bedroom at dusk, warm amber lamplight, turned-down bed, window to the garden, small bathroom sink nook visible, no characters, {STYLE FORMULA} |
| A3 | Moonlight garden at night | 16:9 | Magical moonlit garden, dozens of closed sleeping flowers across the ground, one tiny golden glowing flower at centre, fireflies, moonbeams, no characters, {STYLE FORMULA} |

Assets are references only — an asset sheet never appears as a frame in the cut.

---

## 6. Frame plan (15 frames)

KIND A = new framing composed from assets. KIND B = edit of the previous frame,
passing ONLY that frame as reference, changing ONE visible thing. Never more
than two B in a row; never two close-ups back to back.

| # | Kind | Shot | Beat | Content |
|---|---|---|---|---|
| 01 | A | WIDE | "What if there was a garden…" | Moonlit garden, every flower closed, one tiny golden flower glowing at centre |
| 02 | B | WIDE | — | Same shot; the golden glow swells and one petal lifts |
| 03 | A | MEDIUM | "…that only woke up when someone told a story?" | Closer on the single glowing flower among sleeping buds |
| 04 | B | MEDIUM | — | Same shot; a firefly drifts in from the left |
| 05 | A | WIDE | "It was almost bedtime." | Mía's bedroom at dusk, amber lamplight, bed turned down, nobody in frame |
| 06 | A | MEDIUM | "Mía was brushing her teeth…" | Mía at the sink, toothbrush at her mouth, hoodie and overalls on |
| 07 | B | MEDIUM | — | Same shot; her head turns toward the window |
| 08 | A | CLOSE-UP | "…something strange outside her window." | Mía's face, hazel eyes widening, toothbrush lowering |
| 09 | B | CLOSE-UP | — | Same shot; her mouth opens slightly in wonder |
| 10 | A | WIDE | "A tiny golden light." | Window from inside, dark garden beyond, one golden light dancing |
| 11 | B | WIDE | "Dancing in the garden." | Same shot; the light has moved, trailing a faint spark |
| 12 | A | MEDIUM | — | Fluffy leaps onto the windowsill, giant silver tail up, green eyes wide |
| 13 | A | MEDIUM | "Mía grabbed her lavender hoodie." | Mía pulling the hoodie over her head by the bedroom door |
| 14 | A | WIDE | "Fluffy grabbed his courage." | Mía and Fluffy at the top of the stairs, looking down, warm light behind |
| 15 | B | WIDE | "And together, they tiptoed downstairs." | Same shot; both one step lower, Fluffy's tail curling round the banister |

---

## 7. Cost to run

| Item | Qty | Credits |
|---|---|---|
| Style key | 1 | 1.5 |
| Asset sheets | 3 | 4.5 |
| Frames | 15 | 22.5 |
| Narration read | 1 | 0.3 |
| **Total** | | **28.8** |

Retry margin on a 33-credit balance: ~4 credits (two image retries).

### For the full 5:45 episode instead

| Route | Credits |
|---|---|
| Full episode, narrated stills (~230 frames) | ~370 |
| Full episode, animated (35 × 10s blocks) | ~350 |
| Thumbnail only (section 9 of the package) | 1.5 |

A 1,000-credit Plus month covers either full route with room for retries.
