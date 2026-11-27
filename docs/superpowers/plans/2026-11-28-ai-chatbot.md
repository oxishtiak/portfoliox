# Portfolio AI Chat Assistant Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add a no-API, no-storage, JavaScript-only chat assistant to `index.html` that answers portfolio visitors' questions about Ishtiak.

**Architecture:** A pure core script (`<script id="chatbot-core">`) holds a knowledge object and a deterministic keyword scorer, exposing `window.ChatBotCore`. A second block appended to the existing bottom script wires a floating widget to that core. Node's built-in test runner verifies the core and the static widget contract; no dependencies, network calls, or persistence are introduced.

**Tech Stack:** Single static HTML file, Tailwind CDN (already present), vanilla JavaScript, Node 22 built-in `node:test` / `node:vm` for tests.

**Spec:** `docs/superpowers/specs/2026-11-28-ai-chatbot-design.md`

## Global Constraints

- Everything shipped stays inside `index.html`; the only other files are test files under `tests/`.
- No API keys, network requests, database, `localStorage`, `sessionStorage`, or cookies.
- Reply text is inserted with `textContent`, never `innerHTML`; user input is never interpreted as HTML.
- All replies are English; the core may accept Bangla greeting aliases.
- New chat controls must be added to the `@media (pointer: fine)` `cursor: none` selector list and to the cursor orb's hover-target selector string.
- Widget z-index must be above the `z-50` navbar and below the `z-9999` cursor orb.
- Facts are duplicated from the page into the knowledge object by design; keep the current copy exact.
- Node is v22.20.0; tests run with `node --test tests/`.

## Review Focus

- Mixed-case/punctuated free text (`"What skills do you use?"`) must still resolve to the right intent — covered by Task 1's normalization test.
- Unrecognized questions must return the fallback answer, never an empty reply or a crash — covered by Task 1's fallback test.
- Input containing `<script>` or `<img onerror=...>` must be rendered as literal text — covered by Task 2's no-`innerHTML` static assertion and manual check.
- Narrow/mobile viewports must keep the panel on-screen and the toggle reachable — covered by Task 2's CSS assertion and manual check.
- The custom cursor orb must follow chat controls, and Escape must close the panel and return focus to the toggle — covered by Task 2's selector assertions and manual check.

---

### Task 1: Knowledge core and intent matching

**Files:**
- Modify: `index.html` (insert `<script id="chatbot-core">` before the existing bottom script)
- Create: `tests/chatbot.test.js`

**Interfaces:**
- Consumes: nothing.
- Produces: `window.ChatBotCore.answerFor(input: string) -> string`, `window.ChatBotCore.quickReplies -> Array<{ label: string, question: string }>`, `window.ChatBotCore.knowledge -> object`.

- [ ] **Step 1: Write the failing core tests**

Create `tests/chatbot.test.js` using `node:test`, `node:assert/strict`, `node:fs`, and `node:vm`. Add a `loadCore()` helper that reads `index.html`, extracts the text inside `<script id="chatbot-core">...</script>`, runs it with `vm.runInNewContext(code, { window: {} })`, and returns `context.window.ChatBotCore`. Add tests that assert:
  - `answerFor("hello")` includes "Hi! I'm Ishtiak's assistant"
  - `answerFor("What skills do you use?")` includes "React", "Django", and "BanglaBERT"
  - `answerFor("tell me about your experience")` includes "Eutropia-IT" and "Nexora Geo Prime"
  - `answerFor("show me your projects")` includes "Our Burning Planet" and "Bizbot"
  - `answerFor("what is your cgpa?")` includes "3.9" and "University of Asia Pacific"
  - `answerFor("how can I contact you?")` includes "sabbirac75@gmail.com" and "+8801518962868"
  - `answerFor("can I download your cv?")` includes "Ishtiak_Ahmed_Sabbir.pdf"
  - `answerFor("are you available to hire?")` includes "available for work"
  - `answerFor("thanks!")` includes "You're welcome"
  - `answerFor("quantum physics")` includes "I'm not sure about that one"
  - `answerFor("")` includes "I'm not sure about that one"
  - `answerFor("<script>alert(1)</script>")` does not contain `"<script>"`
  - `quickReplies` is an array of exactly four objects with `label` and `question` string fields

- [ ] **Step 2: Run tests to verify they fail**

Run: `node --test tests/chatbot.test.js`
Expected: FAIL because the `<script id="chatbot-core">` block does not exist yet.

- [ ] **Step 3: Implement the core script**

In `index.html`, insert `<script id="chatbot-core">` immediately before the existing bottom `<script>`. Define a `knowledge` object with these exact intent ids and answer strings:
  - `greeting`: "Hi! I'm Ishtiak's assistant. Ask me about his skills, experience, projects, education, or how to get in touch."
  - `about`: "Ishtiak Ahmed Sabbir is a Computer Science & Engineering graduate (CGPA 3.9) from the University of Asia Pacific, focused on full-stack web development, interactive 3D experiences, and Bangla NLP research."
  - `skills`: "He works with Python, Java, C++, JavaScript, React, Django, Tailwind CSS, Three.js/R3F, GSAP, SQL, Git, and NLP models like BanglaBERT and XLM-RoBERTa."
  - `experience`: "He's currently in IT Support & Student Counselling at Nexora Geo Prime (Oct 2026 – present), previously a Backend Developer intern at Eutropia-IT (Feb – May 2026) and a teacher at SAFE School & College (2021 – 2022)."
  - `projects`: "Highlights include Our Burning Planet (3D interactive React/Three.js), a final-year Bangla multi-issue complaint classifier, a child care management system, campus network design, a Pac-Man game in OpenGL, a mini compiler, a smart irrigation system, a weather blog, and Bizbot, a Bangla business assistant."
  - `education`: "BSc in CSE from University of Asia Pacific (2026, CGPA 3.9), HSC in 2020 (GPA 4.78), SSC in 2018 (GPA 4.56)."
  - `contact`: "Email sabbirac75@gmail.com or call +8801518962868. He's based in Dhanmondi, Dhaka, Bangladesh."
  - `cv`: "You can download his CV from the Download CV button in the hero section: Ishtiak_Ahmed_Sabbir.pdf."
  - `hiring`: "Yes — he's available for work and usually replies within 24 hours. Use the Get In Touch section or email sabbirac75@gmail.com."
  - `thanks`: "You're welcome! Feel free to ask anything else."
  - `goodbye`: "Bye! Good luck with your project."
  - `fallback`: "I'm not sure about that one. Try asking about skills, experience, projects, education, contact, or the CV."

Each intent except `fallback` gets a `keywords` array using these terms (include singular/plural variants where listed):
  - `greeting`: hello, hi, hey, salam, assalamu alaikum
  - `about`: about, who, background, story, introduce
  - `skills`: skill, skills, tech, stack, technology, technologies, python, react, django, framework, languages, tools
  - `experience`: experience, work, worked, job, career, internship, intern, role, company
  - `projects`: project, projects, portfolio, built, build, created, burning planet, bizbot
  - `education`: education, degree, university, cgpa, bsc, hsc, ssc, school, college
  - `contact`: contact, email, phone, call, reach, address, location, where
  - `cv`: cv, resume, download
  - `hiring`: hire, hiring, available, availability, freelance, opportunity, collaborate
  - `thanks`: thanks, thank, appreciate
  - `goodbye`: bye, goodbye

`quickReplies` must be exactly:
  - `{ label: "Skills", question: "What skills do you have?" }`
  - `{ label: "Projects", question: "Tell me about your projects" }`
  - `{ label: "Experience", question: "Tell me about your experience" }`
  - `{ label: "Hire me", question: "Are you available to hire?" }`

Implement `answerFor(input)` as: normalize to lowercase, replace every character outside `a-z0-9` and whitespace with a space, collapse whitespace, trim; return the fallback for empty input; score each non-fallback intent by counting `normalized.includes(keyword)` hits (one point per matching keyword); return the answer of the highest-scoring intent, with declared order breaking ties; return the fallback when every score is zero. Assign the result to `window.ChatBotCore = { knowledge, answerFor, quickReplies }`. The block must not reference `document`.

- [ ] **Step 4: Run tests to verify they pass**

Run: `node --test tests/chatbot.test.js`
Expected: all tests PASS.

- [ ] **Step 5: Commit**

```bash
git add index.html tests/chatbot.test.js
git commit -m "feat: add offline chat knowledge core"
```

### Task 2: Widget markup, styling, and wiring

**Files:**
- Modify: `index.html` (`<style>` block, widget markup before the bottom scripts, existing bottom script)
- Create: `tests/chatbot-ui.test.js`

**Interfaces:**
- Consumes: `window.ChatBotCore.answerFor` and `window.ChatBotCore.quickReplies` from Task 1.
- Produces: no new API; DOM ids `chat-toggle`, `chat-panel`, `chat-messages`, `chat-input`, `chat-form`, `chat-close`.

- [ ] **Step 1: Write the failing UI contract tests**

Create `tests/chatbot-ui.test.js` using `node:test`, `node:assert/strict`, and `node:fs`. Read `index.html` and assert it contains:
  - `id="chat-toggle"`, `id="chat-panel"`, `id="chat-close"`, `id="chat-messages"`, `id="chat-input"`, `id="chat-form"`
  - `aria-expanded="false"` on the toggle and `role="dialog"` on the panel
  - `.chat-chip` quick-reply buttons rendered from `ChatBotCore.quickReplies`
  - a call to `ChatBotCore.answerFor` in the existing bottom script
  - `textContent` used when appending chat messages
  - a `.chat-toggle` CSS rule and `max-width: min(360px, calc(100vw - 2rem))` (or equivalent `width: min(...)`) for the panel
  - `.chat-toggle, .chat-panel, .chat-chip, .chat-send, #chat-input` in the pointer-fine `cursor: none` selector list, and the same selectors in the cursor orb hover query string
  - no occurrences of `localStorage`, `sessionStorage`, `fetch(`, or `XMLHttpRequest`

- [ ] **Step 2: Run tests to verify they fail**

Run: `node --test tests/chatbot-ui.test.js`
Expected: FAIL because the widget markup and wiring are not present.

- [ ] **Step 3: Add CSS and markup**

In the existing `<style>` block, add styles for `.chat-toggle`, `.chat-panel`, `.chat-header`, `.chat-messages`, `.chat-message.user`, `.chat-message.bot`, `.chat-chip`, `.chat-form`, `.chat-send`, and `.chat-input`. Use the existing `brand-pink`/`brand-purple` gradient, dark card background, rounded corners, and soft shadow. Fix the toggle at `bottom: 1.25rem; right: 1.25rem; z-index: 60`; fix the panel at `bottom: 5rem; right: 1.25rem; z-index: 60`, hidden until `.is-open`; cap its width at `min(360px, calc(100vw - 2rem))` and its height at `min(70vh, 560px)`. Include an inline robot/spark SVG in the toggle. Insert the markup before the bottom scripts: toggle button, dialog panel with header/close button, message list seeded with one bot greeting, quick-reply chip container, and a form with text input and send button. Include `aria-label`/`aria-controls`/`aria-expanded`/`role="dialog"` attributes as asserted by the tests.

- [ ] **Step 4: Wire the widget in the existing bottom script**

Extend the existing script with: element lookups; `openChat()` / `closeChat()` that toggle `.is-open`, `aria-expanded`, and `aria-hidden` and move focus between input and toggle; a `sendMessage(text)` function that appends a user message, calls `ChatBotCore.answerFor(text)`, appends the bot reply, scrolls the message list to the bottom, and never inserts untrusted text as HTML; chip click handlers that send `quickReplies[i].question`; a form submit handler that prevents default, ignores empty input, clears the field, and sends the typed text; an Escape key handler that closes the panel. Add the new control selectors to both the pointer-fine `cursor: none` CSS list and the `querySelectorAll` string inside the cursor orb block.

- [ ] **Step 5: Run all tests to verify they pass**

Run: `node --test tests/`
Expected: all core and UI contract tests PASS.

- [ ] **Step 6: Manual verification**

Open `index.html` in a browser at desktop and mobile widths. Confirm: toggle opens/closes the panel; greeting and chips produce the expected answers; typing `"What skills do you use?"` produces the skills answer; `"quantum physics"` produces the fallback; typed HTML appears as literal text; Enter sends; Escape closes and focus returns to the toggle; the custom cursor orb enlarges over chat controls; no network requests or stored data appear in DevTools.

- [ ] **Step 7: Commit**

```bash
git add index.html tests/chatbot-ui.test.js
git commit -m "feat: add offline portfolio chat widget"
```
