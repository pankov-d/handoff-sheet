# Handoff Sheet for n8n

[Open the free generator](https://pankov-d.github.io/handoff-sheet/) · [Open a sample guide](https://pankov-d.github.io/handoff-sheet/sample-guide.html)

Create a printable client setup guide from one n8n workflow export. No signup, server upload or n8n connection. You can also download `index.html` and open it locally in a modern browser.

1. In n8n, choose **Download** from the workflow menu. Use a workflow export only.
2. Open the generator and choose the JSON, or try the included example.
3. Review the account list and setup checks. Node numbers follow positions in the exported array. Optional names can reveal client details.
4. Use **Print / Save PDF** to produce a client copy. Turn off browser print headers to omit the page URL.

The tool groups credential references by type and ID. Missing IDs stay separate. Disabled steps and sticky notes are skipped. The guide flags selected configuration details such as webhooks, schedules, external variables, pinned data and sub-workflows. It does not execute a workflow, verify permissions, sanitize the original file or cover every type of node. Always review the guide before sharing it. Refreshing clears the current session.

![A sample guide mapping two steps to a single Google Sheets account](example.png)

## Sample handoff for a sales team

Two workflows share one Google Sheets account and one Slack connection. The first records new leads. The second reminds the team about leads that have no owner. The sample shows which steps use each account and who will reconnect it. It also includes a test that exercises both workflows together.

| Language | Client checklist | Editable text |
| --- | --- | --- |
| English | [Interactive guide](https://pankov-d.github.io/handoff-sheet/sample-guide.html) | [Markdown](sample-guide.md) |
| Русский | [Интерактивная инструкция](https://pankov-d.github.io/handoff-sheet/sample-guide-ru.html) | [Markdown](sample-guide-ru.md) |

## Feedback

For a bug report, include the browser, the node type and the unexpected behavior. Do not post private workflow files, account names, tokens or client details.

## Optional Studio edition

[Handoff Sheet Studio for n8n](https://infantskull.gumroad.com/l/handoff-sheet-studio) combines up to 25 workflows from one instance. Assign owners, add your own heading and notes, then export an interactive HTML checklist or Markdown. The offline download costs US$35 once per user, plus any applicable taxes. You can use it for unlimited client projects.

Independent project. No affiliation with n8n.
