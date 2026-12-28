# CS2 Team Scheduler (Showcase)

A live web application built for a private gaming group to coordinate CS2 sessions, manage availability, and generate team prompts using AI.

> **Note:** Source code is kept in a private repository because the app is connected to a live deployment and contains private group data. This repository serves as a project overview.

## Previews

### 1. Identity Selection & PIN Protection
<img src="preview-auth.png" alt="Identity selection and PIN-protected login" width="320" />

### 2. Availability Scheduling & AI Absence Refiner
![Availability scheduling view](preview-availability.png)

### 3. Team Status Overview & AI Features
![Team status overview](preview-team-status.png)

## What it does
- **PIN-protected profiles:** Anonymous authentication paired with per-user PINs stored separately from public schedule data.
- **Availability scheduling:** Players pick time slots across upcoming days (`Available` / `Unavailable` with optional notes) and see who hasn't responded yet.
- **Visual team states:** Color-coded overview distinguishing full lobbies (`5/5` Full-stack), crisis states (`4/5`), and low-attendance slots.
- **Weekly quote voting:** Users submit and vote on quotes with automatic Monday rollover into the daily quote pool.
- **AI features:** Generates team strategies, roasts inactive players, and refines absence messages via a strict system prompt (no filler text).

## Architecture & Tech Stack
- **Frontend:** React (deployed on Vercel)
- **Database & Auth:** Firebase Firestore + Anonymous Auth
- **Backend Proxy:** Vercel Serverless Function (`/api/gemini`) keeping the Gemini API key server-side via environment variables
- **AI Model:** `gemini-2.5-flash-lite` (Free Tier)

## Key Challenges Solved
- **API & Data Security:** Initially called the AI API directly from the frontend and stored PINs in the main document. After testing showed this was exposed via browser DevTools, I migrated AI calls to a Vercel serverless proxy (`/api/gemini`), moved secrets to environment variables, and separated PINs into a dedicated `private_pins` collection protected by Firestore Security Rules.
- **Cost Optimization:** Switched from a billed Cloud project to a Free Tier key using `gemini-2.5-flash-lite` to keep hosting and AI usage at 0 CZK.
- **UI/UX & Prompting:** Replaced single-line inputs with `<textarea>` for longer AI outputs and added a strict system prompt so the model returns raw, usable text.

## Known Limitations / Planned Improvements
- Profiles are currently pre-configured manually for a closed group of friends.
- Planned: open registration flow, automated notifications (e.g., Discord webhook), and further cleanup of edge cases.
