# Academic documents

## Lab-phase report (older, different project name)

[lab-phase-report-lecturelens.pdf](lab-phase-report-lecturelens.pdf) is the 15-page report the team submitted earlier to Dr. Raghav B. Venkataramaiyer. It is kept here unchanged.

It is not the project proposal, the prototype-stage report or the final report, and it is not listed in those slots. Read it with these differences in mind:

- It calls the project "LectureLens". The project is now named RecallAI.
- It describes a `POST /process` route and a Whisper step called from the extension through the Flask server. The current `code/app.py` has no `/process` route, and the extension calls Gemini directly from the browser. The Whisper and OCR scripts are a separate offline pipeline.
- It says the extension supports French. The extension manifest lists English, Hindi and Hinglish.
- Its test table marks every case as Pass without logs. These results have not been re-run.

The proposal, prototype-stage and final reports are not yet added.
