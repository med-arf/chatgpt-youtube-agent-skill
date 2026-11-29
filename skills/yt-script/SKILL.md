---
name: yt-script
description: >-
  Write a YouTube video script from a raw idea - hook options off 21
  formulas, scored, then the full spoken script with the retention beats
  marked. Use whenever the user wants a video script, a hook, an opening
  line, "what should I say", "write my next video", or is about to record
  and does not have the first fifteen seconds yet.
---

# yt-script

One idea into a script somebody finishes.

Two tools live in this folder and both actually run. Use them. Do not eyeball the hook.

```bash
python3 hookscore.py hooks.txt              # rank your hook options
python3 hookscore.py --hook "one line"      # score a single one
```

## Channel context

Before producing channel-specific recommendations, also read `~/.codex/youtube/channel-strategy.md`
if it exists. Apply its content pillars, dated analytics baseline and format strategy. Treat the
figures as historical snapshots and refresh analytics before describing current performance.
If the file is absent, do not assume this particular channel profile applies.

## Before you write

1. Read `~/.codex/youtube/voice.md` if it exists. That is the user's voice profile: how they talk
   on camera, the words they never use, who they are talking to, what they will not claim. If it
   does not exist, ask for **three of their own videos**, read or transcribe them, infer the voice,
   and write the file. A script in the wrong voice is worse than no script, because they have to
   read it out loud.
2. Never invent a number, a result or a source. If a figure would strengthen it and you do not have
   one, ask for it or write the line without it.

## The shape

**The first 15 seconds is the whole job.** It does three things or the video leaks: confirm the
click the title promised, open a question the viewer cannot close, and prove the payoff exists.

1. **Hook.** Write FIVE against [the 21 formulas](hooks.json), run them through `hookscore.py`,
   keep the top two, and show the user both with their scores. Never hand over one hook.
2. **The turn** (0:15-0:45). Say what the video is going to do, in one sentence, and start doing it.
   No channel intro, no "before we get started", no subscribe pitch. Those are the single most
   common cause of the 0:30 cliff.
3. **The body.** One idea per beat. Mark each beat with what is ON SCREEN, not just what is said -
   a talking head with nothing to look at is a podcast.
4. **The payoff.** Deliver the thing the hook promised, explicitly, and say that you are delivering
   it: "that is the prompt, it is in the description".
5. **The close.** One ask. Not three.

## What to hand back

- the two best hooks with their scored panels
- the script, beat by beat, with `[ON SCREEN: ...]` on every beat
- the runtime estimate at 150 words per minute
- one line naming which formula the winning hook used and why it fits this idea

## The gate

Nothing here publishes. This skill writes and you publish. Every output ends in a block the user
copies, and the last line of every run is the question: **ship it, or change it?**

## Audio transcription and transcript review workflow

For recordings containing speech, use **Descript** as the designated transcription service and follow
`templates/transcription-workflow.md`.
- Use the connected Descript transcription tool for the supplied recording; do not claim transcription if the tool cannot access or process it.
- Export timestamps/timecodes and preserve segment alignment whenever Descript supplies them.
- Record the original recording duration when available.
- Correct the transcript while preserving the creator's dialect, meaning and order; show the complete corrected transcript and uncertain words separately.
- Wait for the creator's explicit approval before producing a TTS-ready version.
- After approval, prepare a separate Nika-ready version with selective diacritics, natural punctuation and pauses.
- Preserve source timing: use the original duration and segment timecodes to target a spoken duration close to the source, passage by passage. Do not add or remove wording to force a match. If exact duration cannot be guaranteed, say so.
- Keep the channel's dialect. Nika's Annabi accent is a voice-performance choice, not permission to rewrite the creator's words into Annabi dialect.
- If the user supplies text only, correct it directly; do not invent source timestamps or duration.
