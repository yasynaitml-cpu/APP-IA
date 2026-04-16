# Repository Instructions

This repository already has an existing mobile interface.

## Product Direction

- Reuse and adapt the current UI instead of rebuilding the app from scratch.
- Keep the app focused on AI voice calling only.
- Preserve a simple, premium, modern experience.
- Avoid unnecessary screens, flows, or extra product sections.
- Prioritize low-latency voice interaction and fast perceived response time.

## Frontend Rules

- Use JavaScript only.
- Use Expo Router for navigation and screen structure.
- Keep the interface in French.
- Prefer incremental UI changes over large redesigns.
- Keep the app runnable after every task.

## Backend And Security Rules

- Never hardcode any OpenAI API key.
- Always use `OPENAI_API_KEY` from environment variables.
- Create backend routes only on the server side.
- Do not expose the real OpenAI key in the mobile app.
- Keep backend integrations minimal, clear, and easy to maintain.

## Working Style For Codex

- Inspect the existing codebase before changing architecture or UI structure.
- Reuse existing screens, components, and styling where possible.
- Optimize for simple voice flow: start call, listen, respond, end call.
- Prefer changes that improve responsiveness, clarity, and maintainability.
- After each task, clearly explain what changed, which files changed, and why.
