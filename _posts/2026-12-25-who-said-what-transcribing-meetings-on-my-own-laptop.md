---
layout: single
title: "Who Said What: Transcribing Meetings on My Own Laptop with Whisper and pyannote"
date: "2026-12-25 11:00:00 +0700"
categories: ["notes"]
tags: ["whisper","pyannote","transcription","local ai","meetings","python"]
published: false
toc: true
toc_label: "Jump to section"
description: "How I turn a meeting recording into text with a speaker on every line, using Whisper and pyannote on an ordinary laptop with no graphics card. The two scripts, how long it takes, and the mistakes that cost me the most time."
excerpt: "How I turn a meeting recording into text with a speaker on every line, using Whisper and pyannote on an ordinary laptop with no graphics card. The two scripts, how long it takes, and the mistakes that cost me the most time."
author: "Archiles"
---

**TL;DR:** Whisper writes down what was said. pyannote works out who was speaking when. Put the two together by time and you get a transcript with a speaker on every line, without uploading the recording to a transcription service. It runs on an ordinary laptop with no graphics card. It is slow: a 31-minute meeting took me 47 minutes. The two things that matter most are using the largest Whisper model and telling it which language to expect.

---

In [an earlier note](/notes/2026/10/12/ai-took-the-paperwork-so-i-could-be-in-the-room.html) I wrote that every meeting is recorded and turned into text on my own laptop. This is how it works, and what I have added since: the transcript now says who was speaking.

## Two tools, two different jobs

**Whisper** is a speech-to-text model from OpenAI that anyone can download and run. I use it through `faster-whisper`, a version made to run faster. It gives you the words and the time each line was said. It does not know who said them.

**pyannote** does the opposite. It listens to the same recording and marks which stretches belong to the same voice. It has no idea what was said.

It also doesn't know anybody's name. It gives you `SPEAKER_00` and `SPEAKER_01`. Putting names on them is still your job, and I'll come to that.

## Setting it up

You need Python, `ffmpeg`, and a free Hugging Face account.

```
pip install faster-whisper pyannote.audio "av<19"
```

The `"av<19"` is there because, when I set this up, `faster-whisper` 1.2.1 could not open audio files with version 19 of that library.

pyannote's model is free, but you have to accept its terms first. Sign in to Hugging Face, open the page for `pyannote/speaker-diarization-community-1`, accept the terms, and create a Read token. Then sign in on your computer:

```
hf auth login
```

Last, turn the recording into the format both tools like:

```
ffmpeg -i meeting.m4a -ac 1 -ar 16000 meeting.wav
```

## Step 1: the words

Save this as `transcribe.py`:

```python
import json, sys
from faster_whisper import WhisperModel

audio, language = sys.argv[1], sys.argv[2]        # e.g. meeting.wav id

model = WhisperModel("large-v3", device="cpu", compute_type="int8_float32")
segments, info = model.transcribe(
    audio,
    language=language,                  # say it yourself, don't let it guess
    hotwords="Ana, Budi, UAT, backlog", # names and terms from your own meeting
    vad_filter=True,                    # skips silence, where it invents words
    condition_on_previous_text=False,   # stops it repeating itself in a loop
)
result = [{"start": s.start, "end": s.end, "text": s.text.strip()} for s in segments]
json.dump(result, open("words.json", "w", encoding="utf-8"), ensure_ascii=False)
```

Run it with the language of the meeting, `id` for Indonesian or `en` for English:

```
python transcribe.py meeting.wav id
```

The first run downloads the model, about 3 GB.

## Step 2: the voices

Save this as `speakers.py`:

```python
import os
os.environ["PYANNOTE_METRICS_ENABLED"] = "false"   # must come before the import

import json, sys
from pyannote.audio import Pipeline

pipeline = Pipeline.from_pretrained("pyannote/speaker-diarization-community-1")
found = pipeline(sys.argv[1]).speaker_diarization
turns = [(t.start, t.end, who) for t, _, who in found.itertracks(yield_label=True)]

def speaker_of(line):
    # the voice that overlaps this line the most
    best = max(turns, key=lambda t: min(line["end"], t[1]) - max(line["start"], t[0]))
    return best[2]

for line in json.load(open("words.json", encoding="utf-8")):
    minute, second = divmod(int(line["start"]), 60)
    print(f"[{minute:02d}:{second:02d}] {speaker_of(line)}: {line['text']}")
```

```
python speakers.py meeting.wav
```

You get lines like these (a made-up example):

```
[00:07] SPEAKER_00: Can we move the test to Thursday?
[00:11] SPEAKER_01: Thursday works, but I need the data by Tuesday.
```

The joining is simple. For each line of text, the script picks the voice that overlaps it the most. When two people talk over each other, it will sometimes pick the wrong one.

## What I got wrong, so you don't have to

**I let it guess the language.** Left alone, Whisper decides the language from the first 30 seconds. One of my English meetings was taken for Indonesian, and it didn't come out as nonsense. It came out as a neat Indonesian translation of what people had said in English. That is worse than nonsense, because it looks right. Now I always say which language it is.

**I tried to save time with a smaller model.** On a three-minute test with Indonesian and English mixed together, this is what I got:

| Model | Result |
|---|---|
| `medium` | Names wrong, and some sentences lost their meaning |
| `large-v3-turbo` | Meaning right, names still wrong |
| `large-v3` | Names right |

The smaller model was quicker to run, but then I had to go back and check it clip by clip. The slow one was faster in the end.

**I used the lightest precision setting.** With `int8`, that same three minutes came out as 34 choppy pieces and two mangled names. With `int8_float32` it came out as 20 full sentences with both names right. It took about twice as long. I'd make that trade every time.

**I didn't give it the names.** The `hotwords` line in the script is a short list of the names and terms in your meeting. Without it, project names come out as near-misses. Keep it short, and change it for every meeting. A list left over from another project pulls the new transcript towards the wrong names.

## Putting names on the voices

I don't let any tool guess who a speaker is. My own version of the script also cuts a 12-second sample of each voice. I listen, I say who it is, and only then does a name go into the transcript.

There is one more thing worth trying. The model inside pyannote can turn a voice into a set of numbers, and you can compare two of them across different recordings. A score of 1 means the same voice. In my own test on 11 recordings, the same person scored between 0.77 and 0.95. Two different people mostly stayed at 0.60 or below, but a few short or mixed clips reached 0.68. So it can suggest a name. I would still listen before believing it.

## How long it takes

Both of these ran without a graphics card.

| Machine | Time |
|---|---|
| Laptop, 8-core Ryzen 7 | 47 minutes for a 31-minute meeting, both steps |
| A small server of mine, 2 cores, with the lighter `int8` setting | About 4 hours per hour of audio for the words, and about 3 more for the voices |

Start it, leave the laptop plugged in, and do something else. I only run the second step when I need to know who said what.

## What "local" does and doesn't mean

The recording is not sent to a transcription service. But check two things.

**pyannote sends a usage report unless you turn it off.** It doesn't contain your recording. It does tell them things like the version you run and how long your audio is. The first lines of `speakers.py` switch it off, and they have to come before the import.

**The text is a different matter.** If you paste the transcript into an online AI to write the minutes, the words have left your machine. Decide that on purpose, and check what your company or client allows.

And ask before you record. The tools being private doesn't make the recording all right.

## Is it worth it?

For a short call with two people, probably not. Take notes.

For a long meeting with five people and two languages, yes. When someone asks who agreed to that date, you can find the line, see the speaker, and play back the exact moment. The transcript tells me where to look. **The recording is still the proof.**
