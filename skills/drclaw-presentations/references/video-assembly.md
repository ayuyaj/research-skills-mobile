# Video assembly and narration reference

For students who later have access to a computer with ffmpeg (a free command-line video tool), or for checking what a video editor needs. Fill in the student's file names when giving these.

## Narration options in detail

| | Edge neural voices | Kokoro | ElevenLabs |
|---|---|---|---|
| Cost | Free | Free | 10,000 characters free per month |
| Network | Needs internet | Fully offline (runs on the computer) | Needs internet |
| Quality | Very good | Very good | Premium, voice cloning |
| Output | MP3 | WAV (about 7× larger; convert to MP3) | MP3 (free tier: 22,050 Hz, 32 kbps only) |

Good English presenter voices: Edge `en-US-AndrewNeural` (male, clear presenter, default), `en-US-AriaNeural` (female, conversational), `en-US-GuyNeural` (male, warm), `en-US-JennyNeural` (female, professional), `en-GB-RyanNeural` / `en-GB-SoniaNeural` (British). Kokoro: `af_heart` (female, warm, default), `af_bella`, `am_adam`, `am_michael`, `bf_emma`, `bm_george`. Kokoro downloads a ~350 MB model the first time.

Use one audio file per narrated slide, named to match the slide (`slide_01_title.mp3`).

## ffmpeg commands

Slide with its audio:

```bash
ffmpeg -y -loop 1 -i slide_01.png -i slide_01.mp3 \
  -c:v libx264 -tune stillimage -pix_fmt yuv420p \
  -c:a aac -ar 44100 -ac 2 -shortest seg_01.mp4
```

Silent slide shown for N seconds:

```bash
ffmpeg -y -loop 1 -i slide_02.png -f lavfi -i anullsrc=r=44100:cl=stereo \
  -c:v libx264 -tune stillimage -pix_fmt yuv420p \
  -c:a aac -ar 44100 -ac 2 -t N seg_02.mp4
```

Join the segments (always re-encode; never use `-c copy`):

```bash
printf "file 'seg_01.mp4'\nfile 'seg_02.mp4'\n" > concat.txt
ffmpeg -y -f concat -safe 0 -i concat.txt \
  -c:v libx264 -pix_fmt yuv420p -c:a aac -ar 44100 -ac 2 final.mp4
```

Convert a WAV narration file to MP3:

```bash
ffmpeg -y -i slide_01.wav -codec:a libmp3lame -qscale:a 2 slide_01.mp3
```

## Turning an existing PowerPoint into slide images

Export each slide as an image from the slide app (most apps: Download or Export → PNG/JPEG, or export to PDF first). On a computer with LibreOffice and poppler:

```bash
soffice --headless --convert-to pdf --outdir out/ talk.pptx
pdftoppm -png -r 300 out/talk.pdf out/slide
```

This gives `slide-01.png`, `slide-02.png`, … Speaker notes and animations are not kept.

## Gotchas

- All segments must share the same audio settings (44,100 Hz, stereo, AAC) or joining fails; re-encode as above.
- Paths with spaces break commands unless quoted; simplest is to keep files in a folder without spaces.
- Edge voices need internet; Kokoro works offline.
- If an image generator distorts a paper figure, say explicitly "keep the original figure exactly as-is, only add framing".
- If slides drift in style, make later slides by editing the first one, or repeat the shared deck style in every prompt.
