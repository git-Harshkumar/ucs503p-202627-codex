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
notes and PDF export. A Flask platform stores and serves
the notes.

## What is in the project

+ **Chrome extension** (`code/extension`): a Manifest V3
  extension. It reads the transcript from the YouTube
  page and calls Gemini directly from the browser with
  the user's own API key, including Gemini vision on key
  frames. It can sync notes to the Flask platform.
+ **Flask platform** (`code/app.py`): serves the web
  dashboard, stores notes, and exposes the
  [API](api-reference.md).
+ **Offline pipeline** (`code/pipeline`, `code/generators`):
  scripts for Whisper transcription, frame extraction,
  OCR, note generation, translation, PDF and summary
  video. These are a separate path from the extension.
+ **Deployment** (`code/terraform`): Terraform templates
  for an AWS EC2 host.

## Documentation

+ [Install guide](install.md)
+ [Tutorial](tutorial.md)
+ [API reference](api-reference.md)
+ [Evaluation: claim, setup, results](evaluation.md)
+ Journals: see the journals section of this site.

## Source

Source code: <https://github.com/git-Harshkumar/ucs503p-202627-codex>
