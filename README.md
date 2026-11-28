# RecallAI

Multilingual study notes that follow a lecture video as you watch.

UCS503P Software Engineering project, 2026-27 ODD, Thapar Institute of Engineering and Technology (TIET), Patiala.
Team Codex: Narmata Goel (1024170023), Riya Sharma (1024170012), Harsh Kumar (1024170027), class group 3Q11.

## What it is

RecallAI turns a YouTube lecture into structured study notes while a student watches. The final product is a **Chrome extension** (Manifest V3). It reads the video's transcript and key frames, then calls Gemini with the student's own API key to write notes at three depths (overview, summary, detailed) in English, Hindi and Hinglish. Notes have clickable timestamps, an editable notes studio, question answering over the notes, and export (Markdown, HTML, JSON, PDF).

An earlier **Flask web prototype** is kept in the repository. It serves sample notes and is the optional backend the extension can sync to on `localhost:5000`.

## Where things are

| Path | What it holds |
|---|---|
| `code/extension/` | The Chrome extension (final product) |
| `code/app.py`, `code/templates/` | The Flask prototype and optional backend |
| `code/pipeline/`, `code/generators/` | Offline scripts: transcription, frames, OCR, note generation, PDF |
| `code/terraform/` | Terraform files for an AWS host of the optional backend |
| `docs/` | Documentation site source (install guide, tutorial, API reference, evaluation, journal) |
| `docs/academic/` | Team Codex's proposal, progress report and final report (PDF) |
| `journals/` | Per-member journal folders |
| `project-proposal/`, `project-report-prototype-stage/`, `project-report-final/` | Course template folders for the LaTeX reports. Each README points to the team's PDF. LaTeX sources exist for the proposal and final report only. The prototype-stage report is the supplied PDF, with no source. |

## Documentation

Site: https://git-harshkumar.github.io/ucs503p-202627-codex/

[Install guide](https://git-harshkumar.github.io/ucs503p-202627-codex/install/) · [Tutorial](https://git-harshkumar.github.io/ucs503p-202627-codex/tutorial/) · [API reference](https://git-harshkumar.github.io/ucs503p-202627-codex/api-reference/) · [Evaluation](https://git-harshkumar.github.io/ucs503p-202627-codex/evaluation/) · [Journal](https://git-harshkumar.github.io/ucs503p-202627-codex/journal/)

Reports (PDF): [Proposal](https://git-harshkumar.github.io/ucs503p-202627-codex/academic/proposal.pdf) · [Progress report](https://git-harshkumar.github.io/ucs503p-202627-codex/academic/progress-report.pdf) · [Final report](https://git-harshkumar.github.io/ucs503p-202627-codex/academic/final-report.pdf)

## Quick start

1. Open `chrome://extensions`, turn on Developer mode, choose **Load unpacked**, and select `code/extension`.
2. Add your own Gemini API key from the extension popup.
3. Open a YouTube lecture and click the RecallAI badge.

Full steps are in the install guide.

## Status (28 November 2026)

Checked so far: the extension scripts pass a syntax check, `content.js` loads in a simulated YouTube page, and the Flask prototype passes 21 local route checks. The extension has **not** been run end to end in a real browser with a real video and Gemini key as part of these checks. The AWS server is not running, and no live demo URL has been supplied.

## Docs build

The `docs/` folder builds with `mkdocs` (`make docs`). A commit to `master` triggers the GitHub Pages workflow in `.github/workflows/`.

Course template: `tiet-ucs503/ucs503p-202627odd-template`.
