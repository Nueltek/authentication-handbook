# The Authentication Handbook

**A single, opinionated, production-grade architecture for building secure authentication — from schema to shipping.**

Most authentication content online is a list of options. This isn't. It specifies **one** complete architecture, end to end, and explains why every decision was made — no "pick one of these" anywhere. Built to be read cover to cover by a developer, or fed chapter-by-chapter into an AI coding assistant as grounding context.

Free to use, free to share. No email wall.

---

## 📘 Editions

| Edition | Stack | Pages | Download |
|---|---|---|---|
| **Original** | Node.js, TypeScript, Fastify, PostgreSQL, Redis | 52 | [`pdf/The-Authentication-Handbook.pdf`](./pdf/The-Authentication-Handbook.pdf) |
| **PHP & MongoDB Edition** | Core PHP, MongoDB, Redis | 64 | [`pdf/The-Authentication-Handbook-PHP-MongoDB-Edition.pdf`](./pdf/The-Authentication-Handbook-PHP-MongoDB-Edition.pdf) |

Both editions cover the same architecture and chapter structure — only the implementation language and database change. The PHP/MongoDB edition additionally covers **NoSQL injection prevention** (a PHP+MongoDB-specific risk) and a from-scratch approach to **tenant isolation**, since MongoDB has no Row-Level Security equivalent.

---

## 📖 What's Inside

- Architecture & threat model
- Database schema (with ER diagrams) and pending-registration design
- Email verification: OTP (primary flow) and verification links
- Password authentication & policy
- Session management, refresh token rotation, cookie configuration
- Password reset, change email, change password flows
- Multi-factor authentication: TOTP & passkeys (WebAuthn)
- Logout, session revocation, device management
- Rate limiting — with exact production numbers, not vague advice
- Bot protection, audit logging, security headers
- CSRF, XSS, injection prevention (SQL / NoSQL), timing attacks
- Secure password hashing, OTP generation, token generation
- File upload authentication
- RBAC & permissions, multi-tenant isolation
- Full API endpoint specification
- Error handling, testing strategy, common mistakes
- Production deployment checklist
- OWASP ASVS / Top 10 mapping
- Final pre-ship security checklist

---

## 🤖 Using This With an AI Coding Assistant

Each chapter is self-contained enough to paste directly into Claude, ChatGPT, or any coding agent as grounding context. For best results:

1. Paste the relevant chapter(s) for the feature you're building (e.g. Chapter 4 + 25 for OTP flows).
2. Ask your assistant to implement against the spec exactly — the numbers, table names, and endpoint shapes are meant to be used as-is.
3. Cross-check generated code against the "Must" and "Warn" callouts in each chapter before shipping.

---

## ✅ Who This Is For

- Developers building authentication from scratch and want a single source of truth instead of twenty conflicting tutorials.
- Teams who want a documented, defensible security baseline to review new auth code against.
- Non-coders/vibe coders using AI assistants who want their generated auth system to follow a coherent, secure architecture.

---

## 📄 License & Use

Released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) — free for personal and commercial use, including as grounding context for AI coding assistants. Attribution to the author is appreciated but not required for implementation use.

---

## ✍️ Author

**Ogadirimma Emmanuel Uche**
Nueltek Global Resources
📧 contact@nueltekglobalresources.com
💻 [github.com/nueltek](https://github.com/nueltek)

---

## 💬 Feedback

Found an error, have a suggestion, or want a chapter expanded? Open an [issue](../../issues) — this is a living document and updates are welcome.

If this handbook helped you ship something, a ⭐ on the repo is always appreciated.
