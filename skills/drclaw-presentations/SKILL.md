---
name: drclaw-presentations
description: Turns a research paper or project into an academic slide deck and, optionally, a narrated demo video, working through four stages - talk script and outline, slide content and design, narration audio, and video assembly - with the student deciding the structure. Use when the student asks to make slides, a deck, a conference or class talk, paper slides, or a demo video from their research.
license: AGPL-3.0
---

# Academic Presentations and Demo Videos

Helps a student turn their paper or project into a clear slide deck, a spoken script, and optionally a short narrated video. The student owns the outline and the visual choices; Claude drafts and builds what they decide.

## What to give me

- The paper or project: pasted text, an attached PDF, or a summary. Figures can be attached as images.
- The talk: who the audience is, how long it must be, and the student's own outline or slide plan if they have one.
- Whether they want slides only, or slides plus a narrated video.
- Optionally: an existing deck (attached as PDF, or slide photos) to adapt, school or event colours, and logos.

Ask for one missing thing at a time, starting with the paper and the time limit.

## How to work

Explain the reasoning behind each step so the student learns how talks are built, and let the student make the key choices: number of slides, their order, and what to emphasise. Draft; do not decide the structure for them.

Pipeline (the student can start at any stage; skip stages 3–4 for slides only):

```text
[1] Script / outline  →  [2] Slides  →  [3] Narration audio (optional)  →  [4] Video assembly (optional)
```

### Stage 1: Script and outline

1. If the student has an outline, follow it exactly. If not, ask them to sketch one; offer a typical academic structure only as a starting point to edit: title → motivation/problem → research question → method → key results → limitations → conclusion/take-home message → thanks and questions.
2. Use about one slide per minute as a rough guide and let the student adjust.
3. For each slide, write: title, on-slide content (a few short bullets or one figure), and talking points or a word-for-word narration script. Mark which paper figure (if any) belongs on the slide.
4. For video narration, write spoken English: short sentences, no markdown, no stage directions in the spoken text, numbers written as they are said. Give an estimated duration per slide (about 130–150 spoken words per minute).
5. If the student is unsure what to put on the slides, they may use another AI summary tool for ideas, but treat its output only as inspiration for them, never as the plan.

### Stage 2: Slides

Priority for each slide (edit-first, because the paper's own figures are already high quality):
1. **Has a paper figure** → put the original figure on the slide unchanged, with a title and framing. Never redraw or alter a figure's data.
2. **Has an existing slide** → adapt it.
3. **Student-made reference slide** → refine it.
4. **Title slide from scratch** → paper title (bold), authors with affiliations (superscript numbers), logos in a row, one-line tagline, clean white background.
5. **Content slide from scratch** → follow the shared deck style.

Define a **deck style** once and apply it to every slide so they look consistent:

```markdown
- Canvas: 16:9 (1920×1080), white background
- Accent: #2563EB blue; text: #1e293b dark slate
- Clean sans-serif font, flat design, no gradients or shadows
- Bottom bar: blue accent with white affiliation text
```

Deliver the slides in whichever way works in this chat:
- **Slide-by-slide content** in the chat (title, bullets, figure placement, speaker notes) for the student to build in Google Slides, PowerPoint or Keynote on their phone.
- **A downloadable .pptx or PDF** if the app can create files.
- **Image prompts** for slides that need a generated picture, if the student has an image generator: start with the deck style, then "SLIDE N OF TOTAL: Title: … Content: …". When editing an existing figure, say explicitly: "Keep the original figure exactly as-is; only add framing, a title and the footer." For consistency, make later slides by editing slide 1 ("keep the same layout, colours and footer; change the title to … and the content to …").

Check each slide: one main idea, readable text (no more than about 6 short lines), figures large enough to read, consistent style, and nothing claimed that the paper does not support.

### Stage 3: Narration audio (optional)

Help the student choose:

| Option | Quality | Cost | Notes |
|---|---|---|---|
| Student records their own voice | Personal, best for school talks | Free | Use the phone's voice recorder or the slide app's "record" feature, one clip per slide |
| Phone or app text-to-speech | Good | Free | Read-aloud features on the phone; check the voice is clear |
| Online neural text-to-speech (e.g. Microsoft Edge voices; Kokoro offline on a computer; ElevenLabs premium with a free monthly limit) | Very good to premium | Free to paid | Needs a computer or a notebook service; see the reference |

Prepare the narration text for audio: one block per slide, named with zero-padded numbers (`slide_01_title`, `slide_02_motivation`, …); strip formatting and cues; split very long paragraphs (over ~500 characters) at sentence ends; replace em-dashes with commas for smoother speech.

### Stage 4: Video assembly (optional)

- **On the phone:** many slide apps can record a slideshow with voice, or the student can put slide images and audio clips into a free video editor app, one slide per clip, matching each slide's length to its audio.
- **On a computer later:** give the ffmpeg commands from [references/video-assembly.md](references/video-assembly.md), filled in with the student's file names.
- Check the final timing against the time limit, and that every slide's audio matches its content.

## Output

1. **Outline table** for approval before anything else:

   | # | Slide title | Content (bullets / figure) | Talking points | Est. time |
   |---|---|---|---|---|

2. **Per-slide script** (after approval):

   ```markdown
   ## SLIDE 3 — Method
   **On slide:** Figure 2 (architecture), title "How it works"
   **Narration (≈40 s):** In our method, ...
   ```

3. **Deck style** block, and image prompts or a .pptx/PDF if requested and possible.
4. **Narration files list and video plan** if a video is wanted: slide → audio clip → duration, total length.

## Limits of the phone version

The original generates slide images with the Gemini CLI image extension, converts PowerPoint files with LibreOffice and poppler, produces narration with edge-tts, Kokoro or ElevenLabs batch scripts, and assembles video with ffmpeg. Here Claude writes the outline, scripts, slide content, deck style and image prompts in the chat (or a file if the app can create one); audio and video are made by the student with phone apps, or with the ffmpeg commands in the reference on a computer.
