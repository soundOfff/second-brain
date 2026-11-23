---
id: 2026-11-23-select-styling-specimens
title: "Select Styling Specimens"
type: article
url: https://simonwillison.net/2026/Nov/22/select-styling/
author: Simon Willison
captured: 2026-11-23
via: simon-willison
tags: [blog, llm]
---

# Simon Willison’s Weblog

Newsletter

Sponsored by: WorkOS — Auth.md: signup built for agents. See how it works

22nd November 2026

Tool Select Styling Specimens

I got frustrated at how HTML <select> boxes default to looking different in different browsers, and are (I think) quite ugly in Chrome:

So I had Claude Fable 5.2 build me this page showing all of the ways they can be styled:

Build an HTML page that shows all of the ways a select box can be styled, I plan to take screenshots in every desktop and mobile browser

After some experimentation I've decided my favorite CSS for select boxes is this:

select { appearance: none; color: #1f2933; padding: 0.5em 2.25em 0.5em 0.75em; border: 1px solid #c4cbd3; border-radius: 6px; background: #fff url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 12 8'%3E%3Cpath d='M1 1.5l5 5 5-5' fill='none' stroke='%23667085' stroke-width='1.5'/%3E%3C/svg%3E") no-repeat right 0.75em center / 0.75em; }

Here's what that looks like in the three browsers:

Posted 22nd November 2026 at 7:45 pm

## Recent articles

- Running the full server-side Datasette Python app in the browser with service workers and Pyodide - 17th November 2026

- Locating the source of a mysterious beep with Claude - 9th November 2026

- Hide your slop PR descriptions behind <details><summary> - 9th November 2026

- Qwen 3.8 27B on my laptop can interpret model weights, too - 3rd November 2026

This is a beat by Simon Willison, posted on 22nd November 2026.

css 243   html 102   tools 84

### Monthly briefing

Sponsor me for $10/month and get a curated email digest of the month's most important LLM developments.

Pay me to send you less!

Sponsor & subscribe

- Disclosures

- Colophon

- ©

- 2002

- 2003

- 2004

- 2005

- 2006

- 2007

- 2008

- 2009

- 2010

- 2011

- 2012

- 2013

- 2014

- 2015

- 2016

- 2017

- 2018

- 2019

- 2020

- 2021

- 2022

- 2023

- 2024

- 2025

- 2026
