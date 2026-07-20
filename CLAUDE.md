# Project Conventions

Guidelines for developing this Frontend AI Engineering capstone. Follow these conventions when writing, reviewing, or refactoring code.

## Tech Stack

| Layer | Technologies |
| --- | --- |
| Runtime | Node.js 18+ |
| Language | JavaScript (ES modules) |
| Version Control | Git |
| Tooling | Cursor |

Document new libraries (framework, AI SDK, styling, testing) in `README.md` when they are added.

## Architecture Principles

- **Separation of concerns** — UI components render; hooks manage state; services handle API calls.
- **Single responsibility** — One component, hook, or function should do one thing well.
- **Progressive complexity** — Start simple; extract abstractions only when patterns repeat.
- **User-first AI UX** — Every AI interaction must have clear loading, success, error, and empty states.

## Folder Structure

```
src/
├── components/     # Presentational and composite UI components
├── hooks/          # Custom hooks (AI streaming, form state, etc.)
├── services/       # API clients and AI provider integration
├── utils/          # Pure helpers with no side effects
└── constants/      # Shared config, enums, and static values
```

| Directory | Responsibility |
| --- | --- |
| `components/` | JSX/rendering, user events, layout — minimal business logic |
| `hooks/` | Reusable stateful logic shared across components |
| `services/` | HTTP calls, streaming parsers, request/response mapping |
| `utils/` | Formatting, validation, token counting, etc. |

Do not call AI APIs directly from components. Route all provider communication through `services/`.

## JavaScript Style

- Use **ES modules** (`import` / `export`); avoid CommonJS unless required by tooling.
- Prefer **`const`** by default; use **`let`** only when reassignment is necessary.
- Use **arrow functions** for callbacks and short handlers; named functions for top-level exports.
- Use **async/await** over raw `.then()` chains for readability.
- Destructure props and function parameters when it improves clarity.
- Avoid magic numbers and strings — extract to named constants in `constants/` or at the top of the file.
- Keep functions under ~40 lines; split larger logic into helpers or hooks.

### Naming

| Kind | Convention | Example |
| --- | --- | --- |
| Components | PascalCase | `ChatMessage.jsx` |
| Hooks | camelCase, `use` prefix | `useStreamingResponse.js` |
| Services | camelCase | `aiClient.js` |
| Utils | camelCase | `formatTimestamp.js` |
| Constants | SCREAMING_SNAKE_CASE | `MAX_PROMPT_LENGTH` |
| Event handlers | `handle` prefix | `handleSubmit`, `handleStreamChunk` |
| Boolean variables | `is` / `has` / `should` prefix | `isLoading`, `hasError` |

## Component Guidelines

- Components should be **small and composable** — split when a file exceeds ~150 lines or handles multiple concerns.
- Keep **presentation separate from data fetching** — pass data and callbacks via props; fetch in hooks or parent containers.
- Always handle these UI states for AI-driven views:
  - **Idle** — ready for input
  - **Loading** — request in flight or stream starting
  - **Streaming** — partial response arriving
  - **Success** — complete response rendered
  - **Error** — user-friendly message with recovery option (retry, edit prompt)
  - **Empty** — no data yet; guide the user on next steps
- Disable submit buttons while a request is in progress to prevent duplicate calls.
- Use semantic HTML (`button`, `form`, `main`, `section`) and meaningful `aria-*` attributes where needed.

## AI Integration Guidelines

### API & Services

- Centralize all AI provider logic in `services/` (e.g. `aiClient.js`, `streamParser.js`).
- Never hardcode API keys, model names, or endpoints — read from environment variables.
- Validate and sanitize user prompts before sending to an API (length limits, trim whitespace, reject empty input).
- Map provider-specific responses to **internal app shapes** in the service layer so components stay provider-agnostic.

### Streaming

- Prefer streaming for chat and long-form generation when the provider supports it.
- Append chunks incrementally to UI state; avoid re-rendering the entire message history on every token.
- Handle stream interruption gracefully — show partial content and offer retry.
- Clean up subscriptions, abort controllers, and readers in hook cleanup functions (`useEffect` return or equivalent).

### Error Handling

- Catch errors at the service boundary; return structured results `{ data, error }` or throw typed errors hooks can handle.
- Display **actionable** error messages to users — not raw API error bodies or stack traces.
- Log detailed errors to the console in development only; never expose secrets in logs or UI.

### Prompt & Response UX

- Show character or token guidance when prompts have limits.
- Preserve user input on failure so they can edit and resubmit.
- Clearly distinguish user messages from AI responses in the UI.
- Support copy-to-clipboard for AI output when appropriate.

## State Management

- Colocate state as close to where it is used as possible.
- Extract shared AI state (conversation history, streaming status) into custom hooks under `hooks/`.
- Avoid duplicating the same fetch logic across components — one hook or service per AI workflow.
- Reset or clear state explicitly when starting a new conversation or session.

## Security

- Store API keys in `.env` — never commit `.env` or hardcode secrets in source files.
- Prefix client-exposed env vars per framework conventions (e.g. `VITE_`, `NEXT_PUBLIC_`) and expose only what the browser needs.
- Prefer a backend proxy or server route for sensitive keys when the architecture allows it.
- Do not send unnecessary user data to AI providers; minimize PII in prompts.

## Git & Commits

Follow [Conventional Commits](https://www.conventionalcommits.org/):

```
feat: add streaming chat hook
fix: prevent duplicate submit on slow responses
docs: update README setup steps
refactor: extract aiClient from ChatPanel
test: add prompt validation unit tests
```

- Keep commits **atomic** — one logical change per commit.
- Write commit messages in the **imperative mood** ("add", not "added").
- Do not commit `node_modules/`, `.env`, build output (`dist/`), or IDE-specific files.

## Testing

- Write tests for **utils**, **services**, and **hooks** with deterministic logic first.
- Mock AI provider calls in tests — never hit live APIs in unit tests.
- Test edge cases: empty prompts, network failures, aborted streams, and malformed responses.
- Name test files to match the module under test (e.g. `formatTimestamp.test.js`).

## Documentation

- Update `README.md` when setup steps, scripts, or dependencies change.
- Add brief JSDoc comments on exported functions and hooks that are non-obvious.
- Document environment variables and their purpose when adding new ones.
- Note breaking changes in commit messages or README when they affect collaborators.

## Code Review Checklist

Before considering a change complete, verify:

- [ ] Loading, error, and empty states are handled
- [ ] No secrets or API keys in source code
- [ ] AI logic lives in `services/` or `hooks/`, not scattered in components
- [ ] Stream and async cleanup is implemented
- [ ] Code is readable without excessive comments
- [ ] Naming follows conventions above
- [ ] Commit message follows Conventional Commits

## What to Avoid

- Calling AI APIs directly inside UI components
- Ignoring loading or error states for async AI calls
- Committing `.env` files or credentials
- Over-abstracting before a pattern appears twice
- Displaying raw provider error JSON to end users
- Blocking the UI thread with synchronous heavy processing
