# Development journal

This is a retrospective journal for RecallAI, written on 28 November 2026 from the team's account of the project and the git history. It is not a set of entries written while the work happened. The team may replace it with fuller entries later.

## Summary of the progression

RecallAI began as a Flask web prototype and became a Chrome extension, which is the final product. The web prototype stays in the repository.

## Events in the git history

These dates come from the commit history of the team's earlier repository. Nothing here is estimated.

| Date | What the history shows |
|---|---|
| 27 Aug 2026 | First commit: web app and note generator, followed by the first set of English, Hindi and Hinglish notes |
| 29 Aug 2026 | Download option added |
| 31 Aug 2026 | Summary video player and RecallAI branding |
| 4 Sep 2026 | Video and timelines added |
| 7 Sep 2026 | Terraform files added |
| 20 Oct 2026 | Chrome extension added for parallel YouTube lecture notes |
| 2 Nov 2026 | Fixes |
| 3 Nov 2026 | Floating highlighter and note actions in the studio (commit by Narmata Goel) |
| 9 Nov 2026 | Ask AI added |
| 17 Nov 2026 | Pull request with Narmata's features merged |

## Who did what

As reported by Harsh Kumar on 28 November 2026:

- Harsh Kumar built the Chrome extension and the note generation.
- Riya Sharma did the API integration and documentation, and helped with the AWS deployment of the prototype.
- Narmata Goel worked on the notes structure and on improving the notes.

## Decisions

- The Chrome extension is the final product. The Flask site is the earlier prototype.
- The extension no longer syncs to a remote server by default. It syncs to a local address, or to an address the user enters.

## Not recorded

There are no dated week-by-week entries and no per-person entries. The extension has not been run end to end with a real YouTube video and Gemini key. See the [evaluation](evaluation.md).
