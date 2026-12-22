# Margin plugin

This plugin connects an AI assistant to [Goldcat Margin](https://margin.goldcat.ai), where the people working on a
document read it and talk it over, and gives the assistant four skills for the work around it. It works in Claude Code,
the Claude apps and GitHub Copilot, which all read the same skill format.

| Skill              | For                   | What it does                                                                                                                           |
| ------------------ | --------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| `add-to-margin`    | Authors               | Builds a document from its source (or takes a PDF or a published paper), adds it to a workspace, and notes in the project where it is. |
| `address-feedback` | Authors               | Works through the to-dos and feedback on a document, changes the source, accounts for every point, and replies once you approve.       |
| `prepare-revision` | Authors and editors   | Builds the new draft, compares it with Margin's copy, says what changed, and proposes it for an editor to upload.                      |
| `review-document`  | Readers and reviewers | Reads the document and the group's threads, writes a review for you, and posts the points you choose. It also checks a new version.    |

The assistant signs in to Margin the first time it uses it, and acts for you, with no more access than you have. It
never uploads a version or changes who has access to what, and the skills post nothing in Margin that you have not
approved.

## Installing

Claude Code:

```bash
claude plugin install goldcat-margin --marketplace goldcatai/margin-plugin
```

GitHub Copilot CLI:

```bash
copilot plugin install goldcatai/margin-plugin
```

In the Claude apps, add the repository as a marketplace on the Plugins page, or upload the plugin as a .zip file.

## Running it on a schedule

An author who wants their document kept in step with its source can run two of the skills one after the other on a
timer, with their assistant's scheduler. In Claude Code:

```text
/loop 30m Work through new Margin feedback on this document with the address-feedback skill, then prepare the
revision with the prepare-revision skill. Stop the whole pass early if neither Margin nor the source has anything new
since the last pass. Do not post anything or propose a version; give me a report instead.
```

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
