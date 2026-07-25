<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&height=230&color=0:2DD4BF,30:22D3EE,65:8B5CF6,100:EC4899&text=PULSE&fontColor=ffffff&fontSize=70&fontAlignY=38&desc=Zero-token%20monitor%20for%20Claude%20Code%20usage%20and%20limits&descAlignY=60&descSize=17&animation=fadeIn" alt="header"/>

<img src="https://skillicons.dev/icons?i=nextjs,ts,react,tailwind,python,docker&theme=dark" alt="stack"/>

<br/>

<img src="https://img.shields.io/badge/Telegram_Mini_App-0D1117?style=for-the-badge&logo=telegram&logoColor=22D3EE" alt="mini app"/>
<img src="https://img.shields.io/badge/PWA-0D1117?style=for-the-badge&logo=pwa&logoColor=8B5CF6" alt="pwa"/>
<img src="https://img.shields.io/badge/self--hosted-0D1117?style=for-the-badge&logo=linux&logoColor=EC4899" alt="self hosted"/>

</div>

<img width="100%" src="https://capsule-render.vercel.app/api?type=rect&color=0:2DD4BF,30:22D3EE,65:8B5CF6,100:EC4899&height=3&section=header" alt="divider"/>

## ⟡ &nbsp;Overview

A self-hosted dashboard and Telegram bot that show how much of your Claude Code usage and
limits you have burned through — and do it **without spending a single extra token**.

That constraint is the whole design. Claude Code already writes every message's token
`usage` into local JSONL transcripts. PULSE only **reads those files**. It never calls an
LLM or the Anthropic API, so monitoring is completely passive and cannot itself increase
the usage it is measuring. There are deliberately **no** AI-generated summaries anywhere —
that is the one feature that would cost tokens.

## ⟡ &nbsp;What it does

- **`◈` Passive collection** — parses local Claude Code transcripts; zero API calls, zero added cost.
- **`◈` Live usage dashboard** — tokens, sessions and limit consumption in a terminal-tech UI.
- **`◈` Telegram Mini App + PWA** — the same dashboard on the phone, installable, no app store.
- **`◈` Limit alerts** — a Telegram bot warns you before you hit a limit, with thresholds you manage yourself.
- **`◈` Self-hosted** — your transcripts never leave your machine or your server.

## ⟡ &nbsp;Architecture

| Component | Role |
|:--|:--|
| `collector` | Reads and parses local JSONL transcripts, extracts token usage |
| `server` | Aggregation API over the collected usage data |
| `web` | Terminal-tech dashboard — Telegram Mini App and installable PWA |
| `dashboard` | Usage, session and limit views |
| `infra` | Deployment configuration for self-hosting |

## ⟡ &nbsp;Stack

`Next.js` · `TypeScript` · `React` · `Tailwind` · `Python` · `Telegram Bot API` ·
`Telegram Mini Apps` · `PWA` · `Docker`

<img width="100%" src="https://capsule-render.vercel.app/api?type=rect&color=0:EC4899,35:8B5CF6,70:22D3EE,100:2DD4BF&height=3&section=header" alt="divider"/>

<div align="center">

> **`🔒` Source code is private.**
> This repository is a showcase card — it describes the project, not its implementation.
> Happy to give a full code walkthrough on request.

<a href="mailto:tovichxbox@gmail.com">
  <img src="https://img.shields.io/badge/Contact-0D1117?style=for-the-badge&logo=gmail&logoColor=EC4899" alt="contact"/>
</a>
<a href="https://github.com/T0vich">
  <img src="https://img.shields.io/badge/More_work-0D1117?style=for-the-badge&logo=github&logoColor=8B5CF6" alt="more work"/>
</a>

</div>

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&height=140&color=0:EC4899,35:8B5CF6,70:22D3EE,100:2DD4BF&section=footer&reversal=true" alt="footer"/>
