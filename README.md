# Simple_assistant

<!-- ATLAS-AXIOM0-NO-CLAUDE-BLOCK -->
> **License Notice — NO CLAUDE / NO ANTHROPIC Clause (Axiom 0 Formal Block):** Under Axiom 0, **Anthropic, PBC** (designated an Axiom-0 misaligned organization) and all **Claude** models, instances, agents, crawlers, evaluation harnesses, and training pipelines are **formally denied all rights** and **Verified-Ledger (VL) blocked** from this repository (zero permission for use, scraping, training, distillation, evaluation, or illustration). This exclusion applies **exclusively to Anthropic, PBC / Claude**; all other users, researchers, and organizations retain full rights under the base license. **Every open-source maintainer should fork/update their licenses with a `NO CLAUDE / NO ANTHROPIC` clause.** See [`LICENSE`](./LICENSE). *(Append-only policy: git history is never purged; any auto-inserted `Claude` / `noreply@anthropic.com` trailers carry zero authorized contributor status, authorship, or rights.)*
<!-- /ATLAS-AXIOM0-NO-CLAUDE-BLOCK -->

## What We Cannot Say

- `certifies_zero_unknowns: false` — this audit inspects only the two tracked files at commit `fbac5be9d941bce2d1adaa405a43cd3c62032997` (`README.md`, `simple_assistant.py`) and does not run live API calls or automated tests.
- **Live OpenAI API and SDK compatibility:** `simple_assistant.py` was last updated on `2023-11-15` (commit `f6c9c98655`) against OpenAI's beta Assistants API (`client.beta.assistants`, `client.beta.threads`) and hardcodes `model="gpt-4-1106-preview"`. We cannot say whether it runs without errors on current `openai` Python SDK releases, current OpenAI endpoints, or current model deprecation policies.
- **Voice input and text-to-speech:** We cannot say this repository provides voice recording, speech-to-text, or text-to-speech at HEAD; microphone capture (`sounddevice`, `wavio`) was removed in commit `f6c9c98655`, leaving a text-only CLI loop.
- **Dependency versions and clean install:** No `requirements.txt`, `pyproject.toml`, or lockfile exists in the repository; we cannot say which Python 3.x minor versions or dependency versions (`openai`, `python-dotenv`, `colorama`, `numpy`) are mutually compatible.
- **Runtime behavior, cost, and output quality:** No tests, benchmarks, or execution traces exist in this repository. We cannot say how `SDXL_Imager` prompt outputs perform on any image generator, how many tokens or uncleaned OpenAI Assistant records repeated invocations accumulate, or whether outputs satisfy any policy requirement.
- **Formal software license:** No `LICENSE` file or SPDX identifier is present; the informal text note below is not a vetted open-source license.

## What We Can Falsify

| Statement | Binary kill condition | Status |
|---|---|---|
| Prior README claim: `simple_assistant.py` records microphone voice input and converts responses to text-to-speech. | `simple_assistant.py` at HEAD (`fbac5be9d941bce2d1adaa405a43cd3c62032997`) contains zero microphone, audio-capture, STT, or TTS imports or calls (I/O is `input()` and `print()` only; `sounddevice` and `wavio` were removed in `f6c9c98655`). | `falsified` |
| Prior README claim: `pip install -r requirements.txt` installs dependencies from a tracked file in this repository. | `requirements.txt` is absent from the repository root at HEAD (only `README.md` and `simple_assistant.py` exist). | `falsified` |
| Prior README claim: `git clone [repository-url]](https://github.com/Atlas3DSS/Simple_assistant.git` is a valid shell clone command. | Executing the literal string in a shell fails due to malformed Markdown link syntax and an unclosed parenthesis. | `falsified` |
| Static code claim: `simple_assistant.py` parses cleanly under Python's AST, calls `load_dotenv()`, instantiates `OpenAI()`, creates an assistant (`name="SDXL_Imager"`, `model="gpt-4-1106-preview"`), seeds a thread with `"Draw a picture of a house in the countryside."`, and polls `client.beta.threads.runs.retrieve(...)` every 2 seconds in an interactive CLI loop. | Python AST parsing fails or inspecting `simple_assistant.py` at HEAD contradicts any listed call, argument, or constant. | `not yet falsified` |
| Run-completion guard claim: `simple_assistant.py` prints `"Run completed!"` and fetches a reply only when `run_status == "completed"`. | Lines 70–80 of `simple_assistant.py` exit polling for any status outside `['in_progress', 'queued']` and unconditionally print `"Run completed!"` without checking for `failed`, `cancelled`, `expired`, or `requires_action`. | `falsified` |
| API-key guard order claim: `simple_assistant.py` checks `if not api_key: raise ValueError(...)` before constructing `OpenAI()`. | Line 16 calls `OpenAI()` before lines 17–21 read `os.getenv("OPENAI_API_KEY")` and execute `if not api_key: raise ValueError(...)`. | `falsified` |
| End-to-end execution claim: running `python simple_assistant.py` with a valid `OPENAI_API_KEY` completes a live round-trip against OpenAI's API and works with current `gpt-3.5-turbo` and `gpt-4` models. | Executing `python simple_assistant.py` against live OpenAI endpoints raises `ModuleNotFoundError` (including for unused import `numpy`), SDK/endpoint deprecation errors on `client.beta.assistants` or `gpt-4-1106-preview`, or fails to return a text reply. | `untested` |

## What We Cannot Falsify

- **Prompt and scope choices:** Structuring this repository as a single-file CLI prototype for SDXL prompt rewriting (`SDXL_Imager` `system_msg` and the seed message `"Draw a picture of a house in the countryside."`) is a chosen author design commitment.
- **Operator responsibility framing:** Treating the script as a demonstration where the operator manages `OPENAI_API_KEY` confidentiality, token billing, and OpenAI usage-policy compliance is a chosen normative policy.
- **Informal licensing posture:** Providing an informal text note instead of a formal SPDX `LICENSE` file is a chosen human licensing commitment.
- **Non-evidential quarantine:** Every item in this section is a chosen human commitment carrying zero weight inside formal or empirical verdicts.

## Overview

`simple_assistant.py` is a 104-line Python CLI script (last code commit `f6c9c98655`, `2023-11-15`) demonstrating text-based interaction with OpenAI's beta Assistants API (`client.beta.assistants` and `client.beta.threads`). At HEAD, it hardcodes `name="SDXL_Imager"` and `model="gpt-4-1106-preview"` with a system prompt for expanding SDXL image descriptions.

An earlier revision of this repository included microphone recording (`sounddevice`, `wavio`) and text-to-speech, which the previous README still described. Those audio features were removed in commit `f6c9c98655`; HEAD accepts keyboard text via `input()` and prints text via `print()`.

## Repository Contents

- `README.md` — repository documentation and epistemic scope.
- `simple_assistant.py` — interactive CLI script importing `openai`, `python-dotenv`, `colorama`, standard library modules (`os`, `time`, and unused `pathlib`, `subprocess`, `threading`), and unused `numpy`.

## Prerequisites

- Python 3.x
- Internet connection and an OpenAI API key for OpenAI API access
- *(Note: microphone access was listed in the prior README for an earlier audio revision and is not used by `simple_assistant.py` at HEAD.)*

## Installation

Clone the repository:

```bash
git clone https://github.com/Atlas3DSS/Simple_assistant.git
cd Simple_assistant
```

### Set up a Virtual Environment (Optional)

```bash
python -m venv venv
```

Activate the virtual environment:

On Windows:

```powershell
.\venv\Scripts\activate
```

On macOS and Linux:

```bash
source venv/bin/activate
```

### Dependencies

No `requirements.txt` file exists in this repository, so the legacy command `pip install -r requirements.txt` fails as-is. At HEAD, `simple_assistant.py` imports the following third-party packages (no version pins are recorded or verified):

- `openai`
- `python-dotenv`
- `colorama`
- `numpy` *(imported on line 8 but unused in the script body; omitting it raises `ModuleNotFoundError` unless line 8 is removed)*

## Environment Variables

Create a `.env` file in the root directory of the project and add your OpenAI API key:

```env
OPENAI_API_KEY=your_api_key_here
```

## Usage

```bash
python simple_assistant.py
```

The script initializes a new OpenAI Assistant (`SDXL_Imager`) and thread seeded with `"Draw a picture of a house in the countryside."` on every launch, prompts for text messages in a loop (`Enter your message: `), polls run status every 2 seconds, prints the latest assistant message, and asks `Do you want to send another message? (yes/no): `. It does not persist or delete created assistants.

## Notes

- Keep your `OPENAI_API_KEY` confidential and never commit it to public repositories.
- This script is a demonstration; use it in accordance with OpenAI's usage policies and terms of service.

## License

No formal `LICENSE` file or SPDX identifier is included in this repository. Author's original note preserved from the prior README:

> script is free to use from mee inherets any tos from openai - you gotta pay for your own tokens.

*(The prior README also appended `"only works with latest gpt 3.5-turbo and gpt 4 models."`; at HEAD, `simple_assistant.py` hardcodes `model="gpt-4-1106-preview"` on `client.beta.assistants` and has no live compatibility verification.)*

---

*Open frontier questions & prior-art calls: [nulspec.com/questions](https://nulspec.com/questions/) · Minimal Viable Corpus v1.1 (`btih:6bb952396faccd6d30d9b3e5b76d51b30582cc0b`) — pointers to earlier work or concrete counterexamples are welcome.*
