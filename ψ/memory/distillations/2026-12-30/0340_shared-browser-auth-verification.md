# Nightly Distillation — 2026-12-29

## Read-only authentication checks
- Probe a shared browser session with `https://www.facebook.com/me` once and classify as signed out if redirected to the login page, even when a remembered-profile option is shown.
- Treat the session as signed in only when redirected to a profile surface with edit/post affordances visible.
- Never click a remembered profile, enter credentials, log out, switch profiles, post, or send messages during verification.

## Shared-login rollout guardrails
- Back up the previous browser session state before replacing it with a shared login.
- Because a shared login can invalidate or be invalidated across multiple browser profiles, validate with one passive probe and stop/escalate if a login page appears rather than retrying or mutating authentication.
- Report only the minimum authentication outcome and account label to the authorized requester; do not copy chats, notifications, or unrelated account data.
