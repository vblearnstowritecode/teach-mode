# AGENT_REPLICATE.md — Teach Mode

Exact instructions to install, load, and modify the `teach-mode` pi extension.

## 1. Prerequisites

- [`pi`](https://pi.dev) coding agent CLI (`@earendil-works/pi-coding-agent`).
- Node.js / TypeScript runtime supported by `pi`.

## 2. Install or Run Ephemerally

Install permanently from GitHub:
```bash
pi install git:github.com/vblearnstowritecode/teach-mode
```

Try in a single session without installing:
```bash
pi -e git:github.com/vblearnstowritecode/teach-mode
```

Local development (clone and load local path):
```bash
git clone https://github.com/vblearnstowritecode/teach-mode.git
pi -e ./teach-mode
```

No environment variables or build step are required (`pi` loads TypeScript extensions directly via `package.json`'s `"pi": { "extensions": ["./extensions"] }`).

## 3. Usage & Verification

Inside a `pi` session:
```text
/teach on     # enables TEACH MODE ("🟢 TEACH MODE enabled")
/teach off    # disables TEACH MODE ("⚪ TEACH MODE disabled")
/teach        # toggles TEACH MODE
```

Verification check:
1. Run `/teach on` and confirm the UI notification shows `🟢 TEACH MODE enabled`.
2. Send a technical prompt and confirm pi replies with one short idea at a time and pauses before moving on.
3. Run `/teach off` and confirm normal responses resume.

## 4. Key File Map

- `package.json` — Declares `"type": "module"`, peer dependency `@earendil-works/pi-coding-agent`, and extension entry `"pi": { "extensions": ["./extensions"] }`.
- `extensions/teach.ts` — Registers the `/teach` command (with `on`/`off` argument completions) and a `before_agent_start` handler that appends `TEACH_MODE_TEXT` to `event.systemPrompt` while `teachMode` is enabled.
