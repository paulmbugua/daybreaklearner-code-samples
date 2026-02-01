Available for freelance mobile app development (React Native & Expo):
👉 http://www.fiverr.com/s/42ajxrx

# daybreaklearner-code-samples
My monorepo project sample files

# DayBreakLearner — Code Samples (Monorepo Excerpts)

This repository contains **sanitized, representative code samples** from my private production monorepo (**DayBreakLearner / mytutorapp**).  
It is **not a runnable version** of the full product.

These excerpts are shared to help recruiters and hiring teams review my engineering style, architecture, and ability to ship production-grade features across **mobile, web, backend, and shared packages**.

---

## Highlights (What this demonstrates)

- **React Native (Expo) + TypeScript** mobile development (Android/iOS)
- **React (Web)** advanced UI components (lesson player, overlays, drawers)
- **Backend REST APIs** (controller/service patterns, reliability/fallback logic)
- Shared **types, hooks, and API clients** in a monorepo setup
- Strong focus on **clean code, debugging, performance, and maintainability**

---

## Tech Stack (Core)

- **Mobile:** React Native, Expo/EAS, TypeScript
- **Web:** React, TypeScript, Tailwind-style utility CSS
- **Backend:** Node.js (Express-style routing), REST APIs
- **Data:** PostgreSQL (in the full product)
- **Tooling:** Git/GitHub, monorepo shared packages

---

## Repository Layout
samples/
mobile/ # React Native screens/components
web/ # React web components
backend/ # Controller/service/routes samples
shared/ # Shared hooks/types/api clients


---

## Code Samples Index

### Mobile (React Native / Expo)
- `samples/mobile/RobotTeacherLessonAndQuiz.native.tsx`  
  Complex lesson flow screen: UI state, gating, narration/quiz orchestration.
- `samples/mobile/ClassroomThemeShell.native.tsx`  
  Theming/layout shell and consistent UI foundation.

### Web (React)
- `samples/web/ClassroomPlayer.web.tsx`  
  Lesson player UI: narration, overlays, transcript drawer, keyboard shortcuts.
- `samples/web/LessonOverlay.tsx`  
  On-screen lesson overlay pattern (pin/linger/portal behavior).

### Backend (REST API patterns)
- `samples/backend/courseRoutes.js`  
  How routes are wired and protected.
- `samples/backend/aiCourseController.js`  
  Controller-level request handling and API responses.
- `samples/backend/aiCourseService.js`  
  Service/business logic patterns (generation pipeline, fallbacks, reliability).

### Shared (Monorepo packages)
- `samples/shared/aiCourseApi.ts`  
  Typed API client layer and request patterns.
- `samples/shared/useAiCourseFlow.ts`  
  Shared orchestration hook used across platforms.
- `samples/shared/types/*`  
  Shared TypeScript types used across web + mobile.

---

## Screenshots / Demo

- Screenshots: `screenshots/` *(add images here)*
- Demo video (unlisted): **[add link here]**

---

## Notes on Privacy & Security

The full monorepo remains private because it is a live product. These excerpts are sanitized:

- No secrets, keys, tokens, or credentials
- No production `.env` files or service account files
- No customer data or database dumps
- URLs/endpoints may be replaced with placeholders

If you would like deeper review, I can provide a **guided walkthrough** or grant **read-only access** to the private repository for final-stage interviews.

---

## Contact

**Paul Mbugua**  
Email: paulpep2002@gmail.com  
Location: Qatar

