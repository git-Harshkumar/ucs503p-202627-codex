# Academic documents

The proposal and the final report were prepared on 28 November 2026 from the current implementation (RecallAI) and the tests re-run that day. The progress report was supplied by the team on 28 November 2026 and is published here as received. The two prepared documents present the Chrome extension as the final product and the Flask web site as the earlier prototype that came first. They follow the course proposal template and the college report format. They are not a historical record of earlier milestones, and this page makes no claim about whether or when anything was submitted. In the two prepared documents, member contributions are as reported by Harsh Kumar on 28 November 2026 and have not been checked against the commit history.

| Document | What it is |
|---|---|
| [Project proposal](proposal.pdf) | Proposal following the course template sections. Evaluation metrics are proposed only, with no results. |
| [Progress report (prototype stage)](progress-report.pdf) | The team's own project report, 37 pages, titled "RecallAI: Your AI-Powered Learning Companion", submitted by Harsh Kumar, Narmata Goel and Riya Sharma. Published unchanged. The PDF metadata shows it was made with TeX and created on 8 September 2026; its content has not been checked against the current code. |
| [Final project report](final-report.pdf) | Analysis, design, implementation and testing in the college report structure, centred on the extension, matching the current code. |

## Earlier lab-phase report (older, different project name)

[lab-phase-report-lecturelens.pdf](lab-phase-report-lecturelens.pdf) is the 15-page lab-phase report supplied by the team, addressed to Dr. Raghav B. Venkataramaiyer. It is kept here unchanged and is not listed in the slots above. Read it with these differences in mind:

- It calls the project "LectureLens". The project is now named RecallAI.
- It describes a `POST /process` route and a Whisper step called from the extension through the Flask server. The current `code/app.py` has no `/process` route, and the extension calls Gemini directly from the browser. The Whisper and OCR scripts are a separate offline pipeline.
- It says the extension supports French. The extension manifest lists English, Hindi and Hinglish.
- Its test table marks every case as Pass without logs. These results have not been re-run.
