---
layout: single
title: "I Keep My Accounts by Sending Screenshots to a Chat: GnuCash, PostgreSQL and Claude"
date: "2026-12-29 16:56:00 +0700"
categories: ["notes"]
tags: ["gnucash","postgresql","claude","mcp","self-hosted","personal finance"]
published: true
toc: true
toc_label: "Jump to section"
description: "How I add expenses to GnuCash by sending a receipt or a screenshot to Claude. The check-then-save rule, the limits I put in the database, what it caught, and what it got wrong."
excerpt: "How I add expenses to GnuCash by sending a receipt or a screenshot to Claude. The check-then-save rule, the limits I put in the database, what it caught, and what it got wrong."
author: "Archiles"
---

**TL;DR:** My accounts are in GnuCash, on my own server. I now add many small expenses by sending a photo or a screenshot to Claude in a chat. It reads the amount, finds how I recorded the same thing last time, and shows me the entry. Nothing is saved until I say yes. The AI is the easy part. The rules around it are what make it safe enough to use on a real book.

---

In [an earlier note](/notes/2026/08/04/from-receipt-to-ledger-building-ledgerize-on-infrastructure-i-already-had.html) I wrote about a phone app that scans receipts into GnuCash. I still have it. But a lot of my spending has no receipt to scan. It's a toll gate, a QR payment, or a transfer between two banks. For those, a chat turned out to be simpler.

## What it looks like

I pay for lunch by QR code. The bank app shows a success screen. I take a screenshot, send it to the chat, and type one word: "Lunch".

A few seconds later I get something like this (the numbers here are made up):

| | |
|---|---|
| Date | Today |
| Description | Lunch at work |
| Amount | Rp 30.000, to Dining out |
| Paid with | Bank account, from Rp 500.000 to Rp 470.000 |

I answer "yes", and it's in the book.

For a toll I don't even send a picture. I type "toll 11k". It looks at my last tolls, sees which road costs that much and which card I use, and fills in the rest.

That's the part I like most. I don't pick an account from a list of four hundred. It looks at what I did last time and does the same.

## How it's put together

There are three pieces.

1. **GnuCash with a PostgreSQL database.** GnuCash can keep its book in a database instead of a file. Mine is on a small server that can only be reached through my own VPN.
2. **Claude Code on the same server.** I talk to it from my phone.
3. **A small program between the two.** It gives Claude a short list of things it can do: show an account, search, check an entry, save an entry. This kind of connection is called MCP, and it's a normal way to give an AI tools of your own.

The program has its own login to the database, with very few rights. More on that below.

## The rule that matters: check first, then save

Every change has two steps, and they are two separate tools.

**Check** does everything a real save would do, and then undoes it. In a database that's simple. You start a transaction, run the save, look at the result, and roll it back:

```sql
BEGIN;
SELECT record_entry(...);  -- the same function the real save uses
ROLLBACK;                  -- nothing is kept
```

So what I see is not the AI's description of what it plans to do. It's what the database really did a moment ago, before it was undone. If the entry doesn't balance, or the account doesn't exist, the check fails and I see that too.

**Save** runs the same thing and keeps it. Claude Code can be told to stop and ask before it uses a certain tool, every time:

```json
{
  "permissions": {
    "ask": ["mcp__gnucash__gnucash_add_entry"]
  }
}
```

## The limits are in the database, not in the instructions

You can tell an AI "never delete anything". I'd rather it couldn't.

- Its database login can read everything, but it can't write to any table.
- To write, it has to call a few functions I allowed. Each one checks the entry itself: it has to balance, and the account has to be a real one.
- Everything it changes or deletes is copied to a log first, so I can put it back.
- It refuses to save while GnuCash is open on my laptop.

This protects the book from mistakes. It isn't a locked door. An AI that can also run commands on the same machine could go around the tool, so if you want a real wall, keep the database on a machine the AI can't log in to.

The rule about GnuCash being open is important. GnuCash loads the book when it opens and doesn't expect anyone else to change it. The people who make GnuCash [advise against changing its data from outside the program](https://lists.gnucash.org/pipermail/gnucash-user/2020-July/092119.html), and they have good reasons. I do it anyway. Each new function is tested on a copy of the book first, and I take a full backup before it goes in. **If you aren't ready to do that, let the AI read your book and don't let it write.** Reading alone is already useful.

## What it caught

**A toll with the wrong amount.** My toll card and the book didn't agree. The chat compared the bank's list with the book, line by line. One toll was in the book as 17.500 instead of 17.000, and a parking fee of 5.000 was missing.

**Interest I never wrote down.** When I emptied an old savings account, the app showed Rp 1.714 more than the book. I sent screenshots and the monthly statements. It was four months of interest, and it added up to the last rupiah.

**A possible double.** I sent a toll of 11.000 one day after another toll for the same amount. Before saving, it asked me if this was a new one. It was. But I want it to ask.

None of these are big. That's the point. Small gaps are the ones I used to give up on and call "adjustment". My book has a whole row of entries called "Adjustment - Males Catet Daily Interest". That's Indonesian for "too lazy to write down the daily interest".

## What it got wrong

**It told me it couldn't do something it could.** I had just added a new tool for editing entries. The chat that was already open said it had no way to edit. It was right about itself: it reads its list of tools once, when it starts. After a change to the tool, the chat needs a restart.

**It guesses, and the guess can be wrong.** A bowl of noodles at four in the afternoon became "Snack". It told me it was a guess and asked. That's fine for a name. For an amount or a date, I look every time. When I tested the receipt scanner, the AI once read a date on a receipt two years off.

**An order is not a purchase.** For shares, a price on the screen is only what I offered to pay. So the tool for shares takes its numbers from the broker's trade confirmation, and it refuses the entry if the price, the fee and the total don't agree. I tested it by rebuilding three old trades on a copy of the book. The first new purchase I saved with it has the same lines as one I had typed by hand.

## What leaves my server

The book stays on my server. The chat does not.

Every screenshot I send, and every line Claude reads to answer me, goes to Anthropic, the company behind Claude. That includes shop names, amounts and balances. I decided I'm fine with that for my own household book. I wouldn't do it with a client's.

If you're not fine with it, this setup is not for you, and no setting changes that.

## Should you build this?

If you don't use GnuCash yet, no. Start with the book. The chat only works well because there are years of my own entries for it to look at.

If you do, start small:

1. Move a **copy** of your book to a database.
2. Let the AI read it, and nothing else. Ask it what you spent on food last month, and compare the answer with GnuCash's own report.
3. Add check and save only when you trust the reading.
4. Test each new function on the copy before you use it on the real book.

I still open GnuCash on the laptop. It's still the real program, and it's where I look when something seems off. The chat only does the part I was too lazy to do.
