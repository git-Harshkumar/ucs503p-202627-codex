---
team_name: Codex                 # "Group Name: Codex" on the cover page of the team's UCS503 report PDF
members:
  - name: Narmata Goel
    roll_no: 1024170023          # from the report cover page
    group: TODO-TEAM             # actual group unconfirmed; 3C5A was only the template default
    strength: Structuring study notes and improving note quality   # per Harsh Kumar, 28 Nov 2026
    role: Designed the notes structure and refined the generated notes   # per Harsh Kumar, 28 Nov 2026
  - name: Riya Sharma
    roll_no: 1024170012          # from the report cover page
    group: TODO-TEAM             # actual group unconfirmed; 3C5A was only the template default
    strength: API integration, technical documentation and AWS deployment support   # per Harsh Kumar, 28 Nov 2026
    role: Integrated APIs, prepared documentation and assisted with the prototype's AWS deployment   # per Harsh Kumar, 28 Nov 2026
  - name: Harsh Kumar
    roll_no: 1024170027          # from the report cover page
    group: TODO-TEAM             # actual group unconfirmed; 3C5A was only the template default
    strength: Chrome extension development and AI note generation   # per Harsh Kumar, 28 Nov 2026
    role: Built the Chrome extension and implemented the note generation functionality   # per Harsh Kumar, 28 Nov 2026
project:
  title: RecallAI                # confirmed by Harsh (the older report PDF calls it LectureLens)
  subtitle: Multilingual study notes that follow a lecture video as you watch.
  abstract: >-
    RecallAI turns a lecture video into structured study notes while a student
    watches. A Chrome extension reads the YouTube transcript and key frames,
    then uses Gemini to write overview, summary and detailed notes in English,
    Hindi and Hinglish, with clickable timestamps, an editable notes studio,
    question answering over the notes and PDF export. The final product is the
    extension; it follows an earlier Flask web prototype that is kept in the
    repository.
  resources:
    deployment_url: TODO-HARSH   # no live demo URL found in the repo or docs
    repo_url: https://github.com/git-Harshkumar/ucs503p-202627-codex
    documentation_url: https://git-harshkumar.github.io/ucs503p-202627-codex/
documentation_details:
  install_guide: https://git-harshkumar.github.io/ucs503p-202627-codex/install/
  tutorials: https://git-harshkumar.github.io/ucs503p-202627-codex/tutorial/
  api_reference: https://git-harshkumar.github.io/ucs503p-202627-codex/api-reference/
  blog_journal: TODO-HARSH       # none found
  academic:   # three reports prepared 2026-11-28 at docs/academic/; the older lab-phase report is kept there unchanged
    proposal_pdf_url: https://git-harshkumar.github.io/ucs503p-202627-codex/academic/proposal.pdf   # prepared 2026-11-28 from the current implementation; not a record of an earlier submission
    progress_pdf_url: https://git-harshkumar.github.io/ucs503p-202627-codex/academic/progress-report.pdf   # prepared 2026-11-28; includes real test results and known defects
    submission_pdf_url: https://git-harshkumar.github.io/ucs503p-202627-codex/academic/final-report.pdf   # prepared 2026-11-28 in the college report format; the older lab-phase PDF is kept separately
extra:
  # Nothing confirmed. summary/summary.mp4 in the repo is a generated
  # revision video of an MIT 6.006 lecture, not a project pitch. Add a pitch
  # video URL here only if you make one.
---

# Evaluation

Claim, setup and results for RecallAI. This page follows the template of the course.

## About

Students watch long lecture videos and later cannot find what mattered, especially when the lecture language is not the one they think in. RecallAI sits beside a YouTube lecture and writes notes as the video plays. The student picks how short or detailed the notes are and whether they come in English, Hindi or Hinglish. Each note links back to the moment in the video it came from, and the student can edit, highlight, ask questions about the notes, and export them.

## Intent

Lecture videos are now a main source for revision. Re-watching a two-hour lecture before an exam is slow, and taking notes while listening splits attention. The project aims to support students who revise in Hindi or Hinglish and to use what is drawn on the board or slides, not only the spoken words.

Use cases the project targets:

- Live notes beside a lecture while it plays.
- A short overview or a full detailed set before an exam.
- Notes in Hindi or Hinglish for students who revise in those languages.
- Jumping from a note back to the exact point in the video.
- Asking a question and getting an answer grounded in the saved notes.

Pain points: time spent re-watching, attention lost to note-taking, language barriers, and diagrams that plain-text notes drop.

Claim: automatically generated, timestamp-linked notes at three depths and three languages can give a student usable coverage of a lecture without re-watching it. Section "Experimental Setup" describes how this is to be checked.

## Problem Statement

Let L be a lecture video with ordered topics T and timestamped transcript S. A generator N maps (L, d, g), with depth d in {1, 2, 3} and language g in {English, Hindi, Hinglish}, to notes M(d, g). The objective is that:

1. coverage(M, T) = |{t in T addressed in M}| / |T| is as high as possible;
2. each timestamp cited in M points to the segment of S where its topic is discussed;
3. M(1, g), M(2, g), M(3, g) give increasing detail;
4. all languages carry the same content.

No target value is fixed.

## Experimental Setup

Status: this section describes the evaluation. Parts A and D have been run; B and C are pending.

**A. Static inspection of the nine sample notes in the repo (done).** The repo holds notes for 3 depths x 3 languages under notes/markdown/. We counted words (excluding embedded SVG), headings and `[MM:SS]` timestamps in each file. It records what the samples contain and which lecture each is about. It does not test the running software and does not measure coverage or timestamp accuracy.

**D. Local software check (done, 28 November 2026).** Two parts. (1) Prototype and backend checks: 21 route tests of the earlier Flask web prototype with the Flask test client on a copy of code/, using a dummy key and no Gemini or AWS access. These are not validation of the final extension. (2) Extension checks: a syntax check of all extension scripts and a load of content.js in a simulated YouTube page with a stubbed extension API. Neither says anything about note quality, and neither is a run in a real browser.

**B. Coverage and timestamp check (pending).** Choose two or three lectures. Before reading any generated note, write the topic list T by hand from the lecture, so the list is not biased by the output. Generate the nine notes per lecture with the extension. Mark each topic present or absent per note to get coverage. Sample 20 cited timestamps per detailed note and check each against the video, allowing a tolerance set before checking.

**C. Student rating (pending).** Ask two or three classmates who read the language of the notes they rate to score clarity and usefulness from 1 to 5. Hide which system or source made each note and shuffle the order. The language itself cannot be hidden, so ratings are compared within a language, not across languages.

Limits: a language model gives different output each run, the sample is small, the topic list is made by the author, and the raters are classmates. The results should be read as evidence for this project, not a general benchmark.

How the system works, for the reader: the Chrome extension (extension/) gets transcript text from the YouTube page and calls Gemini directly from the browser with the user's own API key, including Gemini vision on key frames. It can optionally send the notes to a backend, the Flask app (app.py), which is the earlier web prototype. The Whisper transcription and Tesseract OCR scripts in pipeline/ are a separate offline path, not what the extension runs.

## Results

Parts B and C have not been run, so there are no coverage, timestamp-accuracy or rating results.

Part D: the extension's scripts pass a syntax check after a content.js repair and load in a simulated page; it has not run in a real browser with a real transcript or Gemini key. The earlier Flask prototype passes 21 of 21 route checks after one repair; these are prototype backend checks, not extension validation.

Part A: the nine samples come from different lectures, so they show nothing about depth or language effects.

## Conclusion

The project began as a Flask web prototype and moved to a Chrome extension, which is the final version. The extension combines live lecture notes, three depths, three languages, timestamps and an editable studio; the Flask app is kept as the earlier prototype and an optional backend. Its coverage claim is not yet tested: the repo samples come from different lectures. Next step is parts B and C on the same lectures for all nine note types.
