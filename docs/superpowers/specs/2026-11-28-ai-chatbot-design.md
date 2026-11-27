# Portfolio AI Chat Assistant — Short Design

## Intent

Add a small, AI-style chat assistant to `index.html` so portfolio visitors can ask about Ishtiak (background, skills, experience, projects, education, contact) without hunting through the page. It should feel like part of the existing pink/purple portfolio, not a third-party widget.

## Goals

- Floating chat button and expandable panel, styled with the site's existing `brand-pink` / `brand-purple` palette.
- Free-text input plus quick-reply chips for the most common questions.
- Answers generated entirely in the browser from a fixed JavaScript knowledge object derived from the current page content.
- Graceful fallback with suggestions when a question isn't recognized.
- Keyboard usable (Enter to send, Escape to close), accessible labels, and usable on mobile.
- Works when the file is opened locally or hosted as a static site, with no build step.

## Non-goals

- Real LLM / API calls, API keys, network requests.
- Database, localStorage, chat history persistence, analytics, or lead capture.
- Automatic knowledge updates from the DOM, multiple languages, or fancy NLP models.

## Constraints

- Everything lives in the single existing `index.html` (Tailwind CDN is the only dependency).
- Conversation state exists in memory only and is lost on refresh — this is intentional.
- The page hides the native cursor on fine pointers and animates a custom cursor orb; new chat controls must be included in both the `cursor: none` rule list and the orb's hover-target selector list.
- Widget stacking must sit above the `z-50` navbar but below the `z-9999` cursor orb.
- User-supplied text must be inserted with `textContent`, never `innerHTML`.

## Approaches

1. **Fixed knowledge + keyword matching (chosen).** A `knowledge` object in a new `<script>` block, with intent rules that score user text against synonym lists (e.g. `skills`, `tech stack`, `what do you use` → skills answer). Quick-reply chips send known intents directly. Predictable, zero dependencies, easy to extend; facts are duplicated from the HTML and must be updated by hand if the CV changes.
2. **Read answers from the page DOM.** Intents map to selectors such as `#skills` or `#contact`. No duplicated facts, but brittle against markup changes and replies can be long blocks of raw text.
3. **Guided button-only menu.** Tap through "About / Work / Hire me". Least code and most reliable, but doesn't feel like a chat.

Approach 1 was chosen for its balance of natural feel and simplicity.

## Decided How

- One new `<script>` block appended near the existing script at the end of `<body>`; supporting CSS added to the existing `<style>` block.
- Knowledge object holds short answers for: greeting, about, skills, experience, projects (with a few named project highlights), education, contact, CV/download, availability/hiring, thanks/goodbye, and fallback.
- Matcher lowercases input, strips punctuation, and uses simple keyword/synonym scoring with a highest-score-wins rule; ties and zero scores fall back to suggestions.
- Widget markup: fixed bottom-right toggle button, panel with header, scrollable message area, quick-reply chip row, text input, and send button.
- Messages are rendered as plain text; bot replies can include simple link anchors only when they come from the fixed knowledge object, never from user input.
- All replies in English (matching the page); a couple of Bangla greeting aliases are optional polish, not a requirement.

## Left to the Builder

- Exact answer copy and the final synonym lists.
- Implementation plan and step-by-step edits to `index.html`.
- Manual verification in a browser at desktop and mobile widths, including the custom cursor orb and keyboard behavior.
