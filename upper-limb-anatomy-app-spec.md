# Upper Limb Anatomy App — Product & Technical Specification (Android)

## 1) Product Overview

**Working title:** Upper Limb Anatomy: QuizLab

### 1.1 Purpose
Build a mobile-first Android app focused on upper limb anatomy revision through interactive multiple-choice questions (MCQs). The app uses short, engaging quiz flows for rapid recall and deeper understanding through post-answer explanations.

### 1.2 Core Outcomes
- Deliver **150 total MCQs** from your source file (`testut`).
- Provide a **freemium access model**:
  - First **10 questions free**.
  - Remaining **140 questions unlocked via one-time purchase: £2.50**.
- Support two quiz modes:
  - **Timed mode:** 20 seconds per question.
  - **Study mode:** no time limit.
- Award points for **correct first-attempt answers only**.
- Show a rich **explanation box** after a correct answer with:
  - Anatomical rationale.
  - Clinical relevance.
- Keep UX clean, modern, and engaging for Gen Z while maintaining educational integrity.

---

## 2) Target Audience & Experience Principles

### 2.1 Audience
- Primary: Medical, physiotherapy, nursing, sports science, and anatomy students (16–30).
- Secondary: Exam candidates (OSCE/board style prep), tutors, and self-learners.

### 2.2 UX Principles
1. **Low-friction onboarding** (start quiz in <15 seconds).
2. **Single focus per screen** (one task, minimal distractions).
3. **Readable + touch-friendly** (large tap targets, clear contrast).
4. **Fast feedback loops** (instant correctness and concise explanations).
5. **Motivating progression** (streaks, points, unlock cues).
6. **No clutter** (avoid overcrowded cards/buttons/visual noise).

---

## 3) Content Specification (from `testut`)

### 3.1 Question Inventory
- Exactly **150 MCQs**.
- Question structure must include:
  - `question_id`
  - `stem`
  - `options` (4 or 5 options)
  - `correct_option`
  - `topic` (e.g., shoulder, brachial plexus, forearm, hand)
  - `difficulty` (`easy`, `medium`, `hard`)
  - `explanation_anatomy`
  - `explanation_clinical`
  - `source_ref` (if available)
  - `is_premium` (true for questions 11–150)

### 3.2 Content Blueprint (recommended distribution)
- Shoulder/axilla: 25
- Arm compartments: 20
- Elbow/cubital fossa: 15
- Forearm compartments: 25
- Wrist/hand: 25
- Nerves (brachial plexus + terminal branches): 20
- Vessels/lymphatics + integrated clinical scenarios: 20

### 3.3 Quality Rules
- One best answer only.
- Distractors must be plausible, anatomically close concepts.
- Use clinically meaningful phrasing where possible.
- Explanations should be concise but educational:
  - Anatomy: 2–4 sentences.
  - Clinical insight: 1–3 sentences.

---

## 4) Functional Requirements

### 4.1 User Accounts
- Optional guest mode (quick start).
- Sign-in options (Google + email) for syncing progress.
- Persist:
  - purchased status
  - points
  - history
  - settings (timed/study, accessibility choices)

### 4.2 Quiz Modes
- **Mode A: Timed (20s/question)**
  - Countdown visible in top bar.
  - Timeout auto-submits as incorrect/unanswered.
- **Mode B: Study (No timer)**
  - No countdown pressure.
  - Same scoring rule for first attempt correctness.

### 4.3 Scoring Rules
- Points awarded only when answer is correct on first attempt.
- Suggested point model:
  - Easy: 10
  - Medium: 15
  - Hard: 20
- Optional bonus:
  - Timed mode + first attempt + >5s remaining: +5 speed bonus.
- No points for second attempts (if retries are enabled in study mode).

### 4.4 Explanation Box Behavior
- Trigger: appears **after a correct answer** (as requested).
- UI pattern:
  - Bottom sheet or expandable card.
  - Tab/sections:
    - “Why this is correct” (anatomy)
    - “Clinical tip”
- Include optional “Learn more” micro-link to trusted resources.

### 4.5 Freemium + Purchase Flow
- Questions 1–10: free.
- Questions 11–150: premium locked.
- Unlock via **Google Play Billing one-time in-app product (£2.50)**.
- Requirements:
  - Restore purchases.
  - Graceful offline behavior using cached entitlement.
  - Clear lock state and value proposition (no dark patterns).

### 4.6 Session & Progress
- Save incomplete sessions.
- Track per-topic accuracy, first-attempt rate, and time-to-answer.
- Show progress dashboard:
  - total answered
  - first-attempt accuracy
  - strongest/weakest topics

### 4.7 Error & Edge Cases
- Missing network: core quiz still functional offline with local cache.
- Billing unavailable: non-blocking message + retry option.
- App killed mid-session: recover state on relaunch.

---

## 5) Non-Functional Requirements

### 5.1 Performance
- Initial screen interactive in <2s on mid-range Android devices.
- Question transition <300ms perceived delay.

### 5.2 Reliability
- Crash-free sessions target: >99.5%.
- Local persistence for last active quiz state.

### 5.3 Security & Privacy
- Store minimal PII.
- Encrypt sensitive local tokens.
- HTTPS/TLS for all API traffic.
- Clear privacy policy + data deletion workflow.

### 5.4 Maintainability
- Modular architecture with clean domain boundaries.
- API versioning and migration support for content updates.

---

## 6) Technical Architecture (Android + Backend)

### 6.1 Front-End (Android)
**Recommended stack:**
- Kotlin
- Jetpack Compose (UI)
- MVVM + Clean Architecture
- Hilt (DI)
- Room (offline cache)
- DataStore (settings)
- Retrofit/Ktor client (API)
- Google Play Billing Library

**App layers:**
1. Presentation: Compose screens, view models, UI state.
2. Domain: Use cases (fetch questions, score answer, unlock premium).
3. Data: repositories, local DB, remote API, billing data source.

### 6.2 Back-End
**Recommended stack options:**
- Option A: Node.js (NestJS/Express) + PostgreSQL
- Option B: Python (FastAPI) + PostgreSQL

**Core services:**
- Auth service (JWT + refresh tokens)
- Question content service
- Attempt/scoring service
- Analytics/event ingestion service
- Entitlement sync service (purchase verification + restore)

### 6.3 Suggested API Endpoints
- `POST /auth/login`
- `POST /auth/refresh`
- `GET /questions?topic=&difficulty=&premium=`
- `POST /attempts`
- `GET /progress/summary`
- `POST /purchase/verify`
- `GET /entitlements`

### 6.4 Data Model (Simplified)
- `users(id, email, created_at, locale)`
- `questions(id, stem, options_json, correct_key, topic, difficulty, premium_flag)`
- `explanations(question_id, anatomy_text, clinical_text)`
- `attempts(id, user_id, question_id, first_attempt_correct, time_spent_ms, mode, points_awarded)`
- `entitlements(user_id, premium_unlocked, source, verified_at)`

---

## 7) UI/UX Specification (Gen Z Friendly)

### 7.1 Visual Direction
- Style: clean, energetic, semi-minimal.
- Palette: neutral base + vivid accent color for progress states.
- Typography: high legibility sans-serif, strong hierarchy.
- Motion: micro-interactions (subtle, <300ms), no excessive animation.

### 7.2 Key Screens
1. Splash + quick value statement
2. Onboarding (2–3 cards max)
3. Home dashboard
4. Topic/mode selection
5. Quiz question screen
6. Correct answer + explanation sheet
7. Results + progress insights
8. Premium unlock screen
9. Settings/accessibility

### 7.3 Interaction Design
- One-tap answer selection.
- Immediate feedback state:
  - Correct = green cue + haptic (optional)
  - Incorrect = neutral guidance, no shaming language
- Sticky top bar for progress and timer (timed mode only).

### 7.4 Accessibility
- Minimum contrast ratio compliant with WCAG AA.
- Dynamic text size support.
- Screen reader labels for all controls.
- Touch targets >= 48dp.
- Avoid color-only correctness cues (use icon/text too).

---

## 8) Monetization & Compliance

### 8.1 Freemium Policy
- Clearly disclose:
  - “10 free questions included”
  - “Unlock full 150-question bank for £2.50 one-time”
- No misleading countdowns or manipulative dark patterns.

### 8.2 Google Play Compliance Considerations
- Use Google Play Billing for digital content unlock.
- Include Terms, Privacy Policy, and support contact.
- Age-appropriate content and language.
- Honest metadata/screenshots matching in-app features.
- Proper handling of refunds/restores where applicable.

---

## 9) Analytics & Learning Effectiveness

### 9.1 Product Analytics Events
- app_open
- mode_selected
- question_viewed
- answer_submitted
- first_attempt_correct
- explanation_opened
- premium_paywall_viewed
- purchase_started/purchase_success/purchase_failed

### 9.2 Learning Metrics
- First-attempt accuracy by topic.
- Error patterns (e.g., nerve lesion confusion).
- Time-to-correct trend over sessions.
- Explanation open rate and post-explanation retention lift.

---

## 10) Content Import Workflow for `testut`

1. Parse `testut` into structured JSON/CSV.
2. Validate schema (required fields + unique IDs).
3. Run quality checks:
   - exactly one correct option
   - no duplicate stems
   - explanation completeness
4. Tag first 10 as free (`is_premium=false`), rest premium.
5. Upload to backend and seed local cache bundle for offline fallback.
6. Editorial review pass by anatomy subject reviewer.

---

## 11) QA & Testing Strategy

### 11.1 Front-End Testing
- Unit tests: scoring logic, timer behavior, unlock gating.
- UI tests: question flow, explanation rendering, settings persistence.
- Accessibility checks: TalkBack labels, text scaling, contrast audits.

### 11.2 Back-End Testing
- API contract tests for question retrieval and attempt submission.
- Purchase verification integration tests.
- Load test for peak quiz sessions.

### 11.3 Acceptance Criteria (must-pass)
- 150 questions available; only first 10 accessible pre-purchase.
- £2.50 purchase unlocks all premium questions reliably.
- Timer works at 20 seconds with accurate timeout handling.
- Study mode has no timer.
- Points credited only for first-attempt correct responses.
- Correct answers trigger explanation box with anatomy + clinical content.
- UI remains clean, intuitive, and responsive.

---

## 12) Delivery Roadmap (Suggested)

### Phase 1 (Week 1–2): Foundation
- Finalize content schema and import `testut`.
- Build core Android architecture + backend skeleton.

### Phase 2 (Week 3–4): Core Quiz
- Implement question flow, timed/study modes, scoring, explanations.

### Phase 3 (Week 5): Monetization + Sync
- Integrate Google Play Billing and entitlement checks.
- Add account sync and progress dashboard.

### Phase 4 (Week 6): Polish + Compliance
- Accessibility pass, QA hardening, app store preparation.

---

## 13) Out-of-Scope (for v1)
- iOS release.
- Multiplayer/live quiz battles.
- AI-generated new questions in production.
- Advanced spaced-repetition algorithm (can be v2).

---

## 14) Final Implementation Notes
- Prioritize educational clarity over gamification complexity.
- Keep interactions fast, visual, and confidence-building.
- Maintain a clear distinction between free and premium content without degrading baseline learning value.
- Ensure every explanation adds actionable anatomy/clinical understanding, not just answer restatement.
