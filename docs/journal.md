# Development journal

This journal was written on 28 November 2026. It is built from the commit history of the team's earlier repository, [Software-codex-](https://github.com/git-Harshkumar/Software-codex-), and from what Harsh Kumar reported. It was not written while the work happened. The team may replace it with fuller entries later.

## Commit timeline

Every row is one commit in the earlier repository. Dates are the commit's author date (IST). The change column is the commit message; the last column lists the folders or files the commit touched. Rows are in date order. The Git author column is the name recorded by git and is not edited. The last column is the team's own account of shared work (Harsh Kumar and Riya Sharma worked together on the API integration, the caption extraction and the AWS deployment). It is filled only where the commit content shows the area: the Terraform files for AWS in 7 Sep, and the transcript (caption) code in 20 Oct. A dash means the commit could not be tied to one of those areas. Riya's documentation work is not tied to any commit here.

| Date | Git author | Commit | Change | Touched | Reported area (team's account) |
|---|---|---|---|---|---|
| 27 Aug 2026 | Harsh kumar | [883b46c](https://github.com/git-Harshkumar/Software-codex-/commit/883b46c) | Initial commit: clean project structure, web app and note generator | keyframes_final, pipeline, notes/json, generators | - |
| 27 Aug 2026 | Harsh kumar | [2180cab](https://github.com/git-Harshkumar/Software-codex-/commit/2180cab) | Add gunicorn and configure port for Render deployment | app.py, requirements.txt | - |
| 27 Aug 2026 | Harsh kumar | [4711be0](https://github.com/git-Harshkumar/Software-codex-/commit/4711be0) | Add English detailed notes and un-ignore markdown notes for deployment | notes/markdown, .gitignore | - |
| 27 Aug 2026 | Harsh kumar | [3685a82](https://github.com/git-Harshkumar/Software-codex-/commit/3685a82) | Add complete set of Hindi and Hinglish notes across all levels | notes/markdown | - |
| 29 Aug 2026 | Harsh kumar | [e96bec3](https://github.com/git-Harshkumar/Software-codex-/commit/e96bec3) | Added download option | notes/markdown, template, generator, app.py | - |
| 31 Aug 2026 | Harsh kumar | [6e615a5](https://github.com/git-Harshkumar/Software-codex-/commit/6e615a5) | Replace shorts section with summary video player and update branding to RecallAI | template, app.py | - |
| 31 Aug 2026 | Harsh kumar | [a7fc868](https://github.com/git-Harshkumar/Software-codex-/commit/a7fc868) | Include summary video and add favicon fix for Render deployment | template, summary, app.py, .gitignore | - |
| 4 Sep 2026 | Harsh kumar | [a5ec3a2](https://github.com/git-Harshkumar/Software-codex-/commit/a5ec3a2) | Added video, timelines | template, generator, app.py | - |
| 7 Sep 2026 | Harsh kumar | [0d5622e](https://github.com/git-Harshkumar/Software-codex-/commit/0d5622e) | Terraform added | terraform, extension, generators, template | AWS deployment: Harsh + Riya |
| 20 Oct 2026 | Harsh kumar | [30cd173](https://github.com/git-Harshkumar/Software-codex-/commit/30cd173) | Add RecallAI Chrome extension for parallel YouTube lecture notes | extension, README, .gitignore | Caption extraction code is in this commit: Harsh + Riya |
| 20 Oct 2026 | Harsh kumar | [f3550f5](https://github.com/git-Harshkumar/Software-codex-/commit/f3550f5) | Pushed the extension part | extension (studio and side panel files) | - |
| 2 Nov 2026 | Harsh kumar | [eba5c99](https://github.com/git-Harshkumar/Software-codex-/commit/eba5c99) | Added some fixes | extension, terraform, pipeline, notes/markdown | - |
| 3 Nov 2026 | Narmata Goel | [794a990](https://github.com/git-Harshkumar/Software-codex-/commit/794a990) | Add floating highlighter features and note actions in studio | extension (studio and side panel files) | - |
| 9 Nov 2026 | Harsh kumar | [bf40411](https://github.com/git-Harshkumar/Software-codex-/commit/bf40411) | Added ask ai | extension | - |
| 17 Nov 2026 | Harsh Kumar | [608470b](https://github.com/git-Harshkumar/Software-codex-/commit/608470b) | Merge pull request #6 from NarmataGoel/add-my-features | merge of the 3 Nov commit | - |

## What the history shows

- Work began on 27 Aug 2026 as a Flask web prototype with a note generator, and by the end of that day it held English, Hindi and Hinglish notes at three depths.
- The branding was changed to RecallAI on 31 Aug 2026.
- The Chrome extension first appears on 20 Oct 2026. After that, the commits touch the extension.
- Fourteen of the 15 commits are by Harsh Kumar, including the 17 Nov 2026 merge. One is by Narmata Goel (3 Nov 2026); the merge brought it into the main branch.
- No commits by Riya Sharma appear in this repository, so her work is not visible in this history.

## Who did what

As reported by Harsh Kumar on 28 November 2026:

- Harsh Kumar built the Chrome extension and the note generation.
- Narmata Goel worked on the notes structure and on improving the notes.
- Riya Sharma worked on four things:
    - API integration, together with Harsh Kumar.
    - Caption extraction, together with Harsh Kumar.
    - The AWS deployment of the prototype, together with Harsh Kumar.
    - The documentation.

Harsh Kumar and Riya Sharma worked together on the API integration, the caption extraction and the AWS deployment. The split inside those shared parts was not described.

The git history confirms the commits listed above. The rest is the team's own account.

## Changes made on 28 November 2026

These were made in the final repository, [ucs503p-202627-codex](https://github.com/git-Harshkumar/ucs503p-202627-codex), at Harsh Kumar's request with an AI assistant. They are not part of the original team commits.

- Removed a duplicated block from the extension's content script ([4df9933f](https://github.com/git-Harshkumar/ucs503p-202627-codex/commit/4df9933f)).
- Restored a missing route in the prototype's backend ([ea400cac](https://github.com/git-Harshkumar/ucs503p-202627-codex/commit/ea400cac)).
- Removed a hard-coded remote server address from the extension's sync list ([389dde29](https://github.com/git-Harshkumar/ucs503p-202627-codex/commit/389dde29)). The extension now syncs to a local address, or to one the user enters.
- Rewrote the documentation and reports so the extension is the final product ([evaluation](evaluation.md)).

## Not recorded

There are no week-by-week or per-person entries. The extension has not been run end to end with a real YouTube video and Gemini key.
