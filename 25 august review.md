# QuizApp — Code & Product Review (25 August 2026)

**Scope:** Full review of the `quiz-app` repository (v6.0.0) — React 18 + CRA 5 + Semantic UI + OpenTDB API + Storybook 7 + PWA service worker.
**Reviewer:** Engineering review pass over all source files (`src/components/*`, `src/utils/*`, `src/constants/*`, service worker, CI workflow, public assets).

---

## 1. Product Summary

QuizApp lets users configure a trivia quiz (category, number of questions 1–50, difficulty, question type, countdown time) fetched from the Open Trivia Database, play it with a global timer, and see results (score, grade, remarks, time taken) plus a question-by-question review. Supports replay (reshuffle same questions), reset, social sharing, and PWA install.

The core loop (configure → play → results → review → replay/home) is clean and complete. The main gaps are in **robustness of the play experience**, **persistence**, and **retention features**.

---

## 2. Engineering Findings

### 2.1 Bugs / Correctness Issues

| # | Severity | Location | Finding |
|---|----------|----------|---------|
| B1 | **High** | `src/components/Quiz/index.js:40-46` | `handleNext` mutates state directly: `const qna = questionsAndAnswers; qna.push({...})`. This mutates the existing array reference — a React anti-pattern that can cause stale renders and subtle bugs under StrictMode/concurrent rendering. Should be `setQuestionsAndAnswers(prev => [...prev, newItem])`. |
| B2 | **High** | `src/components/Header/index.js:14` | `window.addEventListener('beforeinstallprompt', ...)` is registered inside the render body — a new listener is added on **every render**, never removed → memory leak and duplicate setState calls. Must move to `useEffect` with cleanup. Same class of bug in `src/components/Offline/index.js:5` (`online` listener added per render). |
| B3 | **Medium** | `src/components/Countdown/index.js:13-39` | Timer is rebuilt every second (effect depends on `timerTime`), causing interval churn and clock drift under tab throttling. Cleanup also fires `setTimeTaken(...)` on *every* tick's cleanup, not just unmount. Use a deadline-based approach (`Date.now()` + single interval) for accuracy. |
| B4 | **Medium** | `src/components/Quiz/index.js:36` | Answer correctness is checked by comparing decoded strings. If the API ever returns duplicate options (or two options decode identically), `key={decodedOption}` collides and selection breaks. Compare by option index/value token instead. |
| B5 | **Medium** | `src/components/Main/index.js:62-110` | Fetch has no cancellation (AbortController) — state updates after unmount are possible; no check of `response.ok`; only `response_code === 1` handled (codes 2–4 invalid parameter/token errors fall through silently); typo `respone`. |
| B6 | **Medium** | `src/App/index.js:57-60` (`replayQuiz`) | `element.options = shuffle(element.options)` mutates the original data objects in place (shallow copy of array only). Combined with B1, mutation-based state handling is systemic. |
| B7 | **Low** | `src/utils/timeConverter.js:12` | `(milliseconds / 1000) % 60 % 60` — the second `% 60` after `Math.floor` is dead code; negative input produces malformed output (e.g., `-0`). |
| B8 | **Low** | `src/components/Result/QNA.js` | If time runs out mid-question, `user_answer` renders as an empty cell with no indication (should show "Not answered"). Rows aren't visually color-coded correct/wrong. |
| B9 | **Low** | `src/components/Result/Stats.js:37` | "Passing Score: 60%" is displayed but nothing enforces it — no pass/fail outcome anywhere. Either implement pass/fail or remove. |
| B10 | **Low** | `src/components/Main/index.js:60` | "Any Category"/"Any Type"/"Any Difficulty" send sentinel values (`category=0`, `type=0`) to OpenTDB rather than omitting the params. Works today by luck of API tolerance; fragile contract. |
| B11 | **Low** | `src/components/ShareButton/index.js` | Hardcoded share URL; legacy Twitter intent domain; `console.log` in production paths. |

### 2.2 Architecture & Code Quality

- **No routing.** Single-view app; browser Back exits instead of returning home; quiz state is not URL-addressable. Even one route (`/#results`) would improve UX.
- **All state lives in `App` via prop drilling.** Fine at this size, but `useReducer` (quiz lifecycle: idle → loading → playing → finished) would remove the four booleans/values currently juggled (`loading`, `isQuizStarted`, `isQuizCompleted`, `data`, `resultData`) and their impossible-state combinations.
- **Artificial latency:** `setTimeout(1000/2000)` fake delays in `App` for every transition (start/end/replay/reset). Feels intentional but adds ~5s of dead time per session; remove or reduce.
- **No TypeScript.** v6.0.0 still uses PropTypes. Data shapes from the API (`results[]`) are unvalidated — a malformed payload crashes the app.
- **`getLetter` switch statement** could be `String.fromCharCode(65 + n) + '.'`; brittle if >4 options ever supported.
- **`calculateGrade`:** verbose boundary ladder with duplicated thresholds between grade and remarks logic; magic numbers; no validation for score >100 or <0.
- **Console logging** left in production code (`Header`, `serviceWorkerRegistration`, `ShareButton`).
- **Heading hierarchy broken:** multiple `<h1>` elements per page (Header logo, "Question No.", Stats remarks).

### 2.3 Testing Gaps

- Only pure utils are tested (`index.test.js`). **Zero tests** for App, Main, Quiz, Countdown, Result, ShareButton — i.e., none of the actual logic (scoring flow, next-question flow, time-over flow).
- No integration/E2E coverage (the full happy path is untested).
- Storybook is configured with `addon-interactions` but there are no interaction tests/playwright wiring.
- Critical untested behaviors worth covering first: `handleNext` scoring & last-question transition, `timeOver` end-of-quiz path, replay reshuffle integrity, error/offline branches in `Main.fetchData`.

### 2.4 CI/CD & Tooling

- CI matrix uses **Node 14.x and 16.x — both EOL**; react-scripts 5 officially needs ≥14 but modern deps increasingly assume ≥18. Trim to `[18.x, 20.x]`.
- Actions pinned to `@v3` (`checkout`, `setup-node`) — current major is v4.
- No deploy automation despite `predeploy`/`deploy` gh-pages scripts (manual release process). A tagged-release deploy job is low-effort.
- No lint script (`eslint .`), no Prettier/format check, no typecheck step, no bundle-size budget.
- `.github/` contains only workflows + `.gitkeep` — no PR/issue templates, no CODEOWNERS, no CONTRIBUTING.md.
- README's scripts table omits `storybook`, `deploy`, `predeploy`.

### 2.5 Dependencies & Security

- **CRA (`react-scripts` 5.0.1) is deprecated/end-of-life** — the single biggest platform risk. Migration path: Vite (+ `@vitejs/plugin-react`) or Next.js; also unlocks fast HMR and modern tooling.
- **Semantic UI React is in maintenance mode** (last meaningful release years ago) and `semantic-ui-css` ships the entire stylesheet (~600KB+ raw). Consider MUI/AntD/Chakra, or CSS Modules + Tailwind at minimum.
- No `engines` field in package.json; no Dependabot/Renovate config; no `npm audit` gate in CI.
- No runtime error tracking (Sentry/similar) or analytics — production failures are invisible.
- Positive notes: no `dangerouslySetInnerHTML`, HTML entities safely decoded with `he`, external links use `rel="noopener noreferrer"`, no secrets in repo.

### 2.6 Performance

- Entire Semantic UI CSS imported globally; no code splitting/lazy routes (single page so impact moderate, but Result/QNA table could be lazy).
- Service worker precaches app shell — good — but **quiz questions are never cached**, so "ready to work offline" toast is misleading: you cannot start a quiz offline.
- Countdown re-renders parent tree every second (timer state lives in Countdown but effect-driven setState churn is wasteful).

### 2.7 Accessibility

- Countdown displays bare numbers in buttons; no `aria-live` announcement as time gets low; Popup-only labels invisible to screen readers.
- No keyboard shortcuts for answering (A/B/C/D/arrow keys) — answers require mouse clicks on Menu items.
- QNA result table lacks scope/caption semantics; no visual + non-visual distinction of correct vs wrong rows beyond text.
- Color contrast of Semantic UI default grays on dark header untested against WCAG AA.
- No skip-to-content link; focus management on screen transitions (Loader → Quiz) is absent.

### 2.8 PWA

- `beforeinstallprompt` handling is broken (B2) and `installApp` can throw if `promptEvent` is null.
- Update flow logs to console only — nothing sends `SKIP_WAITING` and no user-facing "New version available — reload?" prompt exists even though the SW supports it.
- Offline capability claim not fulfilled (see 2.6). Caching a small bank of questions per selected category would make true offline play possible.

---

## 3. Product Findings & UX Gaps

1. **No escape hatch mid-quiz.** Once started, users cannot quit, pause, or navigate away without finishing or waiting for time-out. Add "Quit" (with confirm) at minimum; ideally Pause.
2. **No persistence.** Refresh/close loses all progress. Mid-quiz progress should survive reload (localStorage/sessionStorage), and completed results should be reviewable history.
3. **Replay reshuffles the *same* questions.** "Play Again" strongly implies fresh questions. Offer distinct actions: "New Questions" (re-fetch) vs "Retry These Questions".
4. **Global timer only.** No per-question timing → no pacing feedback ("you're 30s/question vs 60s budget"), no per-question time analytics in results, and one slow question can sink the whole run.
5. **Results lack insight.** Score/grade/time only. Missing: accuracy by category/difficulty, fastest/slowest question, comparison to previous attempts, streaks.
6. **Share doesn't share the score** — only the app link. Sharing a score card (text or image) is the cheapest viral loop for this product.
7. **Configuration friction.** Five dropdowns including a separate hours/minutes/seconds selector (default 120 minutes!) before playing. Most players want "Quick Play: 10 questions, ~5 minutes". Presets would dramatically shorten time-to-play.
8. **True/False rendered as generic A/B options** — special-case boolean questions into explicit True/False buttons.
9. **No difficulty/type feedback during play** — category and difficulty of each question are fetched but never shown.
10. **Error copy is technical** ("Failed to fetch") — map network failures to friendly messages with retry.
11. **English-only, hardcoded strings** — no i18n scaffolding.
12. **No light/dark toggle** — theme is fixed dark chrome/light content; trivial win given Semantic UI theming.

---

## 4. Feature Suggestions (Prioritized)

### P0 — Fix the core loop
1. Quit/pause button during quiz + confirm dialog.
2. Progress persistence (resume interrupted quiz after refresh).
3. Per-question timer mode (optional setting alongside global timer).
4. Share-your-score card (Web Share API text fallback → canvas image).
5. Quick Play presets (e.g., 5/10/20 questions · auto-calculated sensible timers) hiding advanced config behind "Customize".

### P1 — Depth & retention
6. Local player profiles (localStorage): nickname, avatar, lifetime stats, personal bests per category.
7. History & trends: past attempts list, accuracy-over-time chart, best category analysis.
8. Streaks & achievements (daily streak, 10-correct streak, category mastery badges).
9. Leaderboard — even local/multi-tab "pass-and-play" mode first; server-backed later.
10. Difficulty progression / adaptive mode: start easy, escalate on correct streaks.
11. Bookmarked questions + "review your misses" practice mode built from QNA history.

### P2 — Content & platform
12. True offline play: cache a question bank per category in the SW; queue "start offline" flows.
13. Custom quizzes: user-entered questions (JSON import/share via URL hash) — makes the app useful for teachers/friends.
14. Challenge-a-friend: encode quiz seed + settings in URL so both players get identical questions; compare scores.
15. Multiplayer real-time rooms (WebSocket) — bigger bet; validate demand with #14 first.
16. Question reporting flag ("this answer is wrong") feeding a moderation backlog.
17. i18n framework + first additional language.
18. Sound effects/haptics toggle, confetti on high grades, dark-mode toggle.

### P3 — Platform hygiene (enables everything above)
19. Migrate CRA → Vite; TypeScript conversion (start with API types + utils).
20. Replace Semantic UI React (maintenance mode) with actively maintained UI lib or Tailwind.
21. Component + integration test suite (Testing Library already installed); E2E happy path via Playwright; Storybook interaction tests.
22. Error tracking (Sentry) + privacy-friendly analytics (Plausible/Umami) + release automation on tag.

---

## 5. Top 10 Recommendations (If You Only Do Ten Things)

1. Fix state mutations in `Quiz.handleNext` and listener leaks in `Header`/`Offline` (B1, B2).
2. Rewrite Countdown as deadline-based single-interval timer (B3).
3. Harden `fetchData`: AbortController, `response.ok`, handle all `response_code`s, session token to avoid repeat questions, friendly error copy.
4. Add Quit/Pause + progress persistence.
5. Make "Play Again" fetch new questions; keep "Retry same set" as secondary action.
6. Implement the displayed 60% pass mark as actual pass/fail logic (or remove it).
7. Add component/integration tests for Quiz flow + fix CI matrix (Node 18/20, actions@v4).
8. Ship share-your-score card.
9. Plan CRA→Vite + TypeScript migration; add `engines`, lint script, Dependabot.
10. Add keyboard answering (A–D keys) + basic a11y passes (aria-live timer, focus management, heading hierarchy).

---

## 6. What's Working Well

- Clean component decomposition and consistent file/folder conventions (`component/index.js` + colocated stories + mock data).
- Correct Fisher–Yates shuffle implementation (and it copies input).
- Sensible separation of pure logic into tested utils.
- Safe HTML-entity handling throughout (no injection surface found).
- PWA manifest, icons, and meta tags are complete and professional.
- Storybook stories exist for nearly every presentational component.
- Honest, helpful error messaging for the "not enough questions" API case (better than most apps manage).
