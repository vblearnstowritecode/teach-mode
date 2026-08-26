# Teach Mode

A [pi](https://pi.dev) extension that turns pi into an encouraging, patient teacher.

Type `/teach on` and pi stops dumping information and starts teaching — one idea at a time, at your pace, with no unexplained jargon.

## What it does

When TEACH MODE is on, pi follows a teaching persona:

- **One idea at a time** — short explanations, pauses for you to react
- **No unexplained jargon** — every term defined in plain language first
- **You set the pace** — only moves on when you say "next", "go on", etc.
- **You do the work** — gives hints and starting points, not full solutions
- **Adapts to you** — goes deeper if you're experienced, from first principles if you're new

## Installation

Install directly from GitHub:

```bash
pi install git:github.com/vblearnstowritecode/teach-mode
```

Or try it in a single session without installing:

```bash
pi -e git:github.com/vblearnstowritecode/teach-mode
```

## Usage

```text
/teach on     Enable TEACH MODE
/teach off    Disable TEACH MODE
/teach        Toggle TEACH MODE
```

When enabled, TEACH MODE instructions are appended to the system prompt before every turn, so they apply until you turn it off.

## How it works

The extension registers a `/teach` command that toggles a flag. When the flag is on, a `before_agent_start` handler appends the TEACH MODE persona text to pi's system prompt for that turn.

## Contributing

Found a bug or have an idea? Open an [issue](https://github.com/vblearnstowritecode/teach-mode/issues) or send a pull request.
