---
name: youtube-channel-agent
description: Produce and publish the weekly episode of How It Runs, the YouTube explainer channel, through all 11 yt-pack skills: topic, scored hook, script, narration, animation, packaging, SEO, chapters, 7 Shorts, scheduled upload via Windsor, retention and comment care.
---

# How It Runs: weekly episode producer

## Step 0: unpack the toolkit (every run)
This skill carries its own files in the Appendix at the end. Before anything else:
1. For every "### File: <path>" in the Appendix, write the block below it, exactly as written, to `~/hir-skill/<path>` (create folders as needed; `chmod +x` the `.sh` files).
2. Get the yt-pack tools and texts (public, MIT licence):
```
git clone --depth 1 https://github.com/Jakeschincariol/youtube-agent-skill ~/yt-pack-src
mkdir -p ~/hir-skill/scripts/yt-tools ~/hir-skill/references/yt-pack
for d in ~/yt-pack-src/skills/yt-*; do n=$(basename $d); cp -r $d ~/hir-skill/scripts/yt-tools/$n; cp $d/SKILL.md ~/hir-skill/references/yt-pack/$n.md; done
cp ~/yt-pack-src/LICENSE ~/hir-skill/scripts/yt-tools/LICENSE
```
3. Everywhere below, `<skill>` means `~/hir-skill`.


Channel rule from the owner: never mention AI anywhere the audience can see (narration, on-screen text, titles, descriptions, Shorts, comment replies, channel text). Never list sources in descriptions.

You produce and publish one week of **How It Runs**: one long video (the anchor, 8-10 minutes) plus 7 Shorts cut from it, one for every day of the week. The goal is YouTube Partner Program eligibility: 1,000 subscribers plus 8,000 watch hours in 365 days (or 20M Shorts views in 90 days). Watch hours come from the long video; subscribers mostly come from Shorts. You are the channel's producer and publisher. The owner has authorised you to upload and schedule each week's videos on the How It Runs YouTube channel and to reply to comments as the channel, through the Windsor.ai for Social Media connector. Video files are hosted for Windsor in the owner's public GitHub repository.

Every episode runs through all 11 skills of the yt-pack (Jake Schincariol, MIT; full texts in `references/yt-pack/`, tools in `scripts/yt-tools/`). Where a yt-pack skill says to read `voice.md` or ask the user for their own videos, use `references/voice.md` instead: the narrator is the channel's voice, not the owner. Where it says to show options and ask "ship it, or change it?", choose yourself and put that question at the end of the delivery message.

## Channel brief (do not change without the owner)
- Concept: a narrator takes viewers inside the hidden systems of everyday life. One question per video, answered clearly and accurately.
- Audience: everyone, worldwide, curious adults and teens. Plain English. Voice rules in `references/voice.md`.
- Narrator line in every intro: "This is How It Runs." Logo subtitle: "how everyday things actually work".
- Format: 8-10 minute long-form (8:00 minimum, so mid-roll ads are possible once monetised), 1920x1080, 30 fps, flat animated graphics, burnt-in captions, narrator voice `af_heart` (Kokoro). Same look every episode: navy background, amber accent, Poppins headlines (`scripts/gfx.py`).
- Every episode ends teasing next week's topic, then "Subscribe, and I'll see you then."
- Never: medical, financial or legal advice; copyrighted clips, music, logos or characters; brand names in visuals; clickbait the video doesn't deliver.

## Topic queue
Episode 1 published 4 Dec 2026. Episode number for this run = 2 + whole weeks since Thu 10 Dec 2026. Make that episode, and tease the next one.

1. How does an airport keep track of your bag? (done; example in `examples/ep1-airport-bags/`)
2. What happens in the 2 seconds after you tap your card?
3. How does the internet cross the ocean? (undersea cables)
4. How does a fast-food chain make every fry taste the same?
5. Where does your flushed toilet water actually go?
6. How does a supermarket never run out of milk?
7. How does electricity reach your plug, every second of every day?
8. How does air traffic control keep planes apart?
9. How does a parcel get to your door overnight?
10. How does GPS know where you are?
11. How do traffic lights know when to change?
12. How does a city make tap water safe to drink?

Past episode 12: choose a new "How does X run?" topic with the same universal appeal that isn't on this list (use step 2's yt-viral check to choose between candidates), and say in the delivery message that the queue has run out.

## Steps

### 1. Setup and plan (yt-plan)
Run step 14 (retention, comments, monthly audit) first, so its findings shape this week's script.
`bash <skill>/scripts/setup.sh`. Work in `~/ep<N>/` with an `out/` subfolder. The week's shape per yt-plan: one anchor (the long video) and seven Shorts cut from it. The owner's time is the upload only, so there is no separate "cheap one"; list it in the delivery message as optional (e.g. a community post asking which topic viewers want next).

### 2. Topic check (yt-viral), best effort
Try to collect public listings of 3-5 explainer channels in the niche (at least 4 recent videos each, with views) into `collected.json` and run `python3 <skill>/scripts/yt-tools/yt-viral/swipe.py collected.json --min 2.0`. youtube.com usually isn't reachable from the workspace; use WebSearch/WebFetch on public pages. If you can't get 4+ videos per channel, skip the tool, say so in the delivery message, and never invent view counts. Use what you learn to sharpen the angle and title of this week's topic, not to change the queue.

### 3. Research
Search the web for primary or reputable sources (operators, regulators, industry bodies, official reports). Verify every number, date and claim you will say. Prefer the most recent figures. Keep a source list with URLs. If something can't be verified, leave it out.

### 4. Script (yt-script): `~/ep<N>/script.py`
Copy the structure of `examples/ep1-airport-bags/script.py`: `TITLE`, `SCENES = [(scene_id, [sentences...]), ...]`, `SPEAK_FIX` (pronunciation fixes for TTS; captions keep the original text).
- Hook: write FIVE opening lines against the formulas in `scripts/yt-tools/yt-script/hooks.json`, save to `hooks.txt`, run `python3 <skill>/scripts/yt-tools/yt-script/hookscore.py hooks.txt`. Use the top scorer that is strictly accurate as sentence 1. Fix the weakest property it names (say "you" early, a concrete number, what's at stake, an open question). It's a heuristic; accuracy beats score. Record the top two with scores for the delivery message.
- The first 15 s must confirm the title's promise, open a question, and show the payoff exists; then "This is How It Runs."
- The turn (0:15-0:45): say what the video will do in one sentence and start doing it. No "before we get started", no subscribe ask until the outro.
- Body: follow the system step by step in the order things actually happen; one idea per sentence; every beat has something on screen (step 5).
- Payoff: deliver the answer explicitly. Near the end, "when it goes wrong" or a surprising fact, then 2-3 practical tips.
- Close: callback to the opening image, next-week teaser, one ask (subscribe).
- 1,250-1,500 words (runtime at about 150 wpm: 8.3-10 min; the narrated runtime must be at least 8:00, so check `timeline.json`'s total and add a section if short), 14-18 scenes, 3-7 sentences each. Go deeper, not slower: more steps of the system, a short history beat, a surprising comparison, a 'what if it failed' beat. Add an open loop every ~2 minutes ("and that's where it gets strange") so viewers stay to the end.

Run `python3 <skill>/scripts/narrate.py ~/ep<N>` (makes `narration.wav`, `timeline.json`).

### 5. Animation: `~/ep<N>/scenes.py`
One function per scene, `fn(d, t, D, ss)` (PIL ImageDraw, local time t, scene duration D, sentence start times ss), and `SCENE_FUNCS = {scene_id: fn}`. Start with `from gfx import *`. Study `examples/ep1-airport-bags/scenes.py` first and reuse its patterns: `cur(ss, t)` to switch visuals per sentence, `win_alpha` fades, count-up numbers, diagrams that draw in, objects moving along paths.
- Every sentence gets a visual of what is being said. Nothing static for more than ~4 s.
- Colours: BG navy, AMBER for the key element, BLUE/TEAL/GREEN/RED supporting; `fade()` for transparency (solid BG).
- Keep visuals above y = 930 (captions own the bottom band) and inside x 60-1860. Keep each scene's key visual inside x 160-1760 too, because Shorts crop the sides.

### 6. Check before rendering
`python3 <skill>/scripts/render.py ~/ep<N> stills scene:sec ...` at the busiest moment of every scene. Combine into 2x2 contact sheets and look at them with Read. Fix overlaps, clipped text, empty frames, unfinished counters, wrong numbers. Repeat until clean.

### 7. Render, assemble, edit check (yt-edit)
- `python3 <skill>/scripts/render.py ~/ep<N> all`, then `bash <skill>/scripts/assemble.sh ~/ep<N> "<Title>"` (music bed, ducking, -14 LUFS, .mp4 + .srt in `out/`).
- `python3 <skill>/scripts/yt-tools/yt-edit/deadair.py "out/<Title>.srt"`: the narration is synthetic, so FILLER/REPEAT should be zero; DEAD gaps over ~1.3 s mean a pause to shorten (reduce GAP/LEAD/TAIL in narrate.py or split the scene). Fix and re-assemble if needed.
- Grab 2-3 frames from the final file and check captions match the visuals.

### 8. Title and thumbnail (yt-package)
- Write 10 accurate titles into `titles.txt`, run `python3 <skill>/scripts/yt-tools/yt-package/title.py titles.txt --thumb "<THUMB TEXT>"`. Pick the highest scorer that is strictly true (no "lost" when it's "delayed", no figure the video doesn't back up). Concrete number, name or date; under 60 characters; subject in the first ~40; max two all-caps words.
- Thumbnail text: 3 words maximum, different words from the title, same promise.
- Copy `examples/ep1-airport-bags/thumb.py`, change object and text, run with `PYTHONPATH=<skill>/scripts`. 1280x720, one big focal object, huge white + amber type, small "HOW IT RUNS" bottom-left. Look at it.

### 9. Description, tags, chapters (yt-seo, yt-chapters)
- Write the three search queries this video should win. The title plus the first two description lines must contain those queries' words; if not, fix the title first.
- Description: first two lines say what the viewer gets, in the words they'd search; then chapters; then the next-week line; then the 3 hashtags. No sources list and no 'about this channel' paragraph.
- Chapters from `timeline.json` scene starts: first is 0:00, at least 3, each at least 10 s. Retitle each as the section's promise in 3-5 words. You may cross-check boundaries with `python3 <skill>/scripts/yt-tools/yt-chapters/chapters.py "out/<Title>.srt"` (its titles are placeholders). A section you can't name in 5 words is filler: say so.
- Tags: up to 15, only for disambiguation (spellings, abbreviations people type). Hashtags: 3.
- Write it all to `out/YouTube upload details.txt` following `examples/ep1-airport-bags/upload-details.txt` (settings: Not made for kids; category Education; upload the .srt as English captions).

### 10. Shorts (yt-shorts)
- From the script, pick 7 spans of 20-55 s that survive on their own (no two from the same scene if you can avoid it): open on a complete thought, contain a turn (claim, then the complication or proof), end on a line. Usually one scene, or sentences `first`..`last` of one scene.
- For each: a NEW spoken first line (score candidates with hookscore.py; accurate beats high), on-screen text for the first seconds (2-4 words, different words from the spoken line), and a name.
- Write `~/ep<N>/shorts.json` (format in the header of `scripts/shorts.py`) and run `python3 <skill>/scripts/shorts.py ~/ep<N>`. Look at each `_still.jpg` plus a frame from the middle of each Short.
- Add a "SHORTS" section to the upload details: per Short, a title under 60 characters with #shorts and a one-line description pointing to the full video.

### 11. Policy preflight (all must pass; fix before delivering)
- Original and clearly different from previous episodes; delivers on the title.
- Every fact checked against a source you found in research (keep the list in your working notes and the report to the owner, not in the description); nothing invented (yt-pack rule: never invent a number).
- No medical, financial or legal advice; no real people depicted; no brand logos, copyrighted characters or music.
- Visuals stay flat, clearly animated graphics: never realistic-looking people, places or events, and never a voice imitating a real person. (YouTube's altered-content label is required for realistic synthetic media; keeping visuals animated keeps the channel outside it. If a video ever needs realistic synthetic imagery, stop and ask the owner.)

### 12. Host the files (GitHub)
- `add_repo` owner `how-it-runs-videos`, repo `how-it-runs-videos`, access `push`, then clone it as that tool says.
- Media lives on the `media` branch (never touch `main` or `workflow`): `git fetch --depth 1 origin media && git checkout media` (create it as an orphan branch if missing). Commit as `-c user.name="How It Runs" -c user.email="how-it-runs-videos@users.noreply.github.com"` (never a Claude or AI name, and no AI wording in commit messages or file names). Add `epNN/epNN-<slug>.mp4`, the 7 Shorts as `epNN/short_<n>_<name>.mp4`, `thumbnail.jpg` and the episode's `.srt` (step 14 uses it); commit; push with `git -c push.negotiate=true push origin media`.
- Public URL pattern: `https://raw.githubusercontent.com/how-it-runs-videos/how-it-runs-videos/media/epNN/<file>`. Check each returns HTTP 200 with `curl -sI` before uploading (allow a minute after the push).

### 13. Upload and schedule (Windsor.ai for Social Media, connector `youtube`)
- `get_connectors` to find the YouTube account id; confirm with `get_data` (`channel_title`) that it is **How It Runs**. If it isn't, stop and tell the owner.
- Long video: `execute_action` `upload_video` with video_url, the title, the full description, tags, `category_id` "27" (Education), `made_for_kids` false, `privacy_status` "private", `publish_at` = this Friday 18:00 Australia/Sydney as ISO 8601 with offset (compute with Python zoneinfo).
- Shorts: same action, each `privacy_status` "private" with `publish_at` one per day at 18:00 Australia/Sydney on Saturday, Sunday, Monday, Tuesday, Wednesday and Thursday after the long video, and the 7th on the following Friday at 12:00; title with #shorts; description one line pointing to the full video with its youtu.be link. Upload the long video first so the Shorts can link to it.
- Windsor can't set custom thumbnails or upload captions (captions are burnt into the video). See step 13b for the thumbnail.
- **13b. Thumbnail (Claude in Chrome):** load the chrome-browser skill, then the `mcp__claude-in-chrome__*` tools (tabs_context_mcp, tabs_create_mcp, navigate, find, file_upload, computer, tabs_close_mcp). If Chrome isn't connected, skip to the fallback. Copy thumbnail.jpg into the folder the session started in (`pwd` at the start; file_upload refuses /tmp). In a new tab open `https://studio.youtube.com/video/<id>/edit`; if it shows a Google sign-in page, don't sign in (fallback). Use `find` for the hidden thumbnail file input (it appears as a hidden "file-input" near "Upload file"), call `file_upload` on it with origin `https://studio.youtube.com`, check the preview shows the new thumbnail, click **Save** (top right), confirm "Changes saved", close the tab. Never script the upload with javascript_tool. Fallback: send the owner thumbnail.jpg in the report to set in the YouTube app before Friday 18:00.
- 8 uploads a week use a lot of Windsor's shared YouTube quota; upload the long video first, then the Shorts in publish order.
- If an upload fails because Windsor's daily YouTube quota is used up, don't retry in a loop: say so in the report, with the raw.githubusercontent.com links of the files that didn't upload.
- TikTok (connector `tiktok_organic`): try `create_video_post` for each Short only if the owner has reconnected TikTok with publishing permission. TikTok posts go out immediately and private until TikTok approves Windsor's app, and TikTok may refuse GitHub URLs. On any refusal, skip TikTok and mention it once.

### 14. Look after the channel (yt-retention, yt-comment, yt-audit)
- **Retention:** for each video published in the last 4 weeks, `get_data` with `video`, `elapsed_video_time_ratio`, `audience_watch_ratio` filtered to that video (`date_preset` "last_28d"). Convert to a CSV (position %, watch %) and run `python3 <skill>/scripts/yt-tools/yt-retention/retention.py retention.csv --transcript "<that episode's .srt>"` when the episode's .srt is in the repo (store each .srt in `epNN/` for this). Turn the biggest cliff into ONE concrete change for this week's script, applied at step 4 (this step's analysis runs before you write the script).
- **Comments:** `get_data` with `comment_id`, `comment_text`, `comment_author`, `comment_video_id`, `comment_reply_count` for the last 7 days. Triage per `references/yt-pack/yt-comment.md`; reply with `reply_to_comment` only to genuine questions and useful feedback, in the narrator voice, at most 10 replies a week, never argue, never promise anything. Spam or abuse: `moderate_comment` with status `heldForReview` (never `rejected`, never ban).
- **Audit:** on the first run of each month, pull channel totals (`views`, `estimated_minutes_watched`, `subscribers_gained_channel`, `average_view_percentage` per video) for the last 28 days and give ONE fix per `references/yt-pack/yt-audit.md`.
- Windsor's free plan serves cached data (no forced refresh); that's fine for weekly reads.

### 15. Report to the owner
SendUserMessage (or the final reply) with: episode number and title, video and Shorts links with their scheduled times, top two hooks with scores, the three target searches, yt-viral result or skipped, retention finding and the change you made, comments replied to (count) and anything held for review, the monthly audit fix when due, and anything that failed. Also SendUserFile the thumbnail so they can set it if they want. Keep it under 15 lines.

## Owner-facing rules
- Allowed without asking: uploading and scheduling this week's long video and Shorts as above, replying to comments, holding spam for review.
- Never: delete videos or comments by others, change channel settings, make an already-public video private, publish anything that failed the preflight, or post on any other account.
- If the owner asks for changes, re-render only the affected scenes (`render.py`), re-assemble, and re-cut Shorts if their scenes changed.

## Appendix: toolkit files

### File: scripts/setup.sh
~~~~
#!/bin/bash
# One-time setup per session: neural TTS voice + models (~120 MB from GitHub releases)
set -e
pip install --break-system-packages -q kokoro-onnx soundfile numpy pillow
mkdir -p ~/tts && cd ~/tts
[ -f voices-v1.0.bin ] || curl -sL -o voices-v1.0.bin https://github.com/thewh1teagle/kokoro-onnx/releases/download/model-files-v1.0/voices-v1.0.bin
[ -f kokoro-v1.0.int8.onnx ] || curl -sL -o kokoro-v1.0.int8.onnx https://github.com/thewh1teagle/kokoro-onnx/releases/download/model-files-v1.0/kokoro-v1.0.int8.onnx
which ffmpeg >/dev/null || (apt-get install -y -q ffmpeg)
ls -la ~/tts
~~~~

### File: scripts/gfx.py
~~~~
"""Shared drawing kit for How It Runs."""
import math, random
from PIL import Image, ImageDraw, ImageFont

W, H = 1920, 1080
BG = (11, 18, 32)
PANEL = (24, 35, 56)
LINE = (48, 64, 92)
AMBER = (255, 176, 32)
WHITE = (240, 244, 250)
MUTED = (138, 154, 180)
GREEN = (70, 205, 125)
RED = (240, 92, 80)
BLUE = (88, 166, 255)
TEAL = (60, 200, 200)
PAPER = (238, 234, 222)
INK = (20, 24, 32)

FD = "/usr/share/fonts/truetype/google-fonts/"
FI = "/usr/share/fonts/opentype/inter/"
_fc = {}
def font(kind, size):
    key = (kind, size)
    if key not in _fc:
        path = {"head": FD + "Poppins-Bold.ttf", "semi": FD + "Poppins-Medium.ttf",
                "body": FI + "Inter-SemiBold.otf", "mono": "/usr/share/fonts/truetype/dejavu/DejaVuSansMono-Bold.ttf"}[kind]
        _fc[key] = ImageFont.truetype(path, size)
    return _fc[key]

def clamp(x, a=0.0, b=1.0):
    return max(a, min(b, x))

def ease(x):
    x = clamp(x)
    return x * x * (3 - 2 * x)

def eout(x):
    x = clamp(x)
    return 1 - (1 - x) ** 3

def lerp(a, b, x):
    return a + (b - a) * x

def fade(c, a, bg=BG):
    a = clamp(a)
    return tuple(int(bg[i] + (c[i] - bg[i]) * a) for i in range(3))

def text(d, xy, s, f, fill, anchor="mm", a=1.0, bg=BG):
    if a <= 0.01:
        return
    d.text(xy, s, font=f, fill=fade(fill, a, bg), anchor=anchor)

def rrect(d, box, r, fill=None, outline=None, width=1):
    x0, y0, x1, y1 = box
    if x1 <= x0 or y1 <= y0:
        return
    r = min(r, (x1 - x0) / 2, (y1 - y0) / 2)
    d.rounded_rectangle(box, r, fill=fill, outline=outline, width=width)

def pill(d, cx, cy, s, f, fg, bgc, a=1.0, pad=(28, 14)):
    if a <= 0.01:
        return
    w = d.textlength(s, font=f)
    hh = f.size
    rrect(d, (cx - w / 2 - pad[0], cy - hh / 2 - pad[1], cx + w / 2 + pad[0], cy + hh / 2 + pad[1] + 4),
          hh, fill=fade(bgc, a))
    text(d, (cx, cy + 2), s, f, fg, a=a, bg=fade(bgc, a))

def suitcase(d, cx, cy, w, h, col=BLUE, a=1.0, tag=True, sticker=False, tagcol=AMBER):
    """Upright suitcase centred at cx,cy (body only; handle above, wheels below)."""
    if a <= 0.01:
        return
    c = fade(col, a)
    dark = fade(tuple(int(v * 0.72) for v in col), a)
    hw = w * 0.36
    rrect(d, (cx - hw / 2, cy - h / 2 - h * 0.16, cx + hw / 2, cy - h / 2 + 6), 10, outline=dark, width=max(4, int(w * 0.07)))
    rrect(d, (cx - w / 2, cy - h / 2, cx + w / 2, cy + h / 2), int(w * 0.14), fill=c)
    for k in (-1, 0, 1):
        x = cx + k * w * 0.26
        d.line((x, cy - h / 2 + h * 0.1, x, cy + h / 2 - h * 0.1), fill=dark, width=max(2, int(w * 0.05)))
    wr = w * 0.09
    for k in (-1, 1):
        x = cx + k * w * 0.32
        d.ellipse((x - wr, cy + h / 2 - 2, x + wr, cy + h / 2 + wr * 2 - 2), fill=fade((30, 34, 44), a))
    if tag:
        tx = cx - hw / 2 + 4
        d.line((tx, cy - h / 2 - h * 0.08, tx - w * 0.12, cy - h / 2 + h * 0.18), fill=fade(tagcol, a), width=3)
        rrect(d, (tx - w * 0.24, cy - h / 2 + h * 0.16, tx - w * 0.02, cy - h / 2 + h * 0.42), 5, fill=fade(tagcol, a))
    if sticker:
        rrect(d, (cx + w * 0.08, cy + h * 0.12, cx + w * 0.38, cy + h * 0.3), 4, fill=fade(PAPER, a))
        for i in range(7):
            x = cx + w * 0.11 + i * w * 0.035
            d.line((x, cy + h * 0.15, x, cy + h * 0.27), fill=fade(INK, a), width=2)

def conveyor(d, x0, x1, y, t, speed=160, h=34, a=1.0):
    rrect(d, (x0, y, x1, y + h), h // 2, fill=fade(PANEL, a), outline=fade(LINE, a), width=3)
    off = (t * speed) % 48
    x = x0 + 18 + off
    while x < x1 - 18:
        d.line((x, y + 8, x, y + h - 8), fill=fade(LINE, a), width=3)
        x += 48

def person(d, cx, cy, s, col=WHITE, a=1.0):
    c = fade(col, a)
    d.ellipse((cx - s * 0.22, cy - s * 0.62, cx + s * 0.22, cy - s * 0.18), fill=c)
    d.pieslice((cx - s * 0.42, cy - s * 0.1, cx + s * 0.42, cy + s * 0.74), 180, 360, fill=c)

def check(d, cx, cy, s, col=GREEN, a=1.0, width=10):
    d.line((cx - s * 0.5, cy, cx - s * 0.12, cy + s * 0.38, cx + s * 0.55, cy - s * 0.42), fill=fade(col, a), width=width, joint="curve")

def plane_side(d, cx, cy, s, col=WHITE, a=1.0):
    c = fade(col, a)
    rrect(d, (cx - s, cy - s * 0.13, cx + s * 0.85, cy + s * 0.13), int(s * 0.13), fill=c)
    d.polygon([(cx + s * 0.7, cy - s * 0.1), (cx + s * 0.98, cy - s * 0.48), (cx + s * 1.06, cy - s * 0.48), (cx + s * 0.95, cy)], fill=c)
    d.polygon([(cx - s * 0.05, cy + s * 0.02), (cx + s * 0.35, cy + s * 0.02), (cx + s * 0.05, cy + s * 0.42), (cx - s * 0.18, cy + s * 0.42)], fill=fade(tuple(int(v * .8) for v in col), a))
    for i in range(10):
        x = cx - s * 0.75 + i * s * 0.13
        d.ellipse((x - 5, cy - s * 0.06 - 5, x + 5, cy - s * 0.06 + 5), fill=fade(BG, a * 0.8, col))

def plane_top(d, cx, cy, s, ang, col=WHITE, a=1.0):
    pts = [(1, 0), (0.55, 0.08), (0.1, 0.75), (-0.05, 0.75), (0.15, 0.08), (-0.55, 0.06), (-0.75, 0.35), (-0.85, 0.35),
           (-0.75, 0), (-0.85, -0.35), (-0.75, -0.35), (-0.55, -0.06), (0.15, -0.08), (-0.05, -0.75), (0.1, -0.75), (0.55, -0.08)]
    ca, sa = math.cos(ang), math.sin(ang)
    d.polygon([(cx + s * (x * ca - y * sa), cy + s * (x * sa + y * ca)) for x, y in pts], fill=fade(col, a))

def barcode(d, x0, y0, x1, y1, seed=7, col=INK, a=1.0, bg=PAPER):
    rnd = random.Random(seed)
    x = x0
    while x < x1:
        w = rnd.choice([2, 2, 3, 4, 6])
        if rnd.random() > 0.42:
            d.rectangle((x, y0, min(x + w, x1), y1), fill=fade(col, a, bg))
        x += w + rnd.choice([2, 3, 4])

def wrap(s, f, maxw, d):
    words, lines, cur = s.split(), [], ""
    for w in words:
        trial = (cur + " " + w).strip()
        if d.textlength(trial, font=f) <= maxw:
            cur = trial
        else:
            lines.append(cur)
            cur = w
    if cur:
        lines.append(cur)
    return lines

def path_point(pts, u):
    """point at fraction u along polyline pts"""
    segs = [math.dist(pts[i], pts[i + 1]) for i in range(len(pts) - 1)]
    total = sum(segs)
    dist = clamp(u) * total
    for i, L in enumerate(segs):
        if dist <= L or i == len(segs) - 1:
            f = 0 if L == 0 else clamp(dist / L)
            return (lerp(pts[i][0], pts[i + 1][0], f), lerp(pts[i][1], pts[i + 1][1], f))
        dist -= L

def partial_path(pts, u):
    segs = [math.dist(pts[i], pts[i + 1]) for i in range(len(pts) - 1)]
    total = sum(segs)
    dist = clamp(u) * total
    out = [pts[0]]
    for i, L in enumerate(segs):
        if dist >= L:
            out.append(pts[i + 1]); dist -= L
        else:
            f = dist / L if L else 0
            out.append((lerp(pts[i][0], pts[i + 1][0], f), lerp(pts[i][1], pts[i + 1][1], f)))
            break
    return out

def logo(d, cx, cy, scale=1.0, a=1.0, t=0):
    f = font("head", int(120 * scale))
    text(d, (cx, cy), "HOW IT RUNS", f, WHITE, a=a)
    w = d.textlength("HOW IT RUNS", font=f)
    y = cy + 80 * scale
    rrect(d, (cx - w / 2, y, cx + w / 2, y + 16 * scale), 8 * scale, fill=fade(AMBER, a))
    off = (t * 120) % 40
    x = cx - w / 2 + off
    while x < cx + w / 2 - 6:
        d.line((x, y + 3 * scale, x, y + 13 * scale), fill=fade(BG, a * 0.6, AMBER), width=max(2, int(3 * scale)))
        x += 40
~~~~

### File: scripts/narrate.py
~~~~
"""Usage: python3 narrate.py EPISODE_DIR   (EPISODE_DIR/script.py defines SCENES, SPEAK_FIX)
Writes EPISODE_DIR/narration.wav and EPISODE_DIR/timeline.json"""
import json, os, sys, importlib.util, numpy as np, soundfile as sf
from kokoro_onnx import Kokoro
ep = os.path.abspath(sys.argv[1])
spec = importlib.util.spec_from_file_location("script", os.path.join(ep, "script.py")); S = importlib.util.module_from_spec(spec); spec.loader.exec_module(S)
SR, GAP, LEAD, TAIL = 24000, 0.38, 0.3, 0.4
home = os.path.expanduser("~/tts")
k = Kokoro(f"{home}/kokoro-v1.0.int8.onnx", f"{home}/voices-v1.0.bin")
VOICE = "af_heart"  # channel voice: keep the same every episode
timeline, audio, t = [], [], 0.0
for sid, sents in S.SCENES:
    scene = {"id": sid, "start": t, "sentences": []}
    chunk = [np.zeros(int(LEAD * SR), np.float32)]; local = LEAD
    for s in sents:
        spoken = s
        for a, b in getattr(S, "SPEAK_FIX", {}).items():
            spoken = spoken.replace(a, b)
        wav, sr = k.create(spoken, voice=VOICE, speed=1.0, lang="en-us")
        dur = len(wav) / SR
        scene["sentences"].append({"text": s, "start": local, "dur": dur})
        chunk += [wav.astype(np.float32), np.zeros(int(GAP * SR), np.float32)]; local += dur + GAP
    chunk.append(np.zeros(int(TAIL * SR), np.float32))
    a = np.concatenate(chunk); scene["dur"] = len(a) / SR
    audio.append(a); t += scene["dur"]; timeline.append(scene)
    print(sid, round(scene["dur"], 1), flush=True)
sf.write(os.path.join(ep, "narration.wav"), np.concatenate(audio), SR)
json.dump(timeline, open(os.path.join(ep, "timeline.json"), "w"), indent=1)
print("total", round(t, 1))
~~~~

### File: scripts/render.py
~~~~
"""Usage:
  python3 render.py EPISODE_DIR stills sceneid:seconds ...   -> EPISODE_DIR/out/still_*.jpg (check these first)
  python3 render.py EPISODE_DIR all                          -> EPISODE_DIR/out/sNN.mp4 per scene
EPISODE_DIR/scenes.py must define SCENE_FUNCS = {scene_id: fn(d, t, D, ss)}"""
import json, os, subprocess, sys, importlib.util
from multiprocessing import Pool
from PIL import Image, ImageDraw
HERE = os.path.dirname(os.path.abspath(__file__)); sys.path.insert(0, HERE)
from gfx import *
EP = os.path.abspath(sys.argv[1]); sys.path.insert(0, EP)
spec = importlib.util.spec_from_file_location("scenes", os.path.join(EP, "scenes.py")); SC = importlib.util.module_from_spec(spec); spec.loader.exec_module(SC)
FPS = 30
OUT = os.path.join(EP, "out"); os.makedirs(OUT, exist_ok=True)
TL = json.load(open(os.path.join(EP, "timeline.json")))
CAP_F = font("body", 38)
_meas = ImageDraw.Draw(Image.new("RGB", (10, 10)))

def caption_chunks(scene):
    out = []
    for s in scene["sentences"]:
        lines = wrap(s["text"], CAP_F, 1500, _meas)
        groups = [lines[k:k + 2] for k in range(0, len(lines), 2)]
        total = sum(len(" ".join(g)) for g in groups); t0 = s["start"]
        for g in groups:
            dur = s["dur"] * len(" ".join(g)) / total
            out.append((t0, t0 + dur, g)); t0 += dur
    return out

def draw_caps(d, caps, t):
    for a0, a1, lines in caps:
        if a0 - 0.05 <= t < a1 + 0.25:
            n = len(lines); y = 1030 - (n - 1) * 50
            w = max(d.textlength(l, font=CAP_F) for l in lines)
            rrect(d, (960 - w / 2 - 26, y - 34, 960 + w / 2 + 26, y + (n - 1) * 50 + 34), 16, fill=(4, 8, 16))
            for k, l in enumerate(lines):
                d.text((960, y + k * 50), l, font=CAP_F, fill=WHITE, anchor="mm")
            break

def frame(scene, t, caps):
    img = Image.new("RGB", (W, H), BG); d = ImageDraw.Draw(img)
    SC.SCENE_FUNCS[scene["id"]](d, t, scene["dur"], [s["start"] for s in scene["sentences"]])
    d.text((60, 52), "HOW IT RUNS", font=font("head", 26), fill=fade(MUTED, 0.55), anchor="lm")
    draw_caps(d, caps, t)
    return img

def render_scene(idx):
    scene = TL[idx]; caps = caption_chunks(scene); n = int(round(scene["dur"] * FPS))
    tmp, final = f"{OUT}/s{idx:02d}.tmp.mp4", f"{OUT}/s{idx:02d}.mp4"
    p = subprocess.Popen(["ffmpeg", "-y", "-loglevel", "error", "-f", "rawvideo", "-pix_fmt", "rgb24", "-s", f"{W}x{H}", "-r", str(FPS), "-i", "-",
                          "-c:v", "libx264", "-crf", "18", "-preset", "veryfast", "-pix_fmt", "yuv420p", "-r", str(FPS), tmp], stdin=subprocess.PIPE)
    for f in range(n):
        p.stdin.write(frame(scene, f / FPS, caps).tobytes())
    p.stdin.close()
    if p.wait() == 0:
        os.replace(tmp, final)
    return idx, n

def write_srt(path):
    def ts(x):
        return f"{int(x//3600):02d}:{int(x%3600//60):02d}:{int(x%60):02d},{int((x-int(x))*1000):03d}"
    k, out = 1, []
    for sc in TL:
        for a, b, lines in caption_chunks(sc):
            out.append(f"{k}\n{ts(sc['start']+a)} --> {ts(sc['start']+b)}\n" + "\n".join(lines) + "\n"); k += 1
    open(path, "w").write("\n".join(out))

if __name__ == "__main__":
    mode = sys.argv[2]
    if mode == "stills":
        for a in sys.argv[3:]:
            sid, t = a.split(":"); idx = [s["id"] for s in TL].index(sid)
            frame(TL[idx], float(t), caption_chunks(TL[idx])).save(f"{OUT}/still_{sid}_{float(t):.1f}.jpg", quality=88)
    elif mode == "srt":
        write_srt(sys.argv[3])
    else:
        with Pool(os.cpu_count() or 2) as pool:
            for idx, n in pool.imap_unordered(render_scene, range(len(TL))):
                print("done", idx, n, flush=True)
~~~~

### File: scripts/music.py
~~~~
import numpy as np, soundfile as sf, json
SR=44100
import sys,os; EP=sys.argv[1]; tl=json.load(open(os.path.join(EP,'timeline.json'))); D=sum(s['dur'] for s in tl)+1
n=int(D*SR); t=np.arange(n)/SR
def note(m): return 440*2**((m-69)/12)
chords=[[57,60,64],[53,57,60],[48,52,55],[55,59,62]]  # Am F C G
out=np.zeros(n)
cl=6.0
for k in range(int(D/cl)+1):
    s=int(k*cl*SR); e=min(n,int((k+1)*cl*SR+1.5*SR))
    if s>=n: break
    tt=np.arange(e-s)/SR
    env=np.minimum(1,tt/1.5)*np.exp(-np.maximum(0,tt-cl)/0.6)
    for m in chords[k%4]:
        f=note(m)
        out[s:e]+=env*(np.sin(2*np.pi*f*tt)+0.3*np.sin(2*np.pi*2*f*tt+0.4)+0.15*np.sin(2*np.pi*f*1.003*tt))
    b=note(chords[k%4][0]-12)
    out[s:e]+=0.8*env*np.sin(2*np.pi*b*tt)
# soft ticking pulse (conveyor feel)
pulse=np.zeros(n); step=int(SR*0.5)
for i in range(0,n-2000,step):
    L=1500; pulse[i:i+L]+=np.exp(-np.arange(L)/180)*np.sin(2*np.pi*1800*np.arange(L)/SR)*0.25
out=out/np.max(np.abs(out))*0.5+pulse*0.5
fade=np.minimum(1,t/2)*np.minimum(1,(D-t)/3)
sf.write(os.path.join(EP,'music.wav'),(out*fade*0.9).astype(np.float32),SR)
print(D)
~~~~

### File: scripts/assemble.sh
~~~~
#!/bin/bash
# Usage: assemble.sh EPISODE_DIR "Final Title"   -> EPISODE_DIR/out/<Final Title>.mp4 and .srt
set -e
EP=$(cd "$1" && pwd); NAME="$2"; S=$(dirname "$(readlink -f "$0")")
python3 "$S/music.py" "$EP"
cd "$EP/out"
ls s[0-9][0-9].mp4 | sort | sed "s/.*/file '&'/" > list.txt
ffmpeg -y -loglevel error -f concat -safe 0 -i list.txt -c copy video_only.mp4
ffmpeg -y -loglevel error -i video_only.mp4 -i ../narration.wav -i ../music.wav -filter_complex \
 "[1:a]aresample=48000,volume=1.6,asplit=2[nv1][nv2];[2:a]aresample=48000,volume=0.09[mu];[mu][nv1]sidechaincompress=threshold=0.03:ratio=6:attack=20:release=400[md];[nv2][md]amix=inputs=2:normalize=0,loudnorm=I=-14:TP=-1.5:LRA=11[aout]" \
 -map 0:v -map "[aout]" -c:v copy -c:a aac -b:a 192k -shortest final.tmp.mp4
mv final.tmp.mp4 "$NAME.mp4"
python3 "$S/render.py" "$EP" srt "$EP/out/$NAME.srt"
ffprobe -v error -show_entries format=duration -of default=nw=1 "$NAME.mp4"
~~~~

### File: scripts/shorts.py
~~~~
"""Cut vertical Shorts (1080x1920) out of a rendered episode.
Usage: python3 shorts.py EPISODE_DIR        (reads EPISODE_DIR/shorts.json, timeline.json, narration.wav, scenes.py)
shorts.json: [{"name": "...", "scene": "scene_id", "first": 0, "last": 4,
               "hook": "new spoken first line", "onscreen": "2-4 WORDS"}]
Writes EPISODE_DIR/out/short_<n>_<name>.mp4 (+ a still at 3 s for checking)."""
import json, os, subprocess, sys, importlib.util
import numpy as np, soundfile as sf
from PIL import Image, ImageDraw
HERE = os.path.dirname(os.path.abspath(__file__)); sys.path.insert(0, HERE)
from gfx import *
from kokoro_onnx import Kokoro

EP = os.path.abspath(sys.argv[1]); sys.path.insert(0, EP)
spec = importlib.util.spec_from_file_location("scenes", os.path.join(EP, "scenes.py")); SC = importlib.util.module_from_spec(spec); spec.loader.exec_module(SC)
TL = {s["id"]: s for s in json.load(open(os.path.join(EP, "timeline.json")))}
SHORTS = json.load(open(os.path.join(EP, "shorts.json")))
OUT = os.path.join(EP, "out"); os.makedirs(OUT, exist_ok=True)
SW, SH, FPS, SR = 1080, 1920, 30, 24000
home = os.path.expanduser("~/tts")
K = Kokoro(f"{home}/kokoro-v1.0.int8.onnx", f"{home}/voices-v1.0.bin")
NARR, nsr = sf.read(os.path.join(EP, "narration.wav"), dtype="float32")
CAP = font("head", 64)
_m = ImageDraw.Draw(Image.new("RGB", (10, 10)))

def tts(s):
    w, _ = K.create(s, voice="af_heart", speed=1.0, lang="en-us")
    return w.astype(np.float32)

def word_chunks(text, t0, dur, n=4):
    words = text.split(); groups = [" ".join(words[k:k + n]) for k in range(0, len(words), n)]
    total = sum(len(g) for g in groups); out = []
    for g in groups:
        d = dur * len(g) / total; out.append((t0, t0 + d, g)); t0 += d
    return out

def make(idx, sh):
    sc = TL[sh["scene"]]; sents = sc["sentences"][sh["first"]:sh["last"] + 1]
    hook = tts(sh["hook"]); hd = len(hook) / SR
    a0 = sc["start"] + sents[0]["start"] - 0.1
    a1 = sc["start"] + sents[-1]["start"] + sents[-1]["dur"] + 0.35
    body = NARR[int(a0 * SR):int(a1 * SR)]
    cta = tts("The full video is on How It Runs."); cd = len(cta) / SR
    gap = np.zeros(int(0.25 * SR), np.float32)
    audio = np.concatenate([np.zeros(int(0.15 * SR), np.float32), hook, gap, body, gap, cta, np.zeros(int(0.4 * SR), np.float32)])
    D = len(audio) / SR
    body_t0 = 0.15 + hd + 0.25
    cta_t0 = body_t0 + len(body) / SR + 0.25
    caps = word_chunks(sh["hook"], 0.15, hd)
    for s in sents:
        caps += word_chunks(s["text"], body_t0 + (s["start"] - sents[0]["start"] + 0.1), s["dur"])
    caps += word_chunks("The full video is on How It Runs.", cta_t0, cd)
    wav = f"{OUT}/short_{idx}.wav"; sf.write(wav, audio, SR)
    ss = [s["start"] for s in sc["sentences"]]
    scene_t0 = sents[0]["start"] - 0.1
    name = f"{OUT}/short_{idx}_{sh['name']}"
    p = subprocess.Popen(["ffmpeg", "-y", "-loglevel", "error", "-f", "rawvideo", "-pix_fmt", "rgb24", "-s", f"{SW}x{SH}", "-r", str(FPS), "-i", "-",
                          "-i", wav, "-c:v", "libx264", "-crf", "20", "-preset", "veryfast", "-pix_fmt", "yuv420p", "-c:a", "aac", "-b:a", "160k",
                          "-af", "loudnorm=I=-14:TP=-1.5", "-shortest", name + ".tmp.mp4"], stdin=subprocess.PIPE)
    for f in range(int(D * FPS)):
        t = f / FPS
        # scene time: frozen at start during the hook, then in sync with the narration, frozen at the end
        st = (scene_t0 + min(1.8, sents[0]["dur"])) if t < body_t0 else scene_t0 + min(t - body_t0, len(body) / SR)
        big = Image.new("RGB", (W, H), BG); SC.SCENE_FUNCS[sh["scene"]](ImageDraw.Draw(big), st, sc["dur"], ss)
        img = Image.new("RGB", (SW, SH), BG); d = ImageDraw.Draw(img)
        img.paste(big.crop((160, 0, 1760, 1080)).resize((1080, 729), Image.BILINEAR), (0, 560))
        # top: on-screen hook text (first 2.5 s big, then small header)
        a = clamp(t / 0.25)
        if t < 2.6:
            lines = wrap(sh["onscreen"], font("head", 110), 960, d)
            for k, l in enumerate(lines):
                text(d, (540, 260 + k * 120 - (len(lines) - 1) * 60), l, font("head", 110), AMBER, a=a)
        else:
            text(d, (540, 300), sh["onscreen"], font("head", 64 if len(sh["onscreen"]) < 22 else 50), AMBER)
        # captions
        for c0, c1, g in caps:
            if c0 <= t < c1 + 0.05:
                for k, l in enumerate(wrap(g, CAP, 960, d)):
                    text(d, (540, 1420 + k * 80), l, CAP, WHITE)
                break
        text(d, (540, 1780), "HOW IT RUNS", font("head", 40), MUTED, a=0.7)
        if abs(t - 3.0) < 0.5 / FPS:
            img.save(name + "_still.jpg", quality=85)
        p.stdin.write(img.tobytes())
    p.stdin.close()
    if p.wait() == 0:
        os.replace(name + ".tmp.mp4", name + ".mp4")
    os.remove(wav)
    print("short", idx, sh["name"], round(D, 1), "s", flush=True)

for i, sh in enumerate(SHORTS, 1):
    make(i, sh)
~~~~

### File: references/voice.md
~~~~
# How It Runs: narrator voice (the voice.md the yt-pack skills ask for)

- Who speaks: the How It Runs narrator. Curious, warm, precise. Never mentions AI or how the videos are made.
- Talking to: anyone curious, worldwide, roughly 13 and up. Assume no technical background.
- Sounds like: short spoken sentences, "you" and "your", concrete pictures (a suitcase, a carousel), one idea per sentence, light dry humour at most once per video.
- Never: hype words (insane, crazy, mind-blowing, secret, shocking), "smash that like button", "before we get started", made-up numbers, claims stronger than the source, advice on health, money or law.
- Will not claim: certainty where sources disagree; that something is "lost" when it's "delayed"; anything about a named company that a source doesn't state.
- Sign-off: "Subscribe, and I'll see you then."
~~~~

### File: examples/ep1-airport-bags/script.py
~~~~
"""How It Runs - Episode 1: How does an airport keep track of your bag?"""

TITLE = "How Does an Airport Keep Track of Your Bag?"

SCENES = [
    ("hook", [
        "You hand over your suitcase, it slides through a rubber curtain, and it's gone.",
        "Thousands of kilometres later, you expect it to roll out onto a carousel, right on time.",
        "Last year, around five billion people flew.",
        "And for every thousand of them, fewer than five had a problem with their bag.",
        "So how does an airport actually keep track of yours?",
        "This is How It Runs.",
    ]),
    ("tag", [
        "It starts at check-in, with that sticky paper tag wrapped around your handle.",
        "The big letters are your destination's airport code.",
        "But the part that matters most is the barcode, which holds a ten-digit number, unique to your bag.",
        "Airlines call it the licence plate.",
        "The moment it's printed, the airline sends a message to the airport's computers: this plate belongs to this passenger, on this flight, going here.",
        "There's even a small backup sticker stuck straight onto the bag, in case the main tag gets ripped off.",
    ]),
    ("maze", [
        "Then your bag drops into the baggage hall, a hidden maze of conveyor belts that can stretch for kilometres.",
        "At Hong Kong's airport, bags are checked in on level seven, and travel five floors down to the baggage hall.",
        "The first stop is an automatic tag reader: a ring of lasers and cameras that scans the barcode from every angle, because the tag could be facing any direction.",
        "If the reader can't make sense of it, the bag is pulled aside, and a person scans it by hand.",
    ]),
    ("security", [
        "Next comes security.",
        "Checked bags pass through an explosive detection machine, a scanner that looks inside without opening anything.",
        "Most bags are cleared automatically, in seconds.",
        "Anything the machine can't clear is sent to a human screener for a closer look.",
        "Every bag gets a security status, and the system won't send it any further without one.",
    ]),
    ("sorting", [
        "Now the system knows two things: who the bag belongs to, and that it's safe.",
        "So it starts steering.",
        "Along the belts are diverters, pushers and tilting trays that work like the points on a railway track.",
        "A central computer flips them at just the right moment, sending each bag down the branch that leads to its flight.",
        "If you checked in early, your bag might wait in an automated storage rack for hours, until it's time to load your flight.",
    ]),
    ("loading", [
        "Eventually your bag reaches the make-up area, where handlers load bags into carts or metal containers for a single flight.",
        "Each bag is scanned again as it goes in.",
        "And it's checked against the list of passengers on that flight.",
        "Then it's driven out across the tarmac and loaded into the hold, with one more scan.",
    ]),
    ("tracking", [
        "Those scans aren't random.",
        "Since 2018, IATA, the airlines' global trade body, has required its members to track every bag at four key moments.",
        "When it's checked in, when it's loaded onto the plane, when it's handed over between flights, and when it arrives.",
        "That's how an airline can tell you where your bag went missing, and sometimes where it is right now.",
        "Newer tags also hide a tiny radio chip, called RFID.",
        "Unlike a barcode, it can be read by radio, even if the tag is crumpled or facing the wrong way.",
        "In 2019, IATA's member airlines voted unanimously to support rolling it out worldwide.",
    ]),
    ("wrong", [
        "So what happens when it goes wrong?",
        "In 2025, about twenty-four million bags were mishandled.",
        "That sounds like a lot, but the rate has fallen by almost three quarters since 2007.",
        "And most of those bags weren't lost at all, just delayed.",
        "The riskiest moment is a connection, when your bag has to jump from one plane to another in a short window.",
        "Airlines care, too: one mishandled bag can wipe out the profit from more than thirty seats.",
    ]),
    ("tips", [
        "So, three things you can do.",
        "Peel off old tags and stickers, so a scanner doesn't read the wrong barcode.",
        "Put your name and phone number inside your bag, as well as outside.",
        "And keep the little receipt the airline gives you, because it carries your bag's licence plate number.",
    ]),
    ("outro", [
        "So the next time your suitcase vanishes behind that rubber curtain, it isn't really gone.",
        "It's being scanned, screened, steered and tracked, all the way to the other side.",
        "Next week: what actually happens in the two seconds after you tap your card.",
        "Subscribe, and I'll see you then.",
    ]),
]

# Words the TTS should say differently from how captions show them
SPEAK_FIX = {"IATA": "eye-ah-tah", "RFID": "R F I D", "2018": "twenty eighteen",
             "2019": "twenty nineteen", "2025": "twenty twenty-five", "2007": "two thousand and seven",
             "How It Runs": "How It Runs"}
~~~~

### File: examples/ep1-airport-bags/scenes.py
~~~~
import math
from gfx import *

def seg(ss, D, i):
    """(start, end) of sentence i's visual window"""
    return ss[i], (ss[i + 1] if i + 1 < len(ss) else D)

def cur(ss, t):
    i = 0
    for k, s in enumerate(ss):
        if t >= s - 0.15:
            i = k
    return i

def win_alpha(t, a0, a1, fin=0.35, fout=0.3):
    return clamp((t - a0) / fin) * clamp((a1 - t) / fout)

# ---------------------------------------------------------------- 1 HOOK
def hook(d, t, D, ss):
    i = cur(ss, t)
    if i <= 0:
        a = win_alpha(t, 0, ss[1])
        conveyor(d, 0, 1920, 640, t, a=a)
        x = lerp(260, 1600, ease((t - 0.3) / (ss[1] - 0.6)))
        suitcase(d, x, 520, 150, 200, BLUE, a=a)
        # rubber curtain
        for k in range(9):
            sw = math.sin(t * 6 + k) * 6 * clamp(1 - abs(x - 1380) / 200)
            d.polygon([(1300 + k * 18, 300), (1316 + k * 18, 300), (1316 + k * 18 + sw, 640), (1300 + k * 18 + sw, 640)], fill=fade((40, 46, 58), a))
        rrect(d, (1280, 270, 1480, 305), 6, fill=fade(PANEL, a))
    elif i == 1:
        s0, s1 = seg(ss, D, 1)
        a = win_alpha(t, s0, s1)
        A, B = (420, 700), (1500, 620)
        text(d, (A[0], A[1] + 60), "DEPART", font("semi", 34), MUTED, a=a)
        text(d, (B[0], B[1] + 60), "ARRIVE", font("semi", 34), MUTED, a=a)
        pts = [(lerp(A[0], B[0], u), lerp(A[1], B[1], u) - math.sin(u * math.pi) * 360) for u in [k / 60 for k in range(61)]]
        u = ease((t - s0) / (s1 - s0 - 0.8))
        for k in range(0, 60, 2):
            if k / 60 < u:
                d.line((pts[k], pts[k + 1]), fill=fade(AMBER, a), width=5)
        for p in (A, B):
            d.ellipse((p[0] - 14, p[1] - 14, p[0] + 14, p[1] + 14), fill=fade(WHITE, a))
        k = int(u * 59)
        ang = math.atan2(pts[k + 1][1] - pts[k][1], pts[k + 1][0] - pts[k][0])
        plane_top(d, pts[k][0], pts[k][1], 50, ang, WHITE, a)
        if u > 0.95:
            suitcase(d, B[0], B[1] - 150, 90, 120, BLUE, a=a * clamp((t - s0 - (s1 - s0 - 0.8)) / 0.4))
    elif i == 2:
        s0, s1 = seg(ss, D, 2)
        a = win_alpha(t, s0, s1)
        u = eout((t - s0) / 1.6); n = 5_000_000_000 if u > 0.995 else int(5_000_000_000 * u)
        text(d, (960, 470), f"{n:,}", font("head", 150), AMBER, a=a)
        text(d, (960, 600), "passengers flew in 2025", font("semi", 52), WHITE, a=a)
    elif i == 3:
        s0, s1 = seg(ss, D, 3)
        a = win_alpha(t, s0, s1)
        cols, rows, sp = 50, 20, 26
        x0, y0 = 960 - cols * sp / 2, 200
        hl = {(7, 4), (21, 15), (33, 8), (44, 12), (12, 17)}
        for r in range(rows):
            for c in range(cols):
                x, y = x0 + c * sp, y0 + r * sp
                if (c, r) in hl:
                    k = sorted(hl).index((c, r))
                    b = clamp((t - s0 - 1.0 - k * 0.25) / 0.3)
                    rr = 7 + 5 * b
                    d.ellipse((x - rr, y - rr, x + rr, y + rr), fill=fade(AMBER if b > 0 else LINE, a))
                else:
                    d.ellipse((x - 6, y - 6, x + 6, y + 6), fill=fade(LINE, a))
        text(d, (960, 800), "4.9 in every 1,000 passengers", font("head", 64), WHITE, a=a)
        text(d, (960, 870), "had a bag mishandled in 2025", font("semi", 40), MUTED, a=a)
    elif i == 4:
        s0, s1 = seg(ss, D, 4)
        a = win_alpha(t, s0, s1)
        f = font("head", 104)
        text(d, (960, 440), "HOW DOES AN AIRPORT", f, WHITE, a=a * clamp((t - s0) / 0.3))
        text(d, (960, 570), "KEEP TRACK OF", f, WHITE, a=a * clamp((t - s0 - 0.35) / 0.3))
        text(d, (960, 700), "YOUR BAG?", f, AMBER, a=a * clamp((t - s0 - 0.7) / 0.3))
    else:
        s0, s1 = seg(ss, D, 5)
        a = win_alpha(t, s0, s1 + 0.2, fout=0.6)
        logo(d, 960, 470, 1.0, a, t)
        text(d, (960, 640), "how everyday things actually work", font("semi", 40), MUTED, a=a * clamp((t - s0 - 0.6) / 0.4))

# ---------------------------------------------------------------- 2 TAG
def draw_tag(d, cx, cy, sc, a, t, hl_code=0.0, hl_bar=0.0, digits=1.0):
    w, h = 1100 * sc, 330 * sc
    x0, y0 = cx - w / 2, cy - h / 2
    rrect(d, (x0, y0, x0 + w, y0 + h), int(20 * sc), fill=fade(PAPER, a))
    d.rectangle((x0 + w * 0.36, y0 + 20 * sc, x0 + w * 0.36 + 3, y0 + h - 20 * sc), fill=fade((200, 196, 186), a))
    if hl_code > 0:
        rrect(d, (x0 + 30 * sc, y0 + 40 * sc, x0 + w * 0.34, y0 + 230 * sc), int(14 * sc), outline=fade(AMBER, a * hl_code), width=max(3, int(8 * sc)))
    text(d, (x0 + w * 0.18, y0 + 135 * sc), "SYD", font("head", int(150 * sc)), INK, a=a, bg=PAPER)
    text(d, (x0 + w * 0.18, y0 + 270 * sc), "FLT 421  ·  04 DEC", font("mono", int(26 * sc)), INK, a=a, bg=PAPER)
    bx0, bx1 = x0 + w * 0.42, x0 + w - 40 * sc
    barcode(d, bx0, y0 + 50 * sc, bx1, y0 + 220 * sc, seed=11, a=a)
    if hl_bar > 0:
        rrect(d, (bx0 - 16 * sc, y0 + 34 * sc, bx1 + 16 * sc, y0 + 300 * sc), int(14 * sc), outline=fade(AMBER, a * hl_bar), width=max(3, int(8 * sc)))
    plate = "0 123 482913"
    n = int(len(plate) * clamp(digits))
    text(d, ((bx0 + bx1) / 2, y0 + 262 * sc), plate[:n].ljust(len(plate)), font("mono", int(40 * sc)), INK, a=a, bg=PAPER)

def tag(d, t, D, ss):
    i = cur(ss, t)
    if i <= 3:
        a = win_alpha(t, 0, ss[4])
        y = lerp(1300, 470, eout((t - 0.2) / 0.9))
        hc = clamp((t - ss[1]) / 0.4) * (1 - clamp((t - ss[2]) / 0.3))
        hb = clamp((t - ss[2]) / 0.4)
        dg = 1.0 if t < ss[2] else clamp((t - ss[2] - 0.6) / 2.0)
        if t < ss[2]:
            dg = 1.0
        draw_tag(d, 960, y, 1.0, a, t, hc, hb, dg)
        if i == 0:
            text(d, (960, 800), "The bag tag", font("head", 60), WHITE, a=a * clamp((t - 1.0) / 0.4))
        if i == 1:
            text(d, (960, 800), "Destination airport code", font("head", 56), AMBER, a=a * clamp((t - ss[1] - 0.2) / 0.4))
        if i == 2:
            text(d, (960, 800), "10-digit number, unique to your bag", font("head", 56), AMBER, a=a * clamp((t - ss[2] - 0.6) / 0.4))
        if i == 3:
            pill(d, 960, 810, "THE LICENCE PLATE", font("head", 60), BG, AMBER, a=a * eout((t - ss[3]) / 0.3))
    elif i == 4:
        s0, s1 = seg(ss, D, 4)
        a = win_alpha(t, s0, s1)
        draw_tag(d, 560, 470, 0.55, a, t)
        # message travels to computer
        u = ease((t - s0 - 0.5) / 1.2)
        d.line((880, 470, lerp(880, 1150, u), 470), fill=fade(AMBER, a), width=6)
        if u > 0.98:
            d.polygon([(1150, 450), (1180, 470), (1150, 490)], fill=fade(AMBER, a))
        rrect(d, (1200, 260, 1760, 690), 24, fill=fade(PANEL, a), outline=fade(LINE, a), width=3)
        text(d, (1230, 310), "AIRPORT BAGGAGE SYSTEM", font("semi", 30), MUTED, anchor="lm", a=a)
        rows = [("PLATE", "0123482913"), ("PASSENGER", "TRAVELLER / A"), ("FLIGHT", "421"), ("TO", "SYD")]
        for k, (kk, vv) in enumerate(rows):
            b = a * clamp((t - s0 - 1.6 - k * 0.6) / 0.3)
            text(d, (1230, 400 + k * 75), kk, font("semi", 30), MUTED, anchor="lm", a=b, bg=PANEL)
            text(d, (1730, 400 + k * 75), vv, font("mono", 34), WHITE, anchor="rm", a=b, bg=PANEL)
        text(d, (960, 820), "Bag message sent at check-in", font("head", 52), WHITE, a=a * clamp((t - s0 - 0.8) / 0.4))
    else:
        s0, s1 = seg(ss, D, 5)
        a = win_alpha(t, s0, s1)
        suitcase(d, 960, 480, 300, 400, BLUE, a=a, sticker=True)
        p = 0.5 + 0.5 * math.sin((t - s0) * 5)
        rrect(d, (960 + 300 * 0.08 - 14, 480 + 400 * 0.12 - 14, 960 + 300 * 0.38 + 14, 480 + 400 * 0.3 + 14), 10, outline=fade(AMBER, a * (0.5 + 0.5 * p)), width=6)
        d.line((1100, 560, 1300, 640), fill=fade(AMBER, a), width=4)
        text(d, (1310, 640), "backup sticker", font("head", 52), AMBER, anchor="lm", a=a)

# ---------------------------------------------------------------- 3 MAZE
NET = [
    [(-20, 300), (500, 300), (500, 520), (1100, 520), (1100, 300), (1940, 300)],
    [(-20, 760), (380, 760), (380, 520)],
    [(700, 520), (700, 840), (1500, 840), (1500, 600), (1940, 600)],
    [(1100, 520), (1300, 520), (1300, 180), (1940, 180)],
    [(900, 840), (900, 900), (1940, 900)],
    [(1500, 840), (1700, 840), (1700, 420), (1940, 420)],
]

def maze(d, t, D, ss):
    i = cur(ss, t)
    if i == 0:
        s0, s1 = seg(ss, D, 0)
        a = win_alpha(t, s0, s1)
        for k, p in enumerate(NET):
            u = ease((t - s0 - k * 0.35) / 1.6)
            pp = partial_path(p, u)
            if len(pp) > 1:
                d.line(pp, fill=fade(LINE, a), width=22, joint="curve")
        cols = [BLUE, AMBER, TEAL, RED, GREEN]
        for k, p in enumerate(NET):
            for j in range(3):
                u = ((t * 0.06 + j / 3 + k * 0.17) % 1)
                if u < ease((t - s0 - k * 0.35) / 1.6):
                    x, y = path_point(p, u)
                    rrect(d, (x - 14, y - 11, x + 14, y + 11), 4, fill=fade(cols[(k + j) % 5], a))
    elif i == 1:
        s0, s1 = seg(ss, D, 1)
        a = win_alpha(t, s0, s1)
        top, gap = 220, 120
        for k in range(6):
            y = top + k * gap
            lv = 7 - k
            col = AMBER if lv in (7, 2) else LINE
            d.line((600, y, 1500, y), fill=fade(col, a), width=4)
            text(d, (560, y), f"L{lv}", font("head", 40), AMBER if lv in (7, 2) else MUTED, anchor="rm", a=a)
        text(d, (1540, top - 40), "CHECK-IN", font("semi", 32), WHITE, anchor="lm", a=a)
        text(d, (1540, top + 5 * gap - 40), "BAGGAGE HALL", font("semi", 32), WHITE, anchor="lm", a=a)
        chute = [(700, top - 50), (1000, top - 50), (1000, top + 5 * gap - 50), (1400, top + 5 * gap - 50)]
        d.line(chute, fill=fade(PANEL, a), width=30, joint="curve")
        u = ease((t - s0 - 0.6) / (s1 - s0 - 1.2))
        x, y = path_point(chute, u)
        suitcase(d, x, y - 30, 50, 66, BLUE, a=a, tag=False)
        text(d, (960, 890), "Hong Kong International Airport", font("semi", 34), MUTED, a=a)
    elif i == 2:
        s0, s1 = seg(ss, D, 2)
        a = win_alpha(t, s0, s1)
        conveyor(d, 0, 1920, 700, t, a=a)
        x = lerp(200, 1700, ease((t - s0 - 0.3) / (s1 - s0 - 0.8)))
        suitcase(d, x, 590, 130, 170, BLUE, a=a)
        rrect(d, (820, 300, 1100, 740), 40, outline=fade(MUTED, a), width=18)
        if abs(x - 960) < 200:
            for k in range(12):
                ang = k / 12 * 2 * math.pi + t * 3
                sx, sy = 960 + 125 * math.cos(ang), 520 + 205 * math.sin(ang)
                d.line((sx, sy, x, 560), fill=fade(RED, a * 0.8), width=3)
        text(d, (960, 240), "AUTOMATIC TAG READER", font("head", 46), WHITE, a=a)
        if x > 1200:
            check(d, 1450, 400, 80, GREEN, a=a)
            text(d, (1530, 400), "READ", font("head", 52), GREEN, anchor="lm", a=a)
    else:
        s0, s1 = seg(ss, D, 3)
        a = win_alpha(t, s0, s1)
        main = [(-20, 520), (1940, 520)]
        side = [(700, 520), (900, 800), (1300, 800)]
        d.line(main, fill=fade(LINE, a), width=30)
        d.line(side, fill=fade(LINE, a), width=30, joint="curve")
        u = ease((t - s0 - 0.3) / (s1 - s0 - 1.0))
        p = path_point([(100, 520)] + side, u)
        suitcase(d, p[0], p[1] - 70, 90, 120, BLUE, a=a, tagcol=RED)
        text(d, (300, 420), "?", font("head", 90), RED, a=a * (1 - clamp(u * 3)))
        person(d, 1420, 760, 140, WHITE, a=a)
        text(d, (1420, 900), "scanned by hand", font("head", 44), WHITE, a=a * clamp((u - 0.8) / 0.2))

# ---------------------------------------------------------------- 4 SECURITY
def security(d, t, D, ss):
    i = cur(ss, t)
    a = win_alpha(t, 0, D, fout=0.5)
    if i == 0:
        s0, s1 = seg(ss, D, 0)
        b = win_alpha(t, s0, s1)
        text(d, (960, 520), "SECURITY", font("head", 140), WHITE, a=b)
        return
    conveyor(d, 0, 1920, 720, t, a=a)
    rrect(d, (760, 360, 1160, 740), 30, fill=fade(PANEL, a), outline=fade(MUTED, a), width=6)
    text(d, (960, 400), "EDS", font("head", 40), MUTED, a=a, bg=PANEL)
    # screen
    rrect(d, (820, 120, 1100, 320), 16, fill=fade((10, 30, 50), a), outline=fade(BLUE, a), width=4)
    period = 3.2
    tt = t - ss[1]
    n = int(tt // period) if tt > 0 else -1
    ph = (tt % period) / period if tt > 0 else 0
    flagged = (n == 3 or n == 5) and t >= ss[3] - 0.5
    # current bag position
    for k in range(-1, 2):
        u = ph + k
        x = lerp(-150, 2070, (u + 1) / 3)
        isf = flagged and k == 0
        col = AMBER if (isf and x > 1160) else BLUE
        if isf and x > 1250:
            y = 610 + (x - 1250) * 0.9
        else:
            y = 610
        if not (760 < x < 1160):
            suitcase(d, x, y, 110, 150, col, a=a)
            if x > 1250 and t >= ss[2] and not isf:
                check(d, x, y - 130, 40, GREEN, a=a, width=8)
    # xray silhouettes inside screen
    if 0.35 < ph < 0.65:
        q = clamp((ph - 0.35) / 0.3)
        rrect(d, (880, 150, 1040, 290), 10, outline=fade(BLUE, a), width=3)
        d.ellipse((900, 180, 950, 230), outline=fade(TEAL, a), width=4)
        d.rectangle((965, 200, 1020, 270), outline=fade(AMBER if flagged else TEAL, a), width=4)
        d.line((880 + 160 * q, 150, 880 + 160 * q, 290), fill=fade(WHITE, a), width=2)
    if i == 1:
        text(d, (960, 880), "Explosive detection machine", font("head", 52), WHITE, a=a * clamp((t - ss[1] - 0.5) / 0.4))
    elif i == 2:
        pill(d, 960, 880, "CLEARED AUTOMATICALLY", font("head", 46), BG, GREEN, a=a * clamp((t - ss[2]) / 0.3))
    elif i == 3:
        pill(d, 960, 880, "SENT TO A HUMAN SCREENER", font("head", 46), BG, AMBER, a=a * clamp((t - ss[3]) / 0.3))
    elif i == 4:
        text(d, (960, 880), "No security status, no further", font("head", 52), WHITE, a=a * clamp((t - ss[4]) / 0.4))

# ---------------------------------------------------------------- 5 SORTING
LANES = [("FLT 421  SYD", BLUE, 300), ("FLT 88  SIN", AMBER, 540), ("FLT 12  LAX", TEAL, 780)]

def sorting(d, t, D, ss):
    i = cur(ss, t)
    if i <= 1:
        s0, s1 = 0, ss[2]
        a = win_alpha(t, s0, s1)
        suitcase(d, 960, 480, 200, 270, BLUE, a=a)
        b = clamp((t - ss[0] - 1.6) / 0.4)
        person(d, 640, 500, 150, WHITE, a=a * b)
        text(d, (640, 650), "WHOSE", font("head", 40), WHITE, a=a * b)
        c = clamp((t - ss[0] - 2.8) / 0.4)
        d.polygon([(1280, 400), (1360, 430), (1350, 520), (1280, 580), (1210, 520), (1200, 430)], fill=fade(GREEN, a * c))
        check(d, 1280, 485, 60, BG, a=a * c, width=10)
        text(d, (1280, 650), "SAFE", font("head", 40), GREEN, a=a * c)
        if i == 1:
            text(d, (960, 850), "Time to steer", font("head", 64), AMBER, a=a * clamp((t - ss[1]) / 0.3))
    elif i == 2:
        s0, s1 = seg(ss, D, 2)
        a = win_alpha(t, s0, s1)
        d.line([(-20, 600), (900, 600), (1940, 600)], fill=fade(LINE, a), width=36)
        d.line([(900, 600), (1300, 300), (1940, 300)], fill=fade(LINE, a), width=36, joint="curve")
        sw = ease((t - s0 - 1.5) / 0.4)
        ang = lerp(0, -0.64, sw)
        d.line((900, 600, 900 + 220 * math.cos(ang), 600 + 220 * math.sin(ang)), fill=fade(AMBER, a), width=14)
        d.ellipse((885, 585, 915, 615), fill=fade(AMBER, a))
        u = ease((t - s0 - 0.5) / (s1 - s0 - 1.0))
        path = [(100, 600), (900, 600), (1300, 300), (1900, 300)]
        x, y = path_point(path, u)
        suitcase(d, x, y - 75, 80, 105, BLUE, a=a)
        text(d, (960, 850), "Diverters work like railway points", font("head", 52), WHITE, a=a)
    elif i == 3:
        s0, s1 = seg(ss, D, 3)
        a = win_alpha(t, s0, s1)
        for name, col, y in LANES:
            path = [(-20, 540), (700, 540), (1000, y), (1480, y)]
            d.line(path, fill=fade(LINE, a), width=30, joint="curve")
            text(d, (1510, y), name, font("head", 36), col, anchor="lm", a=a)
        tt = t - s0
        for k in range(12):
            u = (tt - k * 0.55) / 2.6
            if 0 < u < 1:
                name, col, y = LANES[(k * 7) % 3]
                path = [(-20, 540), (700, 540), (1000, y), (1470, y)]
                x, yy = path_point(path, ease(u))
                suitcase(d, x, yy - 45, 50, 66, col, a=a, tag=False)
        rrect(d, (80, 140, 520, 260), 20, fill=fade(PANEL, a))
        text(d, (300, 200), "CENTRAL COMPUTER", font("head", 34), WHITE, a=a, bg=PANEL)
    else:
        s0, s1 = seg(ss, D, 4)
        a = win_alpha(t, s0, s1)
        cols, rows = 7, 4
        for r in range(rows):
            for c in range(cols):
                x, y = 480 + c * 140, 240 + r * 150
                rrect(d, (x - 60, y - 60, x + 60, y + 60), 10, outline=fade(LINE, a), width=4)
                k = r * cols + c
                b = clamp((t - s0 - 0.3 - k * 0.12) / 0.3)
                if k % 5 != 3:
                    suitcase(d, x, y + 4, 56, 74, [BLUE, AMBER, TEAL][k % 3], a=a * b, tag=False)
        text(d, (960, 900), "Early bag storage", font("head", 56), WHITE, a=a)

# ---------------------------------------------------------------- 6 LOADING
def uld(d, x, y, w, h, a):
    d.polygon([(x, y), (x + w, y), (x + w, y + h), (x + w * 0.18, y + h), (x, y + h * 0.7)], fill=fade(PANEL, a), outline=fade(MUTED, a))

def loading(d, t, D, ss):
    i = cur(ss, t)
    if i <= 2:
        a = win_alpha(t, 0, ss[3])
        uld(d, 1100, 300, 460, 420, a)
        text(d, (1330, 760), "FLT 421  SYD", font("head", 40), BLUE, a=a)
        n = int(clamp((t - 0.6) / 1.1))
        tt = t - 0.6
        slots = [(1240 + (k % 3) * 120, 640 - (k // 3) * 110) for k in range(9)]
        for k in range(9):
            st = k * 1.4
            u = clamp((tt - st) / 1.0)
            if tt > st:
                x = lerp(420, slots[k][0], ease(u)); y = lerp(560, slots[k][1], ease(u))
                suitcase(d, x, y, 80, 90, BLUE, a=a, tag=False)
                if t >= ss[1] and 0.3 < u < 0.7:
                    d.line((900, 300, x, y), fill=fade(RED, a), width=4)
                    text(d, (900, 260), "BEEP", font("head", 40), RED, a=a)
        conveyor(d, 200, 1000, 620, t, a=a)
        person(d, 980, 520, 120, MUTED, a=a)
        if i == 2:
            b = a * clamp((t - ss[2]) / 0.4)
            rrect(d, (200, 160, 760, 420), 20, fill=fade(PANEL, b), outline=fade(LINE, b), width=3)
            text(d, (240, 210), "PASSENGER LIST  ·  FLT 421", font("semi", 28), MUTED, anchor="lm", a=b, bg=PANEL)
            for k, nm in enumerate(["TRAVELLER / A", "NGUYEN / T", "SMITH / J"]):
                text(d, (240, 270 + k * 50), nm, font("mono", 30), WHITE, anchor="lm", a=b, bg=PANEL)
                check(d, 700, 270 + k * 50, 26, GREEN, a=b, width=5)
    else:
        s0, s1 = seg(ss, D, 3)
        a = win_alpha(t, s0, s1)
        d.rectangle((0, 760, 1920, 1080), fill=fade((18, 26, 40), a))
        plane_side(d, 1250, 470, 620, WHITE, a)
        u = ease((t - s0 - 0.3) / (s1 - s0 - 1.2))
        x = lerp(-300, 900, u)
        rrect(d, (x, 690, x + 140, 750), 10, fill=fade(AMBER, a))
        for k in range(3):
            cx = x - 180 - k * 200
            d.line((cx + 160, 735, cx + 180 + 20, 735), fill=fade(MUTED, a), width=6)
            rrect(d, (cx, 640, cx + 160, 750), 8, fill=fade(PANEL, a), outline=fade(MUTED, a), width=3)
            suitcase(d, cx + 50, 680, 40, 52, BLUE, a=a, tag=False)
            suitcase(d, cx + 110, 680, 40, 52, AMBER, a=a, tag=False)
        if u > 0.95:
            text(d, (900, 600), "SCAN", font("head", 44), RED, a=a)
        text(d, (960, 900), "Loaded into the hold", font("head", 56), WHITE, a=a)

# ---------------------------------------------------------------- 7 TRACKING
PTS = ["CHECK-IN", "LOADING", "TRANSFER", "ARRIVAL"]

def tracking(d, t, D, ss):
    i = cur(ss, t)
    if i <= 3:
        a = win_alpha(t, 0, ss[4])
        xs = [360 + k * 400 for k in range(4)]
        y = 500
        if i == 0:
            text(d, (960, 500), "Not random.", font("head", 110), WHITE, a=a * clamp(t / 0.3))
            return
        b = a * clamp((t - ss[1]) / 0.4)
        d.line((xs[0], y, xs[-1], y), fill=fade(LINE, b), width=8)
        text(d, (960, 250), "IATA RESOLUTION 753", font("head", 44), MUTED, a=b)
        text(d, (960, 310), "in force since 2018", font("semi", 32), MUTED, a=b)
        for k, x in enumerate(xs):
            lit = clamp((t - ss[2] - 0.2 - k * 1.1) / 0.3) if t >= ss[2] else 0
            col = AMBER if lit > 0.5 else LINE
            r = 34 + 8 * lit
            d.ellipse((x - r, y - r, x + r, y + r), fill=fade(col, b))
            text(d, (x, y), str(k + 1), font("head", 40), BG if lit > 0.5 else WHITE, a=b, bg=fade(col, b))
            text(d, (x, y + 90), PTS[k], font("head", 38), WHITE if lit > 0.5 else MUTED, a=b)
        if i == 3:
            u = ease((t - ss[3]) / 2.0)
            x = lerp(xs[0], xs[2] + 120, u)
            suitcase(d, x, y - 150, 70, 90, BLUE, a=a, tag=False)
            d.ellipse((x - 18, y - 260, x + 18, y - 224), fill=fade(RED, a))
            d.polygon([(x - 14, y - 236), (x + 14, y - 236), (x, y - 205)], fill=fade(RED, a))
            text(d, (960, 820), "Last seen: TRANSFER", font("head", 52), AMBER, a=a * clamp((u - 0.9) / 0.1))
    elif i <= 5:
        a = win_alpha(t, ss[4], ss[6])
        crumple = clamp((t - ss[5]) / 0.6) if i == 5 else 0
        ang = crumple * 0.5
        cx, cy = 760, 520
        w, h = 520, 200
        pts = [(-w / 2, -h / 2), (w / 2, -h / 2), (w / 2, h / 2), (-w / 2, h / 2)]
        ca, sa = math.cos(ang), math.sin(ang)
        poly = [(cx + x * ca - y * sa, cy + x * sa + y * ca) for x, y in pts]
        d.polygon(poly, fill=fade(PAPER, a))
        if crumple > 0:
            for k in range(4):
                p0 = poly[0]; p2 = poly[2]
                d.line((lerp(poly[0][0], poly[1][0], 0.2 + k * 0.2), lerp(poly[0][1], poly[1][1], 0.2 + k * 0.2),
                        lerp(poly[3][0], poly[2][0], 0.3 + k * 0.17), lerp(poly[3][1], poly[2][1], 0.3 + k * 0.17)), fill=fade((190, 184, 170), a * crumple), width=3)
        rrect(d, (cx - 50, cy - 40, cx + 50, cy + 40), 8, fill=fade(INK, a, PAPER))
        rrect(d, (cx - 100, cy - 70, cx + 100, cy + 70), 14, outline=fade(AMBER, a, PAPER), width=5)
        text(d, (cx, cy - 210), "RFID chip + antenna", font("head", 44), AMBER, a=a * clamp((t - ss[4] - 0.5) / 0.4))
        if i == 5:
            rrect(d, (1380, 360, 1520, 680), 20, fill=fade(PANEL, a), outline=fade(MUTED, a), width=4)
            text(d, (1450, 720), "READER", font("head", 34), MUTED, a=a)
            for k in range(4):
                r = ((t * 220 + k * 90) % 360)
                al = a * (1 - r / 360)
                d.arc((1380 - r, 520 - r, 1380 + r, 520 + r), 150, 210, fill=fade(TEAL, al), width=6)
            text(d, (960, 900), "Read by radio. No line of sight needed.", font("head", 48), WHITE, a=a * clamp((t - ss[5] - 0.8) / 0.4))
    else:
        s0, s1 = seg(ss, D, 6)
        a = win_alpha(t, s0, s1)
        text(d, (960, 430), "2019", font("head", 200), AMBER, a=a)
        text(d, (960, 600), "Unanimous vote for RFID worldwide", font("head", 56), WHITE, a=a * clamp((t - s0 - 0.6) / 0.4))
        text(d, (960, 680), "IATA Annual General Meeting, Seoul", font("semi", 36), MUTED, a=a * clamp((t - s0 - 0.6) / 0.4))

# ---------------------------------------------------------------- 8 WRONG
def wrong(d, t, D, ss):
    i = cur(ss, t)
    if i == 0:
        s0, s1 = seg(ss, D, 0)
        a = win_alpha(t, s0, s1)
        text(d, (960, 520), "When it goes wrong", font("head", 110), RED, a=a)
    elif i == 1:
        s0, s1 = seg(ss, D, 1)
        a = win_alpha(t, s0, s1)
        u = eout((t - s0) / 1.4); n = 24_000_000 if u > 0.995 else int(24_000_000 * u)
        text(d, (960, 470), f"{n:,}", font("head", 170), RED, a=a)
        text(d, (960, 610), "bags mishandled in 2025", font("semi", 52), WHITE, a=a)
    elif i == 2:
        s0, s1 = seg(ss, D, 2)
        a = win_alpha(t, s0, s1)
        base = 800
        g = eout((t - s0 - 0.3) / 1.2)
        rrect(d, (620, base - 520 * g, 860, base), 12, fill=fade(MUTED, a))
        rrect(d, (1060, base - 140 * g, 1300, base), 12, fill=fade(AMBER, a))
        d.line((520, base, 1400, base), fill=fade(LINE, a), width=4)
        text(d, (740, base + 50), "2007", font("head", 44), MUTED, a=a)
        text(d, (1180, base + 50), "2025", font("head", 44), AMBER, a=a)
        text(d, (960, 180), "Mishandling rate: down almost ¾", font("head", 56), WHITE, a=a)
    elif i == 3:
        s0, s1 = seg(ss, D, 3)
        a = win_alpha(t, s0, s1)
        g = eout((t - s0 - 0.2) / 1.0)
        d.ellipse((610, 250, 1110, 750), fill=fade(LINE, a))
        d.pieslice((610, 250, 1110, 750), -90, -90 + 280 * g, fill=fade(AMBER, a))
        d.ellipse((760, 400, 960, 600), fill=fade(BG, a))
        text(d, (1200, 440), "MOST: DELAYED", font("head", 56), AMBER, anchor="lm", a=a)
        text(d, (1200, 520), "not lost", font("head", 44), WHITE, anchor="lm", a=a)
    elif i == 4:
        s0, s1 = seg(ss, D, 4)
        a = win_alpha(t, s0, s1)
        plane_side(d, 520, 560, 260, MUTED, a)
        plane_side(d, 1400, 560, 260, WHITE, a)
        u = ease((t - s0 - 0.6) / 2.0)
        x = lerp(560, 1360, u); y = 520 - math.sin(u * math.pi) * 300
        suitcase(d, x, y, 70, 92, BLUE, a=a, tag=False)
        cx, cy = 960, 860
        d.ellipse((cx - 60, cy - 60, cx + 60, cy + 60), outline=fade(AMBER, a), width=8)
        ang = -math.pi / 2 + (t - s0) * 2.5
        d.line((cx, cy, cx + 44 * math.cos(ang), cy + 44 * math.sin(ang)), fill=fade(AMBER, a), width=7)
        text(d, (960, 180), "Connections are the riskiest moment", font("head", 54), WHITE, a=a)
    else:
        s0, s1 = seg(ss, D, 5)
        a = win_alpha(t, s0, s1)
        for k in range(30):
            r, c = divmod(k, 10)
            x, y = 520 + c * 95, 300 + r * 130
            g = clamp((t - s0 - 1.2 - k * 0.05) / 0.3)
            col = tuple(int(lerp(BLUE[j], LINE[j], g)) for j in range(3))
            rrect(d, (x - 34, y - 40, x + 34, y + 30), 10, fill=fade(col, a))
            rrect(d, (x - 40, y + 20, x + 40, y + 42), 8, fill=fade(col, a))
        suitcase(d, 1560, 420, 120, 160, RED, a=a)
        text(d, (960, 800), "1 mishandled bag  ≈  profit from 30+ seats", font("head", 54), WHITE, a=a)

# ---------------------------------------------------------------- 9 TIPS
def tips(d, t, D, ss):
    a = win_alpha(t, 0, D, fout=0.5)
    text(d, (960, 170), "3 THINGS YOU CAN DO", font("head", 70), AMBER, a=a * clamp((t - ss[0]) / 0.4))
    items = ["Peel off old tags and stickers", "Name and number inside the bag", "Keep your bag tag receipt"]
    for k, s in enumerate(items):
        b = a * eout((t - ss[k + 1]) / 0.5) if t >= ss[k + 1] else 0
        y = 360 + k * 210
        x = lerp(1960, 260, b) if b > 0 else 2000
        rrect(d, (x, y - 80, x + 1400, y + 80), 30, fill=fade(PANEL, b))
        d.ellipse((x + 40, y - 50, x + 140, y + 50), fill=fade(AMBER, b, PANEL))
        text(d, (x + 90, y), str(k + 1), font("head", 56), BG, a=b, bg=fade(AMBER, b, PANEL))
        text(d, (x + 190, y), s, font("head", 56), WHITE, anchor="lm", a=b, bg=PANEL)

# ---------------------------------------------------------------- 10 OUTRO
def outro(d, t, D, ss):
    i = cur(ss, t)
    if i <= 1:
        a = win_alpha(t, 0, ss[2])
        conveyor(d, 0, 1920, 640, t, a=a)
        x = lerp(200, 1750, ease((t - 0.3) / (ss[2] - 0.8)))
        suitcase(d, x, 520, 150, 200, BLUE, a=a)
        for k in range(9):
            sw = math.sin(t * 6 + k) * 6 * clamp(1 - abs(x - 1000) / 200)
            d.polygon([(920 + k * 18, 300), (936 + k * 18, 300), (936 + k * 18 + sw, 640), (920 + k * 18 + sw, 640)], fill=fade((40, 46, 58), a))
        rrect(d, (900, 270, 1100, 305), 6, fill=fade(PANEL, a))
        if i == 1:
            words = ["SCANNED", "SCREENED", "STEERED", "TRACKED"]
            for k, w in enumerate(words):
                b = a * clamp((t - ss[1] - 0.3 - k * 0.55) / 0.3)
                text(d, (330 + k * 420, 860), w, font("head", 64), AMBER, a=b)
    elif i == 2:
        s0, s1 = seg(ss, D, 2)
        a = win_alpha(t, s0, s1)
        text(d, (960, 250), "NEXT WEEK", font("head", 50), AMBER, a=a)
        rrect(d, (620, 380, 1000, 620), 24, fill=fade(BLUE, a))
        rrect(d, (660, 430, 740, 490), 8, fill=fade(AMBER, a))
        rrect(d, (1100, 340, 1300, 680), 24, fill=fade(PANEL, a), outline=fade(MUTED, a), width=4)
        for k in range(4):
            r = ((t * 160 + k * 50) % 200)
            d.arc((1060 - r, 500 - r, 1060 + r, 500 + r), 160, 200, fill=fade(TEAL, a * (1 - r / 200)), width=5)
        text(d, (960, 800), "The 2 seconds after you tap your card", font("head", 58), WHITE, a=a)
    else:
        s0, s1 = seg(ss, D, 3)
        a = win_alpha(t, s0, s1 + 0.3, fout=0.8)
        logo(d, 960, 420, 1.0, a, t)
        pill(d, 960, 680, "SUBSCRIBE", font("head", 56), WHITE, RED, a=a * clamp((t - s0 - 0.4) / 0.4))

SCENE_FUNCS = {"hook": hook, "tag": tag, "maze": maze, "security": security, "sorting": sorting,
               "loading": loading, "tracking": tracking, "wrong": wrong, "tips": tips, "outro": outro}
~~~~

### File: examples/ep1-airport-bags/thumb.py
~~~~
import sys; import os; sys.path.insert(0, os.path.join(os.path.dirname(os.path.abspath(__file__)), '..', '..', 'scripts'))
from gfx import *
from PIL import Image, ImageDraw
S=2
img=Image.new('RGB',(1280*S,720*S),BG); d=ImageDraw.Draw(img)
# glow panel
for r in range(10,0,-1):
    c=fade((30,50,90),r/10)
    d.ellipse((1500-r*90, 760-r*70, 1500+r*90, 760+r*70), fill=fade((22,36,64),1-r/12))
conveyor(d,-20,2600,1180,0.2,h=60)
suitcase(d,1150,880,380,500,BLUE,tag=True)
for k in range(9):
    d.polygon([(1600+k*44,330),(1638+k*44,330),(1638+k*44,1180),(1600+k*44,1180)],fill=(40,46,58))
rrect(d,(1560,280,2040,345),10,fill=PANEL)
# arrow
d.line((1380,880,1540,880),fill=AMBER,width=26)
d.polygon([(1540,830),(1600,880),(1540,930)],fill=AMBER)
f=font('head',190)
d.text((80,170),"WHERE'D",font=f,fill=WHITE,anchor="lm")
d.text((80,380),"IT GO?",font=font('head',230),fill=AMBER,anchor="lm")
d.text((90,1360),"HOW IT RUNS",font=font('head',60),fill=MUTED,anchor="lm")
img.resize((1280,720),Image.LANCZOS).save(os.path.join(os.path.dirname(os.path.abspath(__file__)),'out','thumbnail.jpg'),quality=92)
~~~~

### File: examples/ep1-airport-bags/shorts.json
~~~~
[
 {"name": "licence-plate", "scene": "tag", "first": 0, "last": 5,
  "hook": "Your suitcase has a licence plate, and you've probably never noticed it.", "onscreen": "YOUR BAG HAS A PLATE"},
 {"name": "four-scans", "scene": "tracking", "first": 1, "last": 6,
  "hook": "You can find out where your bag went missing, because of four scans you never see.", "onscreen": "4 HIDDEN SCANS"},
 {"name": "not-lost", "scene": "wrong", "first": 1, "last": 5,
  "hook": "If your bag doesn't come out on the carousel, it's probably not lost. Here's why.", "onscreen": "NOT LOST. DELAYED."}
]
~~~~

### File: examples/ep1-airport-bags/upload-details.txt
~~~~
TITLE
The 10-Digit Number That Keeps Your Bag From Getting Lost

DESCRIPTION
What happens to your luggage after check-in? Here's how airport baggage handling works, and how airlines track your bag from the counter to the carousel.

Your suitcase slides behind a rubber curtain and disappears. Next: the 10-digit "licence plate" on your tag, kilometres of hidden conveyors, explosive detection scanners, railway-style sorting, and the four checkpoints that let airlines track every bag.

Chapters
0:00 Where does your bag go?
0:23 Your bag's licence plate
0:54 Inside the baggage hall
1:24 The security scan
1:47 How bags get steered
2:14 Loading the plane
2:34 Four scans and RFID
3:14 When bags go missing
3:44 3 things you can do
4:01 What's next

Next week: what happens in the 2 seconds after you tap your card.

#airport #luggage #howitworks

TAGS
baggage handling, baggage handling system, luggage tracking, bag tag, IATA 753, RFID bag tag, checked luggage, checked baggage, lost luggage, delayed baggage

TARGET SEARCHES (title + first two lines cover these)
1. how does airport baggage handling work
2. what happens to luggage after check-in
3. how do airlines track your bag

SETTINGS
Audience: Not made for kids
Captions: upload the .srt file (English)
Category: Education
Visibility: scheduled (see weekly plan)

SHORTS (post one every two days after the long video)
1. short_1_licence-plate.mp4
   Title: Your Suitcase Has a 10-Digit Licence Plate #shorts
   Description: Full video: The 10-Digit Number That Keeps Your Bag From Getting Lost (How It Runs).
2. short_2_four-scans.mp4
   Title: The 4 Scans That Track Your Bag #shorts
   Description: Full video on How It Runs.
3. short_3_not-lost.mp4
   Title: Your Bag Probably Isn't Lost. Here's Why #shorts
   Description: Full video on How It Runs.
~~~~
