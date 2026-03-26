# MVP: Life RPG — Gamified Habit Tracker

> Filled from template on 2026-03-26. Based on product brief by project owner.

## 1) Project Snapshot
- **Project Name**: Life RPG
- **Type**: Web app (mobile-first)
- **Owner(s)**: TBD
- **Date**: 2026-03-26
- **Target MVP Date**: 2026-05-15

## 2) Problem Statement
People frequently set personal goals around habits like reading, exercising, meditating, or eating healthily — but abandon them within days because the process feels tedious and progress is invisible. Existing habit trackers are either too clinical or too overwhelming. There is no lightweight, fun, and visually rewarding tool that meets gaming-oriented users where they already are — in the language of XP, levels, and character growth.

## 3) Target Users
- **Primary user**: Gaming-affine adults (18–35) who want to adopt a small set of personal habits but struggle with consistency
- **Secondary user(s)**: Casual self-improvement enthusiasts who find traditional habit trackers boring
- **Current workaround**: Spreadsheets, generic habit tracker apps (Habitica, Streaks), or simply giving up after 1–2 weeks

## 4) Value Proposition
Life RPG helps gaming-affine users finally stick to their most important habits by turning daily check-ins into a pixel art adventure where every small action visibly levels up their character.

## 5) MVP Goals
- Users can define and track up to 5 personal habits with a simple daily check-in
- Completing habits earns XP and visibly progresses a pixel art character, making progress feel real and rewarding
- Users can set milestones for bigger goals, breaking them into manageable recurring actions so momentum is never lost

## 6) In Scope (Must Have)
- User registration and login (email + password)
- Habit creation, editing, and deletion (max 5 active habits per user)
- Daily recurring check-in per habit (mark as done / skip)
- XP reward per completed habit check-in, configurable per habit weight
- Character/avatar that gains XP and levels up with visible pixel art progression
- Level-up celebration with a micro-animation
- Streak counter per habit (consecutive days completed)
- Goal & milestone creation (attach a habit to a bigger goal with named milestones)
- Basic dashboard showing today's habits, current level, XP progress bar, and streaks
- Pixel art visual style throughout (sprites, 8-bit typography, tile-based UI accents)

## 7) Out of Scope (Not in MVP)
- Social features (friends, leaderboards, shared quests)
- Push notifications / email reminders
- Mobile native app (iOS/Android)
- Inventory system, items, or equipment for the character
- Multiple characters or character customisation beyond level progression
- In-app purchases or premium tier
- Habit templates / suggestion library
- Integrations with third-party apps (Apple Health, Google Fit, etc.)
- Advanced analytics or historical charts beyond streak counts
- World map, dungeons, or narrative storyline

## 8) Functional Requirements
1. User can register with email and password; session persists across page reloads
2. User can create a habit with a name, optional description, XP weight (low / medium / high), and recurrence (daily or weekly)
3. User can check off a habit for today; the system records the completion with a timestamp
4. System calculates XP earned per completion (low = 10 XP, medium = 25 XP, high = 50 XP)
5. System maintains a cumulative XP total per user and derives the current level using a defined XP-per-level curve
6. On level-up, the system triggers a celebration state visible in the UI
7. System tracks the current streak (consecutive days/weeks a habit was completed without a gap)
8. User can create a Goal with a name and attach up to 5 named Milestones; milestones can be linked to a habit
9. User can mark a milestone as reached; completed milestones are shown as achieved in the goal view
10. Dashboard loads all of today's habits with their completion status, the character XP bar, level, and active streaks

## 9) Non-Functional Requirements (MVP-Level)
- **Performance**: Dashboard and check-in interactions complete in under 1 second on a standard connection
- **Security**: All routes except register/login require authentication; passwords hashed (bcrypt); CSRF protection enabled
- **Reliability**: Failed check-in submissions show a clear error state and do not silently drop data
- **Accessibility**: Interactive elements are keyboard-accessible and have descriptive ARIA labels; colour contrast meets WCAG AA
- **Responsiveness**: UI is fully functional on screens 375 px wide and up (mobile-first)

## 10) Technical Setup
- **Frontend**: Next.js 15 + TypeScript (App Router)
- **Styling**: Tailwind CSS v4 with custom pixel-art sprite/icon assets (PNG spritesheets)
- **Animations**: CSS keyframe animations + Framer Motion for level-up and check-in micro-animations
- **Backend / API**: Next.js Route Handlers and Server Actions for MVP business logic
- **Auth**: Auth.js (NextAuth) with Credentials provider and session-based auth
- **Database**: MongoDB (preferably MongoDB Atlas for hosted environments)
- **ORM / Data Layer**: Mongoose for schemas, validation, and query helpers
- **Hosting / Deploy**: Vercel for the Next.js app + MongoDB Atlas for database hosting
- **Key dependencies**:
  - `next` — full-stack web framework
  - `mongoose` — MongoDB schema and data access layer
  - `next-auth` / `auth.js` — authentication and session management
  - `framer-motion` — character and celebration animations
  - `@tanstack/react-query` — client-side server-state caching where needed
  - Custom pixel art asset pack (free CC0 RPG sprite set, e.g. LPC / OpenGameArt)

## 11) MVP Task Breakdown (30–60 min tasks)

### [ ] Task 1: Project Scaffolding
- **Description**: Initialise a Next.js + TypeScript project with App Router; configure Tailwind CSS; add environment handling; prepare MongoDB connection utilities and base app structure
- **Acceptance Criteria**:
  - [ ] `npm run dev` starts the app without errors
  - [ ] App Router layout renders a basic smoke-test homepage
  - [ ] Tailwind classes render correctly in a smoke-test component
- **Files/Areas**: `app/`, `components/`, `lib/`, `.env.local`, `next.config.ts`, `tailwind.config.ts`

### [ ] Task 2: Authentication & MongoDB Setup
- **Description**: Configure MongoDB connection, create the `User` schema, and implement Auth.js credentials-based registration/login flow with password hashing
- **Acceptance Criteria**:
  - [ ] Registration creates a user document in MongoDB
  - [ ] Login creates a valid authenticated session
  - [ ] Logout clears the session successfully
  - [ ] Unauthenticated access to protected app areas redirects or returns 401 as intended
- **Files/Areas**: `lib/db.ts`, `lib/auth.ts`, `models/User.ts`, `app/api/auth/[...nextauth]/route.ts`, `app/api/register/route.ts`

### [ ] Task 3: Authentication UI & Route Protection
- **Description**: Build Register and Login pages; integrate them with Auth.js; add middleware or server-side session checks to protect dashboard, habits, and goals pages
- **Acceptance Criteria**:
  - [ ] User can register with email + password and land on dashboard
  - [ ] User can log in and log out
  - [ ] Protected routes redirect unauthenticated users to `/login`
- **Files/Areas**: `app/login/page.tsx`, `app/register/page.tsx`, `middleware.ts`, `components/auth/`

### [ ] Task 4: Habit Schema & API
- **Description**: Create the `Habit` Mongoose schema and implement CRUD endpoints with Next.js Route Handlers; enforce the 5-active-habit limit per user
- **Acceptance Criteria**:
  - [ ] `GET /api/habits` returns the authenticated user's habits
  - [ ] `POST /api/habits` creates a habit; returns 422 if user already has 5 active habits
  - [ ] `PATCH /api/habits/[id]` updates name / description / weight / recurrence
  - [ ] `DELETE /api/habits/[id]` archives or soft-deletes the habit
- **Files/Areas**: `models/Habit.ts`, `app/api/habits/route.ts`, `app/api/habits/[id]/route.ts`, `lib/validators/`

### [ ] Task 5: Habit Management UI
- **Description**: Build the habit list page with add/edit/delete actions; form validates max 5 habits; show XP weight and recurrence badge on each card
- **Acceptance Criteria**:
  - [ ] User sees all active habits listed
  - [ ] Add form prevents creation when 5 habits exist (shows friendly message)
  - [ ] Edit and delete work inline or via modal
- **Files/Areas**: `app/habits/page.tsx`, `components/habits/HabitCard.tsx`, `components/habits/HabitForm.tsx`

### [ ] Task 6: Check-In System — Backend
- **Description**: Create a `HabitCompletion` schema or embedded completion strategy; implement `POST /api/habits/[id]/complete`; prevent duplicate completions for the same recurrence window; return updated XP total
- **Acceptance Criteria**:
  - [ ] Completing a habit creates a completion record and returns new XP total
  - [ ] Attempting to complete the same habit twice on the same day returns 409
  - [ ] Completion timestamps are stored in UTC
- **Files/Areas**: `models/HabitCompletion.ts`, `app/api/habits/[id]/complete/route.ts`, `lib/date/`

### [ ] Task 7: XP & Level Engine — Backend
- **Description**: Implement XP accumulation logic on the user profile document; define level thresholds (e.g. Level N requires N² × 100 XP); expose current level + XP via `GET /api/me`
- **Acceptance Criteria**:
  - [ ] `GET /api/me` returns `{ xp, level, xp_to_next_level }`
  - [ ] XP increments correctly on each completion (low=10, medium=25, high=50)
  - [ ] Level is derived from total XP using the defined formula, not stored separately
- **Files/Areas**: `lib/xp.ts`, `models/User.ts`, `app/api/me/route.ts`

### [ ] Task 8: Streak Tracking — Backend
- **Description**: Calculate per-habit streak from completion history; expose streak count on the habit list response; reset streak if a recurrence period is missed
- **Acceptance Criteria**:
  - [ ] `GET /api/habits` includes `streak` field per habit
  - [ ] Streak increments by 1 for each consecutive period completed
  - [ ] Streak resets to 0 after a missed period (not retroactively forgiven)
- **Files/Areas**: `lib/streaks.ts`, `app/api/habits/route.ts`, `models/HabitCompletion.ts`

### [ ] Task 9: Dashboard
- **Description**: Build the main dashboard showing today's habit list with check-in buttons, character XP bar, current level, and per-habit streak badges
- **Acceptance Criteria**:
  - [ ] Today's habits are listed with a "Complete" button (disabled if already done today)
  - [ ] XP progress bar fills proportionally between current and next level
  - [ ] Streak count is shown on each habit card
  - [ ] Completing a habit updates the XP bar and streak without full page reload
- **Files/Areas**: `app/dashboard/page.tsx`, `components/dashboard/XpBar.tsx`, `components/habits/HabitCheckIn.tsx`

### [ ] Task 10: Pixel Art Character Component
- **Description**: Create a character sprite component that displays a pixel art avatar corresponding to the user's current level (e.g. 5 visual tiers: Lv 1–4, 5–9, 10–19, 20–34, 35+); use free CC0 sprite assets
- **Acceptance Criteria**:
  - [ ] Character sprite changes sprite tier at correct level thresholds
  - [ ] Sprite renders crisp at 2x and 3x scale using `image-rendering: pixelated`
  - [ ] Component is reusable and receives `level` as a prop
- **Files/Areas**: `components/game/CharacterSprite.tsx`, `public/sprites/`

### [ ] Task 11: Level-Up Celebration Animation
- **Description**: Trigger a Framer Motion overlay animation when the user's level increases after a check-in (e.g. flashing border, floating "+LEVEL UP!" text, sprite swap); auto-dismiss after 3 seconds
- **Acceptance Criteria**:
  - [ ] Animation fires exactly once per level-up event
  - [ ] Animation is dismissible by click/tap before auto-dismiss
  - [ ] Pixel art aesthetic is maintained (no smooth gradients or rounded animations)
- **Files/Areas**: `components/game/LevelUpOverlay.tsx`, `hooks/useLevelUp.ts`

### [ ] Task 12: Check-In Micro-Animation
- **Description**: Add a small "XP pop" animation on the habit card when a check-in is submitted (e.g. "+25 XP" floats up and fades); use CSS keyframes
- **Acceptance Criteria**:
  - [ ] XP value animates upward and fades out over ~0.8 s
  - [ ] Animation matches the XP weight earned (shows correct number)
  - [ ] Does not block or delay the actual data update
- **Files/Areas**: `components/habits/HabitCheckIn.tsx`, `app/globals.css`

### [ ] Task 13: Goals & Milestones — Backend
- **Description**: Create `Goal` and `Milestone` schemas; implement CRUD for goals and milestone completion toggle; link milestones optionally to a habit
- **Acceptance Criteria**:
  - [ ] `POST /api/goals` creates a goal with up to 5 milestones
  - [ ] `PATCH /api/milestones/{id}/complete` marks a milestone reached
  - [ ] Goals list returns milestones with completion status
- **Files/Areas**: `models/Goal.ts`, `models/Milestone.ts`, `app/api/goals/route.ts`, `app/api/milestones/[id]/complete/route.ts`

### [ ] Task 14: Goals UI
- **Description**: Build a Goals page listing active goals, their milestones, and progress; allow marking milestones complete; show goal completion when all milestones are reached
- **Acceptance Criteria**:
  - [ ] Goals page lists all goals with milestone checklist
  - [ ] Completing a milestone updates UI without reload
  - [ ] Fully completed goals show a "Quest Complete" banner in pixel art style
- **Files/Areas**: `app/goals/page.tsx`, `components/goals/GoalCard.tsx`, `components/goals/MilestoneList.tsx`

### [ ] Task 15: Pixel Art Theme & Global Styling
- **Description**: Apply pixel art design system across all pages: 8-bit or pixel font (e.g. Press Start 2P via Google Fonts), tile/panel border styles, muted RPG colour palette (earth tones + accent gold), consistent spacing grid
- **Acceptance Criteria**:
  - [ ] Pixel font is applied to headings and UI labels
  - [ ] Panel components have tile-border or dotted-pixel border styling
  - [ ] Colour palette is consistent across all pages
  - [ ] Design works at 375 px (mobile) and 1280 px (desktop)
- **Files/Areas**: `tailwind.config.ts`, `app/globals.css`, `components/ui/Panel.tsx`

### [ ] Task 16: Navigation & Layout Shell
- **Description**: Build persistent app shell with mobile-friendly bottom navigation (Dashboard, Habits, Goals) and a top bar showing character name, level badge, and logout
- **Acceptance Criteria**:
  - [ ] Bottom nav works on mobile; sidebar or top nav on desktop
  - [ ] Active route is highlighted
  - [ ] Level badge in top bar reflects live level
- **Files/Areas**: `app/(app)/layout.tsx` or `app/layout.tsx`, `components/layout/AppShell.tsx`, `components/layout/BottomNav.tsx`

## 12) Success Metrics (First 30 Days)
- At least 1 real user has completed a 7-day habit streak using the app
- All 16 MVP tasks are implemented, tested, and merged to main
- Dashboard loads in under 1 second on a mobile device on a 4G connection
- Zero data-loss bugs reported (completions recorded correctly 100% of the time)

## 13) Risks, Assumptions, Open Questions

### Risks
- **Pixel art asset sourcing**: Free CC0 sprites may not cover all 5 level tiers cleanly → mitigation: identify and confirm asset pack before Task 10 begins
- **Scope creep on game mechanics**: "RPG" framing invites feature requests (inventory, quests, battles) → mitigation: strictly defer all narrative/combat features to post-MVP
- **Streak logic edge cases**: Timezone handling can cause incorrect streak resets for users across midnight boundaries → mitigation: store all timestamps in UTC and calculate streaks server-side using user timezone

### Assumptions
- The app is web-only for MVP; no native mobile features (camera, push notifications) are required
- A single user account per person is sufficient; no team/household sharing needed
- Free pixel art assets under CC0 or similar open licences are sufficient for MVP visual quality
- The user persona values simplicity; a complex onboarding flow is not needed

### Open Questions
- Should users be able to undo a check-in if they tapped it by mistake? *(Recommend: yes, within same day)*
- Is there a hard limit on number of goals, or just habits? *(Recommend: 3 active goals for MVP)*
- What happens to XP/level if a user deletes a habit — does it stay or recalculate? *(Recommend: XP is permanent once earned)*
- Will there be a guest/demo mode, or is registration always required?

## 14) Launch + Iteration Trigger
- **MVP Launch Condition**: All 16 tasks complete, no critical bugs, tested by at least 2 real users on mobile devices
- **Post-MVP Review Date**: 2026-06-01
- **When to create v2 plan**: After first 10 users have used the app for at least 2 weeks, OR after the post-MVP review on 2026-06-01 — whichever comes first

---

> **PM Note**: The pixel art game framing is a strong differentiator. Keep the MVP disciplined — the temptation to add quest narratives, boss fights, or social features will be real. Resist until v2. The core loop (habit → check-in → XP → level up) is the product. Get that loop feeling great first.


