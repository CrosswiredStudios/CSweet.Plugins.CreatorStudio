# Creator Studio

Install `CreatorStudio.csdt` for one business through **Settings → Plugins → Install → Upload bundle**. Review the publisher and digest. This data-only document plug-in supplies three native views.

| Document type | View | Producer action |
| --- | --- | --- |
| creator-slate | Show calendar | Export the week |
| creator-episode | Shot list | Export a specific script revision |
| creator-release | Release checklist | Approve an inspected cut and account |

Each view uses the existing Markdown revisions with level-two section headings. Removing the plug-in preserves the documents. Changes in a document do not silently revise an approved script.

Use the Series Producer and Editorial Reviewer agents with a compatible artist such as Kai. The Media Production and TikTok Handoff services handle caption layout and the adult-facing manual checklist. The C-Sweet repository holds the cross-agent suite under `tests/CSweet.CreatorWorkflow.Tests`. Its `scripts/Test-CreatorWorkflow.ps1` takes the common parent of these repositories and Kai via `-RepositoriesRoot`. The suite checks matching document types, installation and removal in the accompanying platform tests, and produces two private test videos with checklists. No real account is required.
