# Margin plugin

This plugin connects an AI assistant to [Goldcat Margin](https://margin.goldcat.ai), where the people working on a
document read it and talk it over, and gives the assistant four skills for the work around it. It works in Claude,
Claude Code, Codex and GitHub Copilot, which all read the same skill format.

| Skill              | For                   | What it does                                                                                                                           |
| ------------------ | --------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| `add-to-margin`    | Authors               | Builds a document from its source (or takes a PDF or a published paper), adds it to a workspace, and notes in the project where it is. |
| `address-feedback` | Authors               | Works through your to-dos and the feedback on a document, changes the source, says what it did, and replies once you approve.          |
| `prepare-revision` | Authors and editors   | Builds the new draft, compares it with Margin's copy, says what changed, and proposes it for an editor to upload.                      |
| `review-document`  | Readers and reviewers | Reads the document and the group's threads, writes a review for you, and posts the points you choose. It also checks a new version.    |

The assistant signs in to Margin the first time it uses it, and acts for you, with no more access than you have. It
never uploads a version or changes who has access to what, and the skills post nothing in Margin that you have not
approved.

## Installing

When the assistant asks you to sign in to Margin, do so, and click Allow on the Margin page that opens.

In Claude, on the web or in the desktop app, open [Plugins](https://claude.ai/customize/plugins), choose Add
marketplace, and enter `goldcatai/margin-plugin`. Then open `goldcat-margin` in the list, and click Add or Install,
whichever Claude shows.

For Claude Code, run this command. Then type `/mcp` in Claude Code, choose the server whose name ends
in `goldcat-margin`, and sign in.

```bash
claude plugin install goldcat-margin --marketplace goldcatai/margin-plugin
```

For Codex, run these commands. The last one signs in.

```bash
codex plugin marketplace add goldcatai/margin-plugin
codex plugin add goldcat-margin@goldcatai
codex mcp login goldcat-margin
```

In the GitHub Copilot app, open Customize, add the marketplace `goldcatai/margin-plugin` in the marketplace settings,
and install `goldcat-margin` from the Browse page.

For GitHub Copilot CLI, run these commands:

```bash
copilot plugin marketplace add goldcatai/margin-plugin
copilot plugin install goldcat-margin@goldcatai
```

For GitHub Copilot in Visual Studio Code, open this address:
`vscode://chat-plugin/install?source=goldcatai%2Fmargin-plugin&plugin=goldcat-margin`. If the address does not open
Visual Studio Code, run **Chat: Install Plugin from Source** from its Command Palette, and enter
`https://github.com/goldcatai/margin-plugin`.

Any other assistant that supports remote MCP servers can connect to Margin without the skills. Add the server
`https://margin.goldcat.ai/api/mcp` to it, with the name `goldcat-margin`, the type HTTP and OAuth sign-in. Leave any
token, header or client ID empty.

## Running it on a schedule

An author who wants their document kept in step with its source can run two of the skills one after the other on a
timer, with their assistant's scheduler. In Claude Code:

```text
/loop 30m Work through new Margin feedback on this document with the address-feedback skill, then prepare the
revision with the prepare-revision skill. Stop the whole pass early if neither Margin nor the source has anything new
since the last pass. Do not post anything or propose a version; give me a report instead.
```

By default, the skill works only on the to-dos assigned to you and the accepted suggested wordings that are yours to put
in. It lists the unassigned to-dos in its report and leaves other people's alone. If each pass should do more, say so in
the prompt. For example, add "Also do the unassigned to-dos" or "Also do Mia Stone's to-dos".

Run it in a separate worktree of the project, not in the checkout you are working in, and allow it only the tools it
needs. Two things to keep in mind:

- A scheduled pass acts on what other people wrote while you are not watching. A to-do assigned to you is still only
  someone's request, and its text could try to make the assistant do something else. That is why the recipe above
  only prepares changes and reports.
- If you want the pass to propose each new version too, change the last sentence to
  allow `propose_version`, and add that it proposes only when its earlier proposal has been uploaded or dismissed. A
  document holds one proposal at a time, and a proposal from anyone else, from another of your assistants, or that you
  made yourself in Margin blocks the loop's until someone uploads, dismisses or withdraws it. Run at most one such loop
  per document.

## License

The plugin is under the MIT license (see `LICENSE`). Margin itself is a service of Goldcat AI, with its own
[terms](https://margin.goldcat.ai/terms).
