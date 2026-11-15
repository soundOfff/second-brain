---
id: 2026-11-15-datasette-llm-0-1a11
title: "datasette-llm 0.1a11"
type: article
url: https://simonwillison.net/2026/Nov/14/datasette-llm/
author: Simon Willison
captured: 2026-11-15
via: simon-willison
tags: [blog, llm]
---

# Simon Willison’s Weblog

Newsletter

Sponsored by: Dynatrace — Your coding agent can read your code but can’t see how it runs in production. Read the blog to see how Dynatrace MCP closes that gap.

14th November 2026

Release datasette-llm 0.1a11 — LLM integration plugin for other plugins to depend on

datasette-llm is the intermediate plugin for Datasette that supports configuring LLMs for use with other Datasette plugins.

This release adds support for OpenAI-compatible endpoints, so you can configure Datasette to use an LLM hosted anywhere that talks the OpenAI pseudo-standard web protocol.

This means that if you're running local models with LM Studio or Ollama or llama.cpp (which just hit v1.0.0) you can run Datasette via uvx like this:

wget https://datasette.io/content.db uvx --with datasette-agent datasette \ --root --secret 1 \ -s plugins.datasette-llm.default_model '{  "model": "lmstudio-qwen",  "model_name": "qwen/qwen3.8-27b",  "api_base": "http://localhost:1234/v1"  }' content.db

And you'll get a local server running a Datasette Agent instance powered by your local model!

Posted 14th November 2026 at 11:59 pm

## Recent articles

- Locating the source of a mysterious beep with Claude - 9th November 2026

- Hide your slop PR descriptions behind <details><summary> - 9th November 2026

- Qwen 3.8 27B on my laptop can interpret model weights, too - 3rd November 2026

- The U.S. Census Bureau and “Super Intelligence” - 2nd November 2026

This is a beat by Simon Willison, posted on 14th November 2026.

ai 2,323   datasette 1,561   generative-ai 2,061   llms 2,025   llm 652   uv 104   datasette-agent 24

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
