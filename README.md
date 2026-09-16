# AI-Assisted CV Generation System

An AI-powered CV/resume builder built on the MERN stack. It guides users through a step-by-step form flow — personal info, education, experience, skills, and summary — with AI-assisted content suggestions at each stage, then exports a polished, ATS-friendly CV as a PDF.

**Live app:** [atsfriendlycvbuilder.com](https://atsfriendlycvbuilder.com)

## License

This project is closed-source and proprietary. The code is public for viewing only — no copying, modification, or reuse is permitted. See [`LICENSE`](./LICENSE) for full terms.

## Overview

The builder walks users through each section of a CV one step at a time. At every stage, AI suggestions (OpenAI) help generate stronger summaries, skills, and experience descriptions, with sensible limits on how many AI requests a user can make per section. Finished CVs are rendered to PDF entirely client-side.

Access to download the finished CV is unlocked through a small one-time payment — PayHere for users in Sri Lanka, PayPal for international users — with the correct gateway chosen automatically based on the user's location.

## Features

- Guided, multi-step CV builder
- AI-assisted suggestions for summaries, skills, and experience content
- Client-side PDF export
- Dual payment gateways (PayHere for LKR, PayPal for USD) with automatic routing
- Basic SEO setup (per-page metadata, sitemap)

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React, Vite, React Router |
| Backend | Node.js, Express, Mongoose |
| Database | MongoDB |
| AI | OpenAI, Google Gemini |
| PDF Export | html2pdf.js, html2canvas |
| Payments | PayHere (LKR), PayPal (USD) |
| SEO | react-helmet-async |
| Testing | Playwright |
| Hosting | Hostinger |



## Author

**Thanula Rajapaksha**
