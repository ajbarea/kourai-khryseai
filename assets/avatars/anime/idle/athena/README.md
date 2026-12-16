<!-- budget: 1200 words -->
# Athena idle loop from Google Vids

**Why.** Athena is the orchestrator's other face, and Heph already moves on the klepsydra wall (klepsydra#388). AJ asked for her at parity (12-10: "animate her in Google Vids so we can try her on Klepsydra animated"). This folder keeps her new portrait's prompts, the Vids take her loop is cut from, and how it scored; klepsydra's `scripts/idle` builds the wall's copies from the take (klepsydra#831).

| Loop | Period | Breathing | Blink | Face SSIM vs portrait | Background motion | Seam vs mean step |
|---|---|---|---|---|---|---|
| Take 2, frames 11 to 86, lit in post | 3.17 s | 0.78% | one: shut 0.13 s, 0.29 s lid to lid | 0.64 / 0.37 | 0.28 | 0.87 (WebM) |

Targets, as for Heph: loop 2.5 to 3.5 s, breathing near 1% of width, one blink of 100 to 400 ms, a still backdrop, and a wrap within 1.6 times a normal frame step.

**Status:** take 2 is the loop on the wall; take 1 is rejected (her face drifts and her eyes stay shut for 1.25 s).

<details><summary>The portrait (v2, 2026-12-10)</summary>

Her 11-02 bust (`../../../originals/athena-2026-11-02.jpg`) was a half-figure, smaller in its card than Heph, who stands to his knees at his anvil. The v2 portrait stands her the same way, at a drafting table, on one flat dark grey so the loop can be keyed. It took three Gemini images in one chat, with the 11-02 bust attached as Image 1 and Heph's portrait as Image 2.

1. `portrait-prompt-v1.txt` (verbatim below) asked for her from the knees up, standing beside the table and leaning on it with one hand. Gemini drew her standing upright with the table at her side (`athena-v2-take1.jpeg` and `-take2.jpeg`, in the fleet briefing's `review/athena-idle-vids/stills/`): she read smaller than Heph and the table took the left third.
2. Follow-up 1 (`portrait-followup-1.txt`) kept her identity, costume, owl, plans and backdrop and changed only the pose: she leans forward onto the table, near palm pressed on the scrolls, shoulders toward the viewer, chin lowered, looking up from under her brows, framed from circlet to knees as large as Heph, the whole table inside the square.
3. Follow-up 2 (`portrait-followup-2.txt`) restated the whole brief as one "Create an image" request with that pose (both elbows nearly locked, one palm on a plan beside a bronze compass, the other hand lifted with the threads), the flat grey spelled out (no texture, gradient, vignette, glow or floor), and gold skin, halo and armour avoided. Its image (`athena-v2-take3.jpeg` in the fleet briefing) is now `originals/athena.jpg`.

**Prompt v1, verbatim:**

> Image 1 is Athena: keep her face, hair, slim gold olive-leaf circlet, one-shoulder olive peplos with gold meander trim and owl brooch, gold upper-arm cuff, cream himation, the small grey owl and the glowing floating plans exactly, with natural skin. Image 2 is Hephaestus, the other god who runs the forge: match his rendering, framing and grounded pose, not his face. Painterly, semi-realistic character art: confident thick brushwork, ink-like outlines, bold clean silhouette, expressive face, soft rim light.
>
> Show Athena from the knees up in a three-quarter turn, standing beside a heavy carved wooden drafting table and leaning on its edge with one hand, the way Hephaestus leans on his oar and anvil. Her other hand is raised, relaxed, five fingers, and fine glowing olive-gold threads run from her fingertips to three small translucent floating panels above the table: a star chart, a temple plan and a circular plan. Rolled scrolls and a bronze compass rest on the table. The owl perches on her far shoulder. Direct gaze at the viewer, a sly confident half-smile, one brow faintly raised: poised, in command, a little dangerous. Her long black hair stays half up under the circlet and falls in waves behind her shoulders, clear of her face and arms.
>
> Background: one perfectly flat, plain, even dark grey, no texture, no brush strokes, no gradient, no vignette, no glow, no floor shadow, like the flat grey behind Image 2. Square image. The whole figure, the table and the panels fit inside the frame with a margin; nothing is cropped at the head, the raised hand or the panels.
>
> Avoid: anime, large eyes, photorealism, 3D render, text, watermark, border, a second character, gold skin, metal seams, halo, helmet, spear, shield, armour, battle pose.

</details>

<details><summary>The takes, measured</summary>

Both takes used Vids' Animate tab: Omni, 1080p, 6 s, Landscape, from `stills/athena-vids-input-16x9.png` (the v2 portrait at 1080 px, centred at x 420 on 1920x1080, padded in its own grey, about (43, 44, 46)). Take 1 used `vids-prompt-v1.txt`; take 2 used `vids-prompt-v2.txt`, which holds her face still and asks for one blink under a quarter of a second. Both came back 1920x1080, H.264, 24 fps, 144 frames.

Each is scored by `tools/score_athena.py`, Heph's `score.py` with its boxes moved to her face, eyes and torso (`scores/`). MAD is mean absolute difference, 0-255.

| Take | Best loop | Breathing | Face SSIM mean / worst | Blinks | Background motion |
|---|---|---|---|---|---|
| take1 | 2.04 s (3.17-5.21) | 1.25% | 0.48 / 0.20 | eyes shut 1.25 s from 1.17 s | 0.77 |
| take2 | 3.17 s (0.46-3.63) | 1.09% | 0.70 / 0.36 | one, 0.29 s from 2.04 s | 1.0 |

Take 2's scorer also flags 1.71 s, 83 ms; the eye strip shows a slight squint there with her eyes open, so the loop holds one blink (frames 49 to 55).

</details>

<details><summary>The loop on the wall</summary>

klepsydra's `scripts/idle/build.sh athena takes/vids-take2.mp4` builds it from `scripts/idle/athena/character.toml`. It cuts the 1080 square at x 420, scales it to 640, keeps frames 11 to 86 (76 frames, 3.17 s) and blends the last 6 toward frames 5 to 10, so the wrap is 1.00 times a normal step in the cut frames. It then keys the grey once for the whole loop and lights it in post with Heph's slate glow and cool rim, the way his take 1 was lit. The card copy is her whole figure, from the panels' left tip to the table's right end (Heph's 618 by 640 frame), the table's legs fading at the foot.

`scores/delivered-loop-score.json` scores the shipped portrait copy (`athena-idle-full.webm`) against the v2 portrait lit the same way. Its wrap is 0.87 times its mean step (1.39 against 1.59 on the decoded frames, as `cut.py` measures; the scorer's own wrap figure is 1.38). The H.264 copy for Safari wraps at 2.39 times, as Heph's does (2.56 times): the jump is coding noise at its keyframe, and no x264 setting tried (CRF 20, `-tune animation`, ipratio) brought it under 2.1.

</details>

<details><summary>The visible sparkle mark</summary>

Vids puts its sparkle at the bottom right (about x 1739, y 898 on 1920x1080), outside the square at x 420 to 1500, so the cut leaves it out. Heph's README (`../hephaestus/README.md`) has Google's policy on it.

</details>

<details><summary>Files</summary>

`takes/vids-take2.mp4` (the take the wall is built from), `stills/athena-vids-input-16x9.png` (the Vids input), `contacts/` (each take at 4 fps), `scores/` (each take, and the delivered loop), `tools/score_athena.py` (`uv run --with numpy --with pillow --with scipy`), the two Vids prompts and the three portrait prompts. The three v2 portrait images are in the fleet briefing's `review/athena-idle-vids/stills/`; the chosen one is `../../../originals/athena.jpg`.

</details>
