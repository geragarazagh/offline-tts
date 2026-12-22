# REVIEW-1222: offline-tts

Stopped early on 22 Dec 2026 at the owner's request. This is a saved state, not a finished review.

**How far to trust this:** everything under "Suspected" comes from one reading of the code. No second reader has tried to refute it and no fault was reproduced by running the script, unless a line says "run". Nothing was fixed; this branch holds only this file.

## Run
- `npx skills add geragarazagh/offline-tts -g`: run on Ubuntu 24.04, installed.
- `claude plugin marketplace add` and `claude plugin install offline-tts@offline-tts`: run, installed, version 0.2.2; `claude plugin validate` passed.
- `gemini extensions install`: inconclusive. It stopped at its own "Do you want to continue?" question; a piped "y" was not taken and nothing was installed. Try again in a real terminal.

## Found
Nothing noted so far. SKILL.md was read once; none of its commands was run.

espeak-ng was installed for the test but not used. The address of the `tts` script v0.12 named in SKILL.md answers (HTTP 200). huggingface.co is refused by this machine's proxy, so downloading a Piper voice may not be possible here.

## Not begun
The engine commands on test files, separate passes, cross-checks, fixes.

## Read
README.md, SKILL.md, the manifests. Not read: icons, LICENSE, the branch `directory`.
