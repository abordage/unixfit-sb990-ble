# Contributing

Corrections to the protocol notes are welcome. This repository holds notes for one UNIX Fit SB-990 PRO unit.

Read [README.md](README.md) first, including [Statuses](README.md#statuses) and [Do not send](README.md#do-not-send).

## What to change

- Edit `README.md` or a file in `docs/`.
- Keep the existing English and the Established / Presumed statuses.
- A new observation needs the frame bytes or the console reading that supports it.
- Do not add scripts, captures, device addresses, serial numbers, or `.btsnoop` files.

Vendor PDFs in `sources/` stay as copies of the FitShow documents. Do not replace them.

## Pull requests

Use the pull request template. One topic per pull request.

## Commits

Use [Conventional Commits](https://www.conventionalcommits.org/). Subject in English, as in the notes.

- `docs:` protocol notes and repository documentation
- `fix:` a wrong observation, frame, or link
- `feat:` a new documented behaviour
- `ci:` workflows and lint configuration
- `chore:` repository files that are not notes, CI, or a correction
