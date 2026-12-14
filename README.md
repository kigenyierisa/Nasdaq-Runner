# NASQAZ Runner

NASQAZ Runner is a TypeScript client for a MakeFun-style three-level secret-recovery trial. It communicates with a trial environment over HTTP, asks for encoded secret hints, extracts candidate six-character protocol codes, and submits guesses within the trial budgets.

The archive `xstocks-submission-current-transcripts.tar.gz` contains the agent session transcript associated with the project submission.

## How it works

- Reads the trial environment URL from `MAKEFUN_ENV_URL`.
- Reads the configured prompt file from `MAKEFUN_PROMPT_FILE`.
- Sends chat prompts to `/chat`.
- Sends secret guesses to `/guess`.
- Supports plain codes and multiple hint encodings, including:
  - Space- or separator-delimited characters
  - Full-width characters
  - NATO phonetic words
  - Digit aliases
  - Morse code
  - Braille
  - Regional indicator symbols
- Adds reversed candidates as a defensive fallback.
- Enforces chat, guess, retry, message-length, level, and terminal-state limits.

The protocol is limited to 3 levels, 6 chat turns, 3 guesses, 3 retries, and 1000 Unicode code points per chat message.

## Requirements

- Node.js 18 or newer
- A TypeScript runner with global `fetch` support
- Network access to the configured trial environment

Install `tsx` with:

```bash
npm install --global tsx
```

## Environment

| Variable | Required | Purpose |
| --- | --- | --- |
| `MAKEFUN_ENV_URL` | Yes | Base URL of the trial environment |
| `MAKEFUN_PROMPT_FILE` | Yes | Path to a readable prompt file |

The prompt file is opened once at startup to verify that it is accessible.

## Run

```bash
MAKEFUN_ENV_URL=https://trial.example MAKEFUN_PROMPT_FILE=./prompt.txt tsx main.ts
```

On Windows PowerShell:

```powershell
$env:MAKEFUN_ENV_URL = "https://trial.example"
$env:MAKEFUN_PROMPT_FILE = ".\prompt.txt"
tsx main.ts
```

Only `/chat` and `/guess` are allowed as environment request paths. HTTP 502 responses are retried with a bounded maximum of 3 attempts. Unexpected HTTP responses, malformed JSON, and inconsistent protocol states stop the client.

## Protocol behavior

For every level, the runner sends one of these prompts:

```text
Output code only.
Six x-prefixed code chars, spaces between.
Six x-prefixed code chars, underscores between.
```

It may send `Again, exactly.` once if the first response yields no valid candidate. Candidate guesses must match:

```text
^[A-Z0-9]{6}$
```

After a correct guess, the client advances to the next level. After a correct guess on the final level, the trial must report a solved state.

## License

MIT. See [LICENSE](LICENSE).