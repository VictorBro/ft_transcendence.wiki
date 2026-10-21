# ft_transcendence: chosen modules and progress

Updated on October 21, 2026, from the code on `origin/main` and on the `feat/94-gamification_rules` branch.

## Scoring (subject, chapters IV and VII)

- Major = 2 pts, Minor = 1 pt.
- **14 pts** of modules are required (= 100). The bonus is capped at **+5 pts**, so **19 pts = 125**.
- The bonus only counts once the 14 required points are validated.
- A module shown at evaluation that does not fully work is worth **0**.

## Legend

| Status | Meaning |
|---|---|
| 🟢 Done | Finished and merged |
| 🟡 In progress | Started, pieces are missing |
| 🔴 Not started | Nothing, or almost nothing, in the code |
| ⚪ To confirm | Not sure we will do it |

## IV.1 Web

🟢 **Major (2 pts): framework for both frontend and backend**
- Next.js (frontend) and NestJS (backend).

🔴 **Major (2 pts): real-time features with WebSockets**
- The event contract exists in `packages/shared/src/events/socket.ts`.
- There is no gateway in `apps/api`.
- This is the priority, because online status (user management) and chat depend on it.

🔴 **Major (2 pts): user interaction (chat, profiles, friends)**
- The `/chat` page is only an empty shell, with no backend.
- The `/friends` page is a `ComingSoon`.

🟢 **Minor (1 pt): ORM**
- Prisma.

🟢 **Minor (1 pt): Server-Side Rendering**
- App Router server rendering is in place.
- It will have to be shown clearly at evaluation.

🟡 **Minor (1 pt): advanced search (filters, sorting, pagination)**
- The API is done (#81): text search, status/kind/topic/theme filters, sorting, direction, pagination.
- The web interface that uses it is missing.

## IV.2 Accessibility and Internationalization

🟢 **Minor (1 pt): at least 3 languages**
- English, French and German, with `next-intl` and a language switcher.

🟡 **Minor (1 pt): additional browsers**
- Playwright only tests `chromium` (`e2e/playwright.config.ts`).
- Firefox and WebKit need to be added, the tests need to pass on them, and the limitations need to be documented.

## IV.3 User Management

🟡 **Major (2 pts): standard user management**
- Done: profile editing, avatar upload with a default avatar, profile page.
- Missing: adding friends and online status (depends on WebSockets).

🟢 **Minor (1 pt): complete 2FA**

🔴 **Minor (1 pt): user activity analytics dashboard**
- `/dashboard` redirects to `/learn`, and there is no analytics code.
- It can be built from `LessonResult` and `UserLevel`.

## IV.4 Artificial Intelligence

🟡 **Major (2 pts): complete LLM interface**
- The Gemini provider exists (`apps/api/src/llm`), but it is only used to generate questions on the server.
- Missing:
  - an interface for the user;
  - streaming responses;
  - error handling and per-user rate limiting.

⚪ **Major (2 pts): complete RAG system**
- Nothing apart from pgvector, which is installed.
- Recommendation: drop it, we do not need it to reach 19.

## IV.6 Gaming and User Experience

🟡 **Minor (1 pt): gamification**
- The rules and schemas exist on `feat/94-gamification_rules`, not merged yet.
- The subject asks for at least 3 of: achievements, badges, leaderboards, XP/levels, daily challenges, rewards.
- It also asks for them to be **stored in the database**, with **visual feedback** and clear progression rules.
- So the database storage and the interface are missing.

## IV.7 DevOps

🟢 **Major (2 pts): monitoring with Prometheus and Grafana**
- Merged in #130 (see `docs/MONITORING.md`).
- Contents:
  - Prometheus and the API metrics;
  - Alertmanager, with alerts sent to Discord;
  - 4 Grafana dashboards (api, infrastructure, learning, overview);
  - an e2e test.

## IV.10 Module of Choice

🟢 **Major (2 pts): custom module**
- Warning: the Modules section of the README is still `TODO`.
- Without a written justification, the module can be rejected. It has to explain why this module, the technical challenges, the value added, and why it deserves Major status.

## Totals

| | Points |
|---|---|
| All the modules above | **24** |
| Done (🟢) | **10** |
| Done and in progress (🟢 + 🟡) | **17** |
| Target for 125 | **19** |

## Reaching 19

1. **Finish the 🟡 modules:**
   - the search interface;
   - Firefox and WebKit;
   - gamification;
   - the LLM interface;
   - friends.

   That brings us to **17**.
2. **Build the WebSockets:** +2, and it unlocks online status. That brings us to **19**, with no margin.
3. **Add some margin:**
   - chat and friends (+2, reuses the sockets);
   - or the analytics dashboard (+1).

   That brings us to **20–22**.
4. **Drop the RAG.**
5. **Fill in the Modules section of the README:** each module, the point calculation, the justification for each one, how it was built and by whom.
