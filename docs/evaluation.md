---
team_name: Codex

members:
  - name: Harsh Kumar
    roll_no: 1024170027
    group: 3Q11
    strength: Chrome extension development and AI note generation
    role: Built the Chrome extension and note generation; worked with Riya on APIs, captions and AWS

  - name: Riya Sharma
    roll_no: 1024170012
    group: 3Q11
    strength: API integration, caption extraction, documentation and AWS deployment
    role: Worked with Harsh on APIs, caption extraction and the prototype's AWS deployment; wrote documentation

  - name: Narmata Goel
    roll_no: 1024170023
    group: 3Q11
    strength: Structuring study notes and improving note quality
    role: Designed the notes structure and refined the generated notes

project:
  title: RecallAI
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
    deployment_url: TODO-HARSH
    repo_url: https://github.com/git-Harshkumar/ucs503p-202627-codex
    documentation_url: https://git-harshkumar.github.io/ucs503p-202627-codex/

documentation_details:
  install_guide: https://git-harshkumar.github.io/ucs503p-202627-codex/install/
  tutorials: https://git-harshkumar.github.io/ucs503p-202627-codex/tutorial/
  api_reference: https://git-harshkumar.github.io/ucs503p-202627-codex/api-reference/
  blog_journal: https://git-harshkumar.github.io/ucs503p-202627-codex/journal/

  academic:
    proposal_pdf_url: https://git-harshkumar.github.io/ucs503p-202627-codex/academic/proposal.pdf
    progress_pdf_url: https://git-harshkumar.github.io/ucs503p-202627-codex/academic/progress-report.pdf
    submission_pdf_url: https://git-harshkumar.github.io/ucs503p-202627-codex/academic/final-report.pdf

extra:
---

# Evaluation

Claim, setup and results for RecallAI. This page follows the course template.

**Links:** [Repository](https://github.com/git-Harshkumar/ucs503p-202627-codex) · [Documentation](https://git-harshkumar.github.io/ucs503p-202627-codex/) · [Install guide](https://git-harshkumar.github.io/ucs503p-202627-codex/install/) · [Tutorials](https://git-harshkumar.github.io/ucs503p-202627-codex/tutorial/) · [API reference](https://git-harshkumar.github.io/ucs503p-202627-codex/api-reference/) · [Journal](https://git-harshkumar.github.io/ucs503p-202627-codex/journal/)

**Reports (PDF):** [Proposal](https://git-harshkumar.github.io/ucs503p-202627-codex/academic/proposal.pdf) · [Progress report](https://git-harshkumar.github.io/ucs503p-202627-codex/academic/progress-report.pdf) · [Final report](https://git-harshkumar.github.io/ucs503p-202627-codex/academic/final-report.pdf)

---

## About

Students watch long lecture videos and later cannot find what mattered, especially when the lecture language is not the one they think in.

RecallAI sits beside a YouTube lecture and writes notes as the video plays. The student picks how short or detailed the notes are and whether they come in English, Hindi or Hinglish.

Each note links back to the moment in the video it came from. The student can also edit, highlight, ask questions about the notes, and export them.

---

## Intent

Lecture videos are now a main source for revision. Re-watching a two-hour lecture before an exam is slow, and taking notes while listening splits attention.

The project aims to support students who revise in Hindi or Hinglish and to use what is drawn on the board or slides, not only the spoken words.

### Use cases

- Live notes beside a lecture while it plays.
- A short overview or a full detailed set before an exam.
- Notes in Hindi or Hinglish for students who revise in those languages.
- Jumping from a note back to the exact point in the video.
- Asking a question and getting an answer grounded in the saved notes.

### Pain points

- Time spent re-watching.
- Attention lost to note-taking.
- Language barriers.
- Diagrams that plain-text notes drop.

### Claim

Automatically generated, timestamp-linked notes at three depths and three languages can give a student usable coverage of a lecture without re-watching it. The Experimental Setup section describes how this is to be checked.

---

## Problem Statement

Students need lecture notes that are easy to revise without losing important information. RecallAI aims to convert a lecture video into notes based on the student's chosen detail level and language:

> N(video, detail level, language) = notes

The notes should cover the lecture's main topics and link each timestamp to the relevant moment in the video. Overview, summary and detailed modes should provide progressively more detail. English, Hindi and Hinglish versions should preserve the same meaning at each level. The problem is to meet these requirements together within the Chrome extension.

---

## Experimental Setup

**Status:** parts A and D have been run. Part B is done by the team's report, with no figures recorded here. Part C is pending.

### A. Static inspection of the sample notes (done)

The repo holds nine sample notes (3 depths x 3 languages) under `notes/markdown/`. We counted words (excluding embedded SVG), headings and `[MM:SS]` timestamps in each file.

This records what the samples contain. It does not test the running software or measure coverage or timestamp accuracy.

### D. Local software check (done, 28 November 2026)

1. **Prototype and backend:** 21 route tests of the earlier Flask web prototype, using the Flask test client on a copy of `code/`, with a dummy key and no Gemini or AWS access. These are not validation of the final extension.
2. **Extension:** a syntax check of all extension scripts, and a load of `content.js` in a simulated YouTube page with a stubbed extension API.

Neither says anything about note quality, and neither is a run in a real browser.

### B. Coverage and timestamp check (done, as reported by Harsh Kumar on 28 November 2026)

The team reports this check is done. No figures were supplied, so none are recorded here. The planned method:

1. Choose two or three lectures.
2. Write the topic list T by hand from the lecture before reading any note.
3. Generate the nine notes per lecture with the extension.
4. Mark each topic present or absent per note to get coverage.
5. Sample 20 cited timestamps per detailed note and check each against the video.

### C. Student rating (pending)

Ask two or three classmates who read the language of the notes they rate to score clarity and usefulness from 1 to 5. Hide which system made each note and shuffle the order. Ratings are compared within a language, not across languages.

### Limits

Output varies between runs, the sample is small, the topic list is made by the author, and the raters are classmates. Read results as evidence for this project, not a benchmark.

---

## Results

Part B is reported done by the team, but its coverage and timestamp results have not been supplied, so none are given here. Part C has not been run, so there are no rating results.

- **Part D:** the extension's scripts pass a syntax check after a `content.js` repair and load in a simulated page. It has not run in a real browser with a real transcript or Gemini key. The earlier Flask prototype passes 21 of 21 route checks after one repair; these are prototype backend checks, not extension validation.
- **Part A:** the nine samples come from different lectures, so they show nothing about depth or language effects.

---

## Conclusion

The project began as a Flask web prototype and moved to a Chrome extension, which is the final version. The extension combines live lecture notes, three depths, three languages, timestamps and an editable studio. The Flask app is kept as the earlier prototype and an optional backend.

The team reports the coverage and timestamp check (part B) as done, but its results are not recorded here, and the repo samples come from different lectures. The next steps are to add the part B results and run part C.
