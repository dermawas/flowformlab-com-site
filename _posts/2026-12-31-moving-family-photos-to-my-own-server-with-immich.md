---
layout: single
title: "Moving Thirteen Years of Family Photos to My Own Server with Immich"
date: "2026-12-31 09:00:00 +0700"
categories: ["notes"]
tags: ["immich","google photos","self-hosted","backup","photos","docker"]
published: true
toc: true
toc_label: "Jump to section"
description: "My phone was full, and the family photos were in five different places. How I moved them to Immich on my own server, how I kept duplicates out, how long face recognition took on a small machine, and what the delete button really does."
excerpt: "My phone was full, and the family photos were in five different places. How I moved them to Immich on my own server, how I kept duplicates out, how long face recognition took on a small machine, and what the delete button really does."
author: "Archiles"
---

**TL;DR:** Immich is a free photo app you run on your own server. It looks and works a lot like Google Photos, with a timeline, albums and face recognition. Installing it took minutes. Getting years of photos into it without duplicates took days. Three things matter most: compare files by their contents and not by their names, let Immich read your photos without being able to change them, and keep a second copy somewhere else.

---

It started with a phone that was 99% full.

I already had [a small server](/notes/2026/06/01/the-accidental-platform-how-one-free-server-grew-into-a-private-infrastructure-hub.html) running other things. So I put Immich on it. Installing it was the quick part, about 15 minutes. I did most of the copying and checking after that with Claude Code.

## Finding out where the photos were

Before copying anything, I listed every place that had family photos in it:

- the phone's camera folder and an album of the kids
- WhatsApp
- Google Photos, from 2011 to 2024
- an old Google Drive folder, also called "Google Photos"
- Dropbox

Many photos were in more than one of these, and that was the real work. Putting everything in one place is easy. Putting it there once is not.

## Getting photos out of Google

You can't copy Google Photos straight to another app any more. Google closed that way in 2025. You have to ask for an export at [Google Takeout](https://takeout.google.com). Google prepares a zip file and tells you when it's ready.

Mine was 27.6 GB, with 6,541 different photos and videos in it.

One thing to know: next to the photos there are small text files, ending in `.json`. They hold the date each photo was taken. Some photos don't have the right date inside the picture itself any more, and without those files a photo from 2015 can show up as taken today. Don't throw them away.

## Keeping duplicates out

A file's name tells you nothing. The same photo can have three names, and two different photos can both be called `IMG_0001.jpg`.

What works is a fingerprint. You run the file's contents through a small calculation (I used MD5) and get a short code. The same contents give the same code, whatever the name is.

This script compares a Takeout zip with a folder of photos you already have, and copies out only the new ones. It doesn't delete anything:

```python
import hashlib, sys, zipfile
from pathlib import Path

library, takeout, new = Path(sys.argv[1]), sys.argv[2], Path(sys.argv[3])
KINDS = {".jpg", ".jpeg", ".png", ".heic", ".gif", ".webp", ".mp4", ".mov", ".3gp"}

def fingerprint(f):
    h = hashlib.md5()
    while chunk := f.read(1024 * 1024):
        h.update(chunk)
    return h.hexdigest()

seen = set()
for p in library.rglob("*"):
    if p.suffix.lower() in KINDS:
        with p.open("rb") as f:
            seen.add(fingerprint(f))

copied = skipped = 0
with zipfile.ZipFile(takeout) as z:
    for name in z.namelist():
        if Path(name).suffix.lower() not in KINDS:
            continue
        with z.open(name) as f:
            mark = fingerprint(f)
        if mark in seen:
            skipped += 1
            continue
        seen.add(mark)
        target = new / f"{mark[:8]}_{Path(name).name}"
        target.parent.mkdir(parents=True, exist_ok=True)
        with z.open(name) as f, target.open("wb") as out:
            while chunk := f.read(1024 * 1024):
                out.write(chunk)
        copied += 1

print(f"{copied} new, {skipped} already there")
```

```
python find_new.py  my-photos  takeout.zip  new-photos
```

It puts a piece of the fingerprint in front of each name, so two different photos with the same name don't overwrite each other. It leaves the dates to you: my own version also reads the `.json` files and puts each date back.

Of the 6,541 in my Google export, only 2,043 were new. I already had the other two thirds.

**What it can't do:** WhatsApp makes photos smaller when it sends them. The small copy and the original look the same to you, but they are different files, so a fingerprint won't match them. Immich has its own duplicates page for that. It compares what the pictures look like, and you choose which one to keep.

## Let Immich look, but not touch

Immich can work in two ways. You can upload photos into it, or you can point it at a folder you already have. It calls the second one an external library.

I use the folder for all the old photos, and I give it to Immich as read only. In the Docker Compose file that's two letters at the end of the line:

```yaml
volumes:
  - /home/me/photos:/mnt/photos:ro
```

It looks like a small detail. It isn't, and the next part shows why.

## What the delete button really does

When your photos are in a read-only folder and you delete one in Immich, **the file is still there.** Immich only takes it out of its own list. The next time it scans the folder, the photo can come back.

There's another side to it. When I emptied the trash, Immich's log was full of errors like this one:

```
EROFS: read-only file system, unlink '/mnt/...'
```

It had tried to delete my original files, and the two letters `ro` stopped it.

Both sides of that are worth knowing. If your folder is read only, deleting in Immich doesn't free any space. If your folder isn't read only, emptying the trash deletes your originals.

What I do now takes three steps. I throw photos away in Immich. A small script then moves those files to a folder that Immich can't see. Much later, when I'm sure, I delete that folder myself.

## Faces, on a small machine

You name a face once, and Immich finds that person in the other photos.

It's also the slow part. My server has 2 processor cores and no graphics card. When I added about 20,000 photos and videos from a second phone in the family, it went like this:

| Step | Time |
|---|---|
| Making previews and finding the faces | About 20 hours |
| Sorting 38,724 faces into people | Less than an hour |
| Search by what's in the picture | Several more hours |

The server was busy the whole time. Two things to know:

- **Pause the jobs you don't need yet.** Immich lets you pause each kind of job. When I paused the picture search and the text reading, the previews went from about 640 an hour to about 1,140.
- **Don't worry when no faces are matched at first.** For most of a day it had found thousands of faces and matched none of them. It only sorts them after all the photos have been looked at.

## A mistake in the checking

I asked Claude Code if any identical files were left in two different folders. Immich keeps a checksum for every photo, so it compared those. It told me the duplicates were nearly all lookalikes, not exact copies.

That was wrong. For photos in an external library, Immich makes that checksum from the file's **path**, not from what's in it. Two identical photos in two folders will always look different.

When the real contents were compared, for one set of 853 groups, 829 of them were exact copies.

If you want to know whether two files are the same, read the files.

## Before you delete anything from the phone

I got my space back, but only at the very end, and in this order:

1. Copy the photos to the server.
2. Compare the fingerprints on the phone with the fingerprints on the server. All of them, not a few.
3. Make a second copy on another machine, and compare that too.
4. Only then delete from the phone.

The phone went from 4.5 GB free to 20 GB free.

**Immich is not a backup.** It shows your photos. If the disk under it dies, they're gone. A copy of mine goes to a second server in another country every day. That's still not perfect, because both servers are with the same company. A copy somewhere else is on my list.

## What you give up

- **You are the support desk.** In November, Immich announced security problems that were fixed in a newer version, and updating was my job.
- **It isn't on the internet.** I keep mine behind my own VPN, so the phone only backs up at home or with the VPN on. That's a choice. It's less convenient, and I prefer it.
- **Some photos shouldn't go in.** I keep passports and ID cards out of it on purpose.

## Is it worth it?

If Google Photos works for you and you don't mind paying for it, stay there. It's easier.

If you already have a server, or you want one place for the photos that is yours, then yes. But don't start with the app. Start by finding out where all your photos are, and which ones you have twice.
