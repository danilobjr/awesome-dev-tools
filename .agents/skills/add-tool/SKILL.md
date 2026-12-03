---
name: add-tool
description: Add a developer tool to this repository's README catalog when the user shares a link for inclusion.
---

# Add a tool

1. **Check the catalog locally first.** Search [`README.md`](../../../README.md) for the supplied URL and for the tool's identity as indicated by the URL, such as the repository or package name. Account for obvious variants, such as a trailing slash or a link to a page within the same project. If the same tool is already listed, report its section or subsection and stop without accessing the web or editing any files. Continue only if there is no confirmed match.
2. **Identify and classify the tool.** Open the supplied link and consult official sources as needed to confirm the tool's primary purpose, original name, and original description. Use the repository name by default, or the official product name if it differs. Keep the official description in its original language. Choose the most specific existing section that fits the tool's primary purpose. If several categories fit, choose one primary entry and propose a cross-reference only if it helps readers. Propose a new section or subsection only if no existing category fits.
3. **Present the proposal and wait for explicit approval.** Show the destination and the exact entry: `- [Official name](URL supplied by the user) - Original description`. Preserve the supplied URL verbatim, including any query string or fragment, even if it redirects. Show any proposed editorial note separately from the original description. If a category must be created, show its alphabetical position among its siblings and the corresponding table-of-contents change. Include any reordering needed for that sibling group in the proposal. Make no edits until the user approves the proposal.
4. **Apply the approved change.** Add the entry to the approved category. For a new section or subsection, keep sibling headings in alphabetical order, ignoring case, in both the README body and the table of contents, with matching nesting and anchors. The table of contents lists headings only; adding a tool to an existing category does not change it.
5. **Verify and report.** Review the diff. Confirm that the entry appears once, that it preserves the supplied URL verbatim, and that any affected table-of-contents links match and resolve to the intended headings. Report the tool's final location.
