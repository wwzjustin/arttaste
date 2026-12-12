# ArtTaste for Claude

ArtTaste lets Claude answer questions from your own art and concert journals. Ask "Have I seen any Monet?", "Which Beethoven piano sonatas have I heard live?" or "What does my taste look like this year?", and Claude replies from the records you saved in [ArtStory](https://artstory.app) and [Music Journals](https://music.artstory.app), with links back to each one.

You can also paste or describe a concert programme and ask Claude to save it. It arrives in Music Journals as a draft, and nothing enters your journal until you confirm it there.

## What this plugin contains

- `.mcp.json` connects Claude to the ArtTaste server at `https://artstory.app/mcp`. You sign in and choose which journals to link the first time Claude uses it.
- `skills/arttaste/SKILL.md` tells Claude how to use the tools well: search before concluding, cite record links, and never invent concert details.

The plugin runs no local code and stores nothing on your computer.

## What is sent where

- **To ArtTaste** (artstory.app): your search questions and, when you ask to save concerts, the concert details and programme text Claude read for you. Claude cannot send photos or files.
- **Back to Claude**: matching records from your journals (titles, artists, dates, venues, performers and works) and counts built from them. Private Music Journals notes are never returned.
- ArtStory access is read-only. Music Journals receives drafts only.

Privacy: [ArtStory privacy policy](https://artstory.app/privacy) · [Music Journals privacy policy](https://music.artstory.app/privacy) · [Terms](https://artstory.app/terms)

## Setup guide

Step-by-step connection, example questions and how to disconnect: [artstory.app/arttaste](https://artstory.app/arttaste).

## Requirements

An ArtStory or Music Journals account (or both). Free accounts read their 30 most recent records in detail; all-time totals are always included.

## Support

[artstory.app/support](https://artstory.app/support) · hello@artstory.app
