# AGENTS.md: peace — card games with friends in the browser

Instructions for AI coding agents (Claude Code, Codex, Cursor, Copilot and others) working in this repository. People can read it too.

## What this is
Andar Bahar, Dragon Tiger and more, on phone or laptop, no app and no sign-up. Solo mode works offline; online rooms use Firebase.

## Stack
Plain HTML, CSS, JavaScript, hand-drawn SVG cards. Firebase Realtime Database for rooms (`database.rules.json`).

## Run it
```bash
python3 -m http.server 8000
```

## Deploy
GitHub Pages via `.github/workflows`. Firebase setup steps are in SETUP.md.

## Layout
- `.github/`: GitHub Actions (build / deploy)
- `assets/`: images, fonts and other assets
- `css/`: stylesheets
- `dev/`: development helpers
- `js/`: JavaScript modules

## Project rules
- New games reuse the shared cards, rooms, store and betting engine (see `.claude/skills/add-peace-game`).
- Play money only. No real-money features.

## Owner rules (same in every one of Pankaj's repos)

### Git identity: hard rule
- Author every commit as the owner only:
  ```bash
  git config user.name "pankqx"
  git config user.email "pankqx@gmail.com"
  ```
- Never commit with `17rhytms@gmail.com` or any other email.
- No `Co-Authored-By` lines, no "Generated with ..." lines, no AI or tool names and no session links in commit messages, PR titles or PR descriptions.
- Small commits with plain messages that say what changed. Never push a broken build to `main`.

### Safety
- Never commit secrets: `.env` files, API keys, tokens, service-role keys, passwords. Keep `.env.example` (if any) up to date with the names only.
- Do not commit `node_modules/`, build output, caches or editor junk.
- Do not add a dependency without saying what it does and why it is needed.

### Working with Pankaj
- Pankaj rebuilds and extends these projects himself with his private build guides. When he asks how something works or asks for help with a step, explain it in plain English and give a hint first. Write the full solution only when he asks for it.
- Prefer readable code over clever code. Add a short comment where the reason is not obvious.
- Update the README when setup or behaviour changes.
