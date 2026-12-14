<div align="center">

# Kean Caballero

**BSIT Student · Full-Stack Developer · Embedded Systems**

I build web apps and ESP32 devices, from the database to the hardware.

**Open to OJT / internship opportunities**

<a href="mailto:keancaballero147@gmail.com"><img src="https://img.shields.io/badge/Email-keancaballero147%40gmail.com-0F172A?style=flat-square&logo=gmail&logoColor=white" alt="Email" /></a>
<a href="https://www.linkedin.com/in/kean-caballero-461548456/"><img src="https://img.shields.io/badge/LinkedIn-Kean_Caballero-0F172A?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<a href="https://www.facebook.com/Kaarma.144/"><img src="https://img.shields.io/badge/Facebook-Kean_Caballero-0F172A?style=flat-square&logo=facebook&logoColor=white" alt="Facebook" /></a>

</div>

---

## About

I'm a Bachelor of Science in Information Technology student. On my capstone, RecoverEase, I was lead programmer and system analyst: we built a healthcare recovery platform with separate workflows for patients, doctors, and administrators, plus a super admin role that I manage.

Most of my work is full-stack web development with React, TypeScript, and Supabase, including PICKLE, an offline-first pickleball app I built for my group of friends. Outside the browser, I also program the ESP32: our school project Mindy is a voice-driven companion device built on one.

**How I work:** understand the problem → implement → review → debug → test → improve.
I use AI assistants like ChatGPT and Claude to learn and explore approaches, and I review and test everything I ship.

---

## Featured Projects

### RecoverEase: post-treatment care management

<img src="./assets/recoverease-landing.jpg" width="100%" alt="RecoverEase landing page" />

A capstone platform that connects patients, doctors, and administrators through structured recovery workflows: treatment plans, progress monitoring, medication tracking, appointments, reminders, and AI-assisted recovery guidance.

**Role:** Lead programmer & system analyst · super admin
**Stack:** React · TypeScript · Supabase · PostgreSQL · Gemini · Vercel

[Live app](https://recoverease-web.vercel.app) · [Source code](https://github.com/recovereasedev/RecoverEase)

### PICKLE: pickleball companion app

<img src="./assets/pickle-homepage.jpg" width="100%" alt="PICKLE landing page" />

A mobile-first PWA for my pickleball group: live side-out scoring, shared court sessions with a waiting line, rankings, rivalries, and tournaments.

- **Pickle Roulette:** pick who's here, spin random or balanced teams across multiple courts, and rotate players automatically
- **Live scoring:** anyone in the group can watch a match update in real time, with an optional voice score caller
- **PickleRank:** a custom rating system with stats, rating charts, head-to-head records, and best duos
- **Tournaments:** round robin, single elimination, or pools into a bracket, with auto-pairing, seeding, and court calling
- **Works offline:** changes made without signal are saved on the phone and sync when it's back, plus push alerts for your turn

**Stack:** React 19 · TypeScript · Vite · Tailwind CSS · Supabase (Postgres, Auth, Edge Functions) · Dexie (IndexedDB) · PWA · Vitest · Playwright

[Live app](https://pickle-hq.vercel.app) · [Source code](https://github.com/KeanCaballero/pickle)

---

## Hardware Project

### Mindy: AI emotional wellness companion (ESP32-S3)

An animated desktop companion that talks with you by voice, runs mood check-ins, offers motivational support, and guides breathing exercises on its own screen.

```mermaid
flowchart LR
    A[INMP441 mic] --> B[ESP32-S3]
    B -->|Wi-Fi + MQTT| C[Cloud AI<br/>speech · chat · TTS]
    C -->|MQTT| B
    B --> D[MAX98357A amp + speaker]
    B --> E[ST7789 TFT<br/>animated face]
```

| Component | Purpose |
|:--|:--|
| ESP32-S3 N16R8 (16 MB flash, 8 MB PSRAM) | Main microcontroller |
| INMP441 I2S microphone | Captures the user's voice |
| MAX98357A I2S amplifier + speaker | Plays Mindy's spoken responses |
| 2.4" ST7789 TFT (320×240) | Animated face, mood expressions, breathing guides |
| Wi-Fi + MQTT | Talks to cloud AI services for speech, conversation, and text-to-speech |

**Role:** Programmer on a school team project
**Stack:** ESP32-S3 · ESP-IDF · C++ · I2S audio · MQTT · Cloud AI APIs

Built on a fork of the open-source [XiaoZhi ESP32](https://github.com/78/xiaozhi-esp32) AI chatbot firmware.

<!-- TODO: add a photo of the device to ./assets/mindy.jpg when you have one. -->
[Firmware (fork of XiaoZhi ESP32)](https://github.com/KeanCaballero/xiaozhi-esp32)

---

## More Projects

<table>
<tr>
<td width="50%" valign="top">

**CampusWear**: university uniform ordering (MVP)

<img src="./assets/campuswear-homepage.jpg" width="100%" alt="CampusWear homepage" />

Size-level inventory, pickup orders, QR pickup verification, and a vendor dashboard.

`React` `TypeScript` `Tailwind` `Supabase`

[Live](https://campuswear.vercel.app) · [Code](https://github.com/KeanCaballero/CampusWear)

</td>
<td width="50%" valign="top">

**SaveWise**: personal finance (prototype)

<img src="./assets/savewise-homepage.jpg" width="100%" alt="SaveWise homepage" />

Transactions, budgets, savings goals, bills, loans, and subscriptions, with a demo mode. *Prototype only: access controls still need hardening.*

`React` `JavaScript` `Tailwind` `Supabase`

[Live](https://save-wise-rho.vercel.app) · [Code](https://github.com/KeanCaballero/SaveWise)

</td>
</tr>
</table>

| Project | What it is | Stack | Links |
|:--|:--|:--|:--|
| **Node MySQL API** | REST API with registration, email verification, JWT + refresh tokens, password reset, and Swagger docs | Node.js · TypeScript · Express · MySQL · Sequelize | [Docs](https://ipt-2026-backend.vercel.app/api-docs) · [Code](https://github.com/KeanCaballero/node-mysql-api) |

---

## Tech Stack

<img src="https://skillicons.dev/icons?i=react,typescript,javascript,html,css,tailwind,vite,nodejs,express,php,mysql,postgres,supabase,git,github,vercel,arduino,cpp&perline=9" alt="React, TypeScript, JavaScript, HTML, CSS, Tailwind, Vite, Node.js, Express, PHP, MySQL, PostgreSQL, Supabase, Git, GitHub, Vercel, Arduino, C++" />

---

<div align="center">

<sub>Looking for an OJT / intern? <a href="mailto:keancaballero147@gmail.com">Email me</a> or message me on <a href="https://www.linkedin.com/in/kean-caballero-461548456/">LinkedIn</a>.</sub>

</div>
