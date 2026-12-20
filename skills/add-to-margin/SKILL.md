---
name: add-to-margin
description: >-
  Bring a document into Goldcat Margin, or connect a document that is already in Margin to its source project. Use when
  someone asks to put a paper, report or other document in Margin, to set up Margin for a repository, or to add a local
  PDF or a published paper (by DOI, arXiv id or link) to a workspace. For a new version of a document that is already
  in Margin, use prepare-revision instead.
---

# Bring a document into Margin

Margin holds a copy of a document for its readers, and their discussion of it. The document itself is written
somewhere else, often in a repository beside you. This skill puts the right PDF in the right workspace and, for a
source project, leaves a short note in the project so that every collaborator’s assistant can find the document later.

Keep the first experience short. A good result is “I built `paper.pdf`, added it to the Lab workspace, and here is
its link.” Offer the extra steps below only when they help.

## Steps

1. **Find out what is being added.** It is one of three things:
   - a source project (LaTeX, Markdown, Typst, a Word file or anything else that produces a PDF),
   - a PDF that already exists,
   - a published work, named by a DOI, an arXiv or other preprint id, or a link. Use `add_document` for these, and skip
     the build.
2. **Build the PDF from a source project** the way the project itself says to, in its README, Makefile, build script
   or instruction file (such as AGENTS.md). If the project builds several PDFs, ask which one is for Margin. If it has
   no build instructions, work out a build, and tell your person that the project has none written down. Open the PDF,
   or read its first page, to check that it is the document they mean.
3. **Choose the workspace.** Call `list_workspaces`, and ask which workspace to use unless your person named it.
   Everyone in a shared workspace sees what is added to it, so never choose one for them. An assistant cannot make a
   workspace. If your person wants a new one, give them https://margin.goldcat.ai and ask them to make it with **New
   workspace**, then continue once they say it exists. Their own assistant needs no credit for Margin’s AI. Mention
   credit only if they want to ask Margin’s AI questions inside Margin.
4. **Check that the document is not there already.** Call `list_documents` for the workspace and look for the same
   name or SHA-256. If a likely match exists, ask whether it is this document. If it is the same version, skip to step
   6 to connect the project to it. If it is an earlier version, connect the project to it in the same way, and use the
   prepare-revision skill for the new version. Never add a second copy of a document without asking.
5. **Add it.** For a PDF, call `upload_document`, which gives a one-time upload URL, and send the file’s bytes there as
   the tool says. Name the document as people will recognize it, usually its title.
6. **Give your person the link** to the new document (`get_link`).
7. **For a source project, offer to record the connection in the project.** Show the exact text before you write it.
   The note is read by every collaborator’s assistant, on their own machines, so it must hold only what is true for all
   of them:
   - the link to the document in Margin, and that the project is the source of truth;
   - where the project’s build instructions are, and which output file is the copy for Margin, for example “Build as
     the README describes. The copy for Margin is `build/paper.pdf`.” Point to the project’s instructions rather than
     copying them;
   - if the project has no build instructions, offer to add them, preferably as a build target or a small script that
     works the same for everyone, and say what tools it needs.

   Put the note where the project keeps instructions for assistants (AGENTS.md or CLAUDE.md), or in the README if it
   has neither. Leave out anything that holds only for your person: absolute paths, user names, where a tool is
   installed on this machine, or steps that only work on one operating system. If the repository is public, ask before
   writing the Margin link into it, because the link shows that the document exists, although only the people who have
   access to it can open it. Commit only if your person asks.

8. **Offer to write what the document is about.** Margin’s AI reads a document’s About text with every question, and
   every member’s assistant keeps to it, so it should say what the document is, who it is for, and any lasting context
   for reading it. It never holds commands or build steps. Draft it, show your person the whole draft, and call
   `propose_about` only after they approve it. Tell them that it takes effect when they press **Apply** in Margin.
   Do not propose a text about the whole workspace as part of adding one document.

## Done

Report what you added and where, with its link, and what you wrote in the project, if anything. If the project is a
source that will change, mention that the prepare-revision skill brings a new version back to Margin.
