# UpLinkAI Live Dashboard (code sample)

This is **one file** from **UpLinkAI** (https://uplinkai.in), a career-tech and workforce-development platform I built alone from scratch. The full platform (many pages, admin tools, backend rules) is a **private repository**, so this public repo contains only the student dashboard, `dashboard.html`, as a sample of my work.

## About UpLinkAI
UpLinkAI offers live student skill-development sessions, career paths and peer-to-peer support. It has about 10k registered users and around 1k active students. Some students still take paid sessions on it after college. I built it as a solo founder while studying at a tier-3 college.

## What this dashboard does
- **Live leaderboards** (weekly official ranking, all-time points, top streak) that update in real time without a page refresh
- **Daily challenge** with a 60-second timer, speed bonus and streak tracking, plus a weekly "boss" question
- **Puzzle of the day** (multiple choice, typed answer, connect-the-dots matching, hints)
- **Skill badges** with a 10-question test (70% to pass) and a downloadable badge image
- Friends comparison, resume builder (print to PDF), activity ticker, announcement banner
- Installable PWA and push notifications

## How the real-time part works
The page uses Firebase Authentication and Cloud Firestore. Leaderboards, notifications, the activity ticker and the "solved today" counter use Firestore `onSnapshot` listeners, so Firestore pushes changes to every open dashboard. Branch and year filters are applied on the client, so no composite Firestore index is needed.

## What is removed from this public copy
Firebase config, the push-notification key and a private AI-chat link are replaced with placeholders (`YOUR_...`). Because of that, the page will not run as-is. No student data is included, since it lives in Firebase, not in this file.

## Want to see it working?
- Live platform: https://uplinkai.in
- I can **screen-share a live walkthrough** of the full running dashboard and the project in a meeting.
- This is one part of a much larger private codebase (full startup portal and platform), so I can explain the rest live.

## AI usage
I used Claude to prepare this sanitized public copy and this README. The dashboard code itself is from my own UpLinkAI project.
