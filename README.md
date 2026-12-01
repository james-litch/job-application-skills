# Job application skills

**Job application** tailors a CV to a posting, reviews it for applicant tracking system (ATS) readiness, and records application updates. **Cover letter** drafts a letter using Situation, Task, Action, and Result (STAR) examples. Both skills can reuse feedback from the same Google Sheet.

## 1. Download and install the skills

On GitHub, select **Code → Download ZIP** and extract the download, or clone the repository. Sign in to GitHub first if the repository requires access.

- **Codex and GitHub Copilot.** Open the downloaded folder as your working project. Both skills are in `.agents/skills/`. To use them in another project, copy the skill folders into that project's `.agents/skills/` directory.
- **Claude Code.** Open the downloaded folder as your working project. The entries in `.claude/skills/` point to the same skill folders. If those entries fail to resolve after extraction, replace them locally with copies of the two folders from `.agents/skills/`. For access across projects on your machine, copy the folders into `~/.claude/skills/`.

### Claude in the browser

From the downloaded folder, run this block in a shell. It builds one ZIP per skill using only the two listed files. A clone uses its current Git commit and an extracted download uses its local files.

```sh
(
  set -e
  mkdir -p dist
  for skill in job-application cover-letter; do
    if [ -e .git ]; then
      git archive --format=zip HEAD:.agents/skills \
        "$skill/SKILL.md" "$skill/references/tracker.md"
    else
      (cd .agents/skills && zip -q - "$skill/SKILL.md" "$skill/references/tracker.md")
    fi > "dist/$skill.zip"
  done
)
```

Upload both ZIPs from `dist/` in **Customize → Skills**. Supply your private settings in the conversation when needed and enable the Google Docs and Google Sheets connectors for live edits.

## 2. Configure your sources, tracker, and filenames

Copy `job-application.local.example.md` to `job-application.local.md` at the root of your working project. Fill in the master CV, STAR examples, and tracker you want the agent to reuse. Supply any of them in the conversation when needed. The local settings file is ignored by Git in this repository. If you copy the skills to another repository, add `job-application.local.md` to its ignore rules before filling it in.

Edit `CV filename template` and `Cover letter filename template` in that file to change how new drafts are named. Use `{role}` and `{company}` wherever you want the role title and employer name to appear. Submission copies use the draft name with the appropriate file extension.

Use the same Google Sheet with both skills and across agents if you want feedback to carry over. Your agent needs authenticated read and write access to the tracker and access to your source documents. With Google Docs write access, it can save tailored copies. With source text alone, it can still draft in chat or produce a local copy where supported.

If you already have an application tracker, use it if it has the following tabs and columns. To set up a new tracker, create a Google Sheet with these headers in row 1.

- **Applications** — Company, Role, Seniority, CV link, Cover letter link, Status, Stage reached.
- **Feedback** — Date saved, Applies to, Scope, Feedback.

Status can be plain text or a dropdown. Suggested options are Draft, Applied, In progress, Rejected, Offer received, Accepted, and Withdrawn. Keep Stage reached as free text so it can reflect the employer's actual process.

Use one writer per application when working across agents. If your Sheets connector only supports writes to specified cells, use one agent session at a time for all tracker updates.

## 3. Use the skills

In Codex, mention `$job-application` or `$cover-letter`. In Claude Code, invoke `/job-application` or `/cover-letter`. You can also ask the agent by name to use the installed skill.

- Ask the job-application skill to tailor your CV for a posting you supply.
- For a cover letter on its own, ask the cover-letter skill to draft or revise it using your STAR examples.
- With both skills installed, ask “Use job-application to tailor my CV and include a cover letter for this posting.” The job-application skill coordinates both drafts and records their links together.
- Say “For future cover letters, keep the opening to two sentences” to save a preference.
- Say “Mark my application for [role] at [company] as rejected. I reached the technical interview” to update the tracker.

When the posting requires a PDF or DOCX, the skills produce a submission copy in that format if the host supports it. The editable draft remains available for revisions.

**Review every change the skills produce and verify that all content is factual before submitting any application materials.**
