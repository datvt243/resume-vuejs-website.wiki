# Roadmap & Known Issues

> Built from the real state of [GitHub Issues](https://github.com/datvt243/resume-vuejs-website/issues) as of 2026-09-27, not from a static checklist — re-check issue state before trusting an old copy of this page.

## Shipped

- [x] Initial hardening pass — critical/high/medium/low bugs & security fixes (#1–#54, #64)
- [x] Migrate API URL to environment variables (#6)
- [x] CI/CD pipeline via GitHub Actions (#16, #20)
- [x] Test coverage with Vitest (#7) — 96%+ for `stores`/`composables`/`utilities` + `VeeForm.vue`
- [x] Migrate JS → TypeScript, core (#13) — a few `.js` files remain by design
- [x] Dark mode toggle (#62)
- [x] Export CV to PDF / print page (#55)
- [x] Public CV link — read-only share view (#56)
- [x] Manual drag-and-drop reorder for Education/Experience/Project (#57)
- [x] Avatar upload (#58)
- [x] Profile-completion progress bar on Dashboard (#59)
- [x] Duplicate a data item (#60)
- [x] Forgot password / reset password (#61)
- [x] Account settings page (#63)
- [x] Vanity slug for the public share link (#117)
- [x] CV theme/template picker for PDF export & public page (#119)
- [x] QR code for the public share-link (#121)
- [x] Migrate Bootstrap → Tailwind CSS (#123)
- [x] Application tracker — track where a CV was submitted (#118)
- [x] JWT httpOnly-cookie migration, replacing `localStorage` token storage (#8)
- [x] Multi-profile CV — named subsets with their own share-link/PDF export (#116)

## Open

| Issue | Description | Status |
|---|---|---|
| [#120](https://github.com/datvt243/resume-vuejs-website/issues/120) | Import CV from a PDF file or LinkedIn export | Blocked — backend has a LinkedIn-export-ZIP parsing endpoint on `staging` (not yet released to production), and PDF text-extraction/parsing doesn't exist on the backend at all yet |
| [#122](https://github.com/datvt243/resume-vuejs-website/issues/122) | AI-assisted CV content suggestions (ATS optimization) | Needs further scoping/discussion before implementation — flagged by the issue itself as not ready to build from as-is |

Full, always-current backlog: [GitHub Issues](https://github.com/datvt243/resume-vuejs-website/issues).

---

See also: [Getting Started](Getting-Started) · [Architecture](Architecture) · [Contributing & Release Process](Contributing)
