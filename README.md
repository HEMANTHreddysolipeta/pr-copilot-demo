# PR Copilot demo

A small shop backend used to demo [PR Copilot](https://github.com/HEMANTHreddysolipeta/pr-copilot), an agentic AI pull-request reviewer.

Open pull requests to see it at work:
- The bot posts a multi-agent review (triage → specialists → adversarial verifier) with inline comments.
- Comment `@prcopilot <question>` to chat with it; it investigates with tools (code search, tests, scanners).
- Ask it for a fix, then `/approve <token>` (write access only) to have it open a fix PR. It never merges.
