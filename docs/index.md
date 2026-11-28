![Tiet Logo](assets/tiet-logo.svg){ .tiet-logo }

**UCS503: Software Engineering (Project)**  
**TIET Patiala**

# RecallAI

Multilingual study notes that follow a lecture video as you watch.

**Team Codex**

| Name | Roll No. |
|---|---|
| Narmata Goel | 1024170023 |
| Riya Sharma | 1024170012 |
| Harsh Kumar | 1024170027 |

Submitted to Dr. Raghav B. Venkataramaiyer.

## Abstract

RecallAI turns a lecture video into structured study
notes while a student watches. A Chrome extension reads
the YouTube transcript and key frames, then uses Gemini
to write overview, summary and detailed notes in
English, Hindi and Hinglish, with clickable timestamps,
an editable notes studio, question answering over the
notes and PDF export. The final product is the Chrome
extension. It was built after an earlier web prototype
(a Flask site with sample notes), which is kept in the
repository.

## What is in the project

+ **Chrome extension** (`code/extension`): the final
  product. A Manifest V3 extension. It reads the
  transcript from the YouTube page and calls Gemini
  directly from the browser with the user's own API key,
  including Gemini vision on key frames. Generating notes
  needs only the extension and a Gemini key. It can
  optionally sync notes to a backend (see
  [Install guide](install.md)).
+ **Earlier web prototype** (`code/app.py`,
  `code/templates`): the first version of the project, a
  Flask site that serves sample notes and stores notes.
  It is kept as the prototype and as the optional
  backend the extension can sync to. Its
  [API](api-reference.md) is documented.
+ **Offline pipeline** (`code/pipeline`, `code/generators`):
  scripts for Whisper transcription, frame extraction,
  OCR, note generation, translation, PDF and summary
  video. These are a separate path from the extension.
+ **Deployment** (`code/terraform`): Terraform templates
  for an AWS host for the optional backend.

## Project history

From the commit history of the source repository: the
Flask web prototype and the note generator came first
(commits from 27 August 2026, Terraform on 7 September
2026). The Chrome extension was added on 20 October 2026,
and later commits (2 to 17 November 2026) added fixes, Ask
AI, the highlighter and a merged contribution. The project
then moved to the extension as the final version.

## Status

Checked so far (28 November 2026): the extension scripts
pass a syntax check, `content.js` loads in a simulated page
without error, and the Flask prototype passes 21 local route
checks. The extension has **not** been run end to end in a
real browser with a real YouTube video and Gemini key.
See the [evaluation](evaluation.md).

## Documentation

+ [Install guide](install.md)
+ [Tutorial](tutorial.md)
+ [API reference](api-reference.md) (Flask prototype routes)
+ [Extension message interface and design limits](extension-interface.md)
+ [Evaluation: claim, setup, results](evaluation.md)
+ [Development journal](journal.md) (retrospective, written 28 November 2026)

## Source

Source code: <https://github.com/git-Harshkumar/ucs503p-202627-codex>
