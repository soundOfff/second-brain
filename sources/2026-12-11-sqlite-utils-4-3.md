---
id: 2026-12-11-sqlite-utils-4-3
title: "sqlite-utils 4.3"
type: article
url: https://simonwillison.net/2026/Dec/10/sqlite-utils/
author: Simon Willison
captured: 2026-12-11
via: simon-willison
tags: [blog, llm]
---

# Simon Willison’s Weblog

Newsletter

Sponsored by: Oracle — Give your AI a second brain every tool can share via MCP. Build yours

10th December 2026

Release sqlite-utils 4.3 — Python CLI utility and library for manipulating SQLite databases

As is increasingly the case this month, recording an advent calendar video about migrations in sqlite-utils inspired me to add a new feature: you can now create and update migration files using the CLI. Here's an example:

sqlite-utils create-table creatures.db \ creatures id integer name text --pk id -R sqlite-utils add-column creatures.db \ creatures weight float --record

-R is short for --record - in both cases it means that instead of applying the specified change to the database that change should instead be written to a migrations.py file.

Having constructed that file, you can apply those migrations to a database like this:

sqlite-utils migrate creatures.db

Posted 10th December 2026 at 11:17 pm

## Recent articles

- dbshare.town publishes SQLite databases via AT Protocol and Bluesky - 9th December 2026

- A web app for running live transcription through Cohere Transcribe 2 - 7th December 2026

- Lenny's Podcast: Coding is solved—now what do we do? - 29th November 2026

- Code-driven AI illustrations are more useful than images from dedicated image models - 28th November 2026

This is a beat by Simon Willison, posted on 10th December 2026.

schema-migrations 28   sqlite 890   sqlite-utils 240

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
