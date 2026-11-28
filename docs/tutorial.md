# Tutorial

## Live notes on a YouTube lecture

1. Open a lecture on YouTube.
2. Click the floating **RecallAI Notes** badge at the
   bottom right of the page.
3. Choose a depth (Overview, Summary or Detailed) and a
   language (English, Hindi or Hinglish).
4. Read the notes in the side panel. Click a `[MM:SS]`
   timestamp to jump the video to that moment.
5. Use **Ask AI** to ask a question. The answer is
   instructed to stay within the selected notes.

## Notes studio

The studio lets you edit notes in place, drag sections to
reorder them, highlight text with five colours, draw on a
whiteboard and export the notes as HTML, JSON or
Markdown, or print them to PDF.

Note: the badge flow above follows the code. It has not
been run end to end in a real browser with a real video and
Gemini key (see the status on the home page).

## Earlier web prototype (Flask dashboard)

This is the first version of the project, kept in the
repository. It is not needed to use the extension. With
`python app.py` running, open
<http://localhost:5000> to browse stored notes, download
a note at a given depth and language, and play the
generated summary video.

More detail: `code/extension/README.md`.
