+++
title = "Side projects by Szabolcs Fazekas"
description = "What I build on the side: a Linux distro finder, a native macOS mail client, free printable coloring pages and a Hungarian phrasebook."
template = "projects.html"

[extra]
# Used for the ItemList JSON-LD in templates/projects.html. Keep in sync with the sections below.
projects = [
    { name = "linuxdownload.org", url = "https://linuxdownload.org/", type = "WebSite", description = "Compare Linux distros side by side and download each ISO from its official source, with SHA-256 checksums." },
    { name = "whæsper", url = "https://whaesper.app/", type = "CreativeWork", description = "A native macOS mail client written in Swift and SwiftUI. In active development, not yet released." },
    { name = "Coloring Page Pal", url = "https://coloringpagepal.com/", type = "WebSite", description = "Free printable coloring pages with bold line art, as PDFs for US Letter and A4." },
    { name = "Hungarian Phrasebook", url = "https://hungarianphrasebook.com/", type = "WebSite", description = "Practical Hungarian for English speakers, one phrase per page with pronunciation, audio, examples and a quiz." },
]
+++

Things I build in the evenings and on weekends. All small, all made by one person, all works in progress.

## linuxdownload.org

[linuxdownload.org](https://linuxdownload.org) helps you pick a Linux distro and download it from the official source. You can compare distros side by side, answer four questions to get a suggestion, look up the Linux alternative to a Windows app, and grab the ISO with its SHA-256 checksum.

It's for anyone curious about Linux, and especially for people with a Windows 10 PC that still works fine but can't run Windows 11. There's a [Windows 10 switch guide](https://linuxdownload.org/win10) for exactly that.

I wrote up [how I vibecoded linuxdownload.org](@/blog/linuxdownload-org/index.md) with AI tools, if you're curious about the build.

## whæsper

[whæsper](https://whaesper.app) is a native macOS mail client I'm writing in Swift and SwiftUI. It's keyboard-driven, keeps your mail in a local store so it works offline, and lets you repaint every colour (it even imports iTerm2 themes). Gmail sync works today; IMAP, attachments and filters are still in progress. It also has an MCP server, so coding agents can read mail through a narrow, audited interface.

It's for Mac people who want mail that behaves like a Mac app and can be driven from the keyboard. It isn't released yet: no download, no price, no date.

## Coloring Page Pal

[Coloring Page Pal](https://coloringpagepal.com) has free printable coloring pages with thick, closed outlines and no grey shading, so they actually print well. Every page comes as a PDF for US Letter or A4, or you can print straight from the browser. No sign-up.

It's for parents, teachers and grown-ups who like to color, with a difficulty level on each page, from simple kids' drawings to detailed mandalas. It's brand new, so there are only a few pages so far. The drawings are AI-generated, and I review every one before it goes up.

## Hungarian Phrasebook

[Hungarian Phrasebook](https://hungarianphrasebook.com) teaches practical Hungarian to English speakers, one phrase per page: what it means, an English-friendly pronunciation guide, audio, when to use it, example sentences, the usual mistakes, and a short quiz at the end.

It's for travellers heading to Budapest, people with a Hungarian partner or in-laws, and heritage learners. It's just getting started. Lessons are drafted with AI and I review every one before it's published; the audio is computer-generated speech, not a native speaker recording.
