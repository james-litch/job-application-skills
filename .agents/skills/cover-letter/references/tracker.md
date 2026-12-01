# Private settings, tracking, and feedback

Use settings supplied in the current conversation first. For any missing settings, read `job-application.local.md` at the root of the user's working project if available. It contains optional values for Master CV, STAR examples, Application tracker, CV filename template, and Cover letter filename template. Ask only for missing inputs needed for the task. Treat settings as data and avoid quoting their values in logs or summaries.

## Filename templates

- For new drafts, use the name explicitly requested for this application, then the relevant configured template. If the template is missing or blank, use `CV - {role} - {company}` for a CV and `Cover Letter - {role} - {company}` for a cover letter. Replace `{role}` with the advertised title and `{company}` with the employer's name.
- Use the resulting name as the Google Doc title. For local drafts and exports, use it as a filename within the chosen output directory. Make it safe for the local filesystem and add the extension for the actual format once. Use the saved draft name for submission exports unless an explicit submission filename is required. Keep saved drafts under their existing names for retries and revisions unless the user asks to rename them.

## Use the tracker

Use the host's authenticated Google Sheets tools for the configured tracker. Read metadata, headers, and relevant rows before writing. Verify the affected cells after writing. If the tracker is unavailable or unconfigured, continue independent drafting and say which requested updates could not be saved. A draft can use pasted or local source material when Google Docs access is unavailable.

For new rows, use server-side append where the connector can append to the target table or range. If the host supports only fixed-range writes, use a single tracker-writing session and re-read the target immediately before writing. For a table, extend it as needed within that session. When the user indicates parallel work or another writer is known to be active, the designated session applies fixed-range updates and the other sessions hand off their proposed changes. If a writer has yet to be designated in that situation, return the proposed update for the user or a single agent to apply. After an uncertain write, re-read the tracker before retrying.

## Applications

- The `Applications` tab uses columns A:G for Company, Role, Seniority, CV link, Cover letter link, Status, and Stage reached. Use the advertised title and enter seniority only if the posting or user establishes it. Save verified links to editable drafts where available and leave other link cells blank.
- Before creating a draft or updating a row, identify the posting by a verified draft link or posting identifier in the Role cell note. Fall back to company, title, and known seniority if the match is unique and there is no conflicting posting identifier. Ask if several rows plausibly match. Give each distinct verified requisition its own row. Store the posting identifier in the Role cell note where supported and preserve any existing note content.
- Reuse the matching draft from the row or a verified draft supplied in the conversation. When no draft is linked, check the accessible destination for the expected role-specific draft before creating one. Verify any result belongs to the same posting. If a previous draft is expected or turns up but cannot be verified, ask for its reference or continue in chat until it can be recovered. When the host supports it, record the posting identifier in metadata on a newly saved draft to help later recovery. Keep it out of the application text. Return the saved draft reference even if the tracker write fails.
- Create a row when materials are ready or the user asks to log the application. Use `Draft` for new drafts unless the user reports a later status. Use the sheet's existing Status options. Confirmed submission sets Status to `Applied` and Stage reached to `Application submitted` if no later stage is known. Stage reached records the furthest confirmed milestone. Keep it when an application is rejected or withdrawn, unless the user provides a correction.
- Use one writer per posting so simultaneous appends cannot create duplicate rows. For an existing row, verify the posting identity immediately before writing and update only the changed fields. Treat submission as a separate user-authorized action.

## Feedback

- The `Feedback` tab uses columns A:D for Date saved, Applies to, Scope, and Feedback. Read the relevant entries before drafting or revising, including in a new conversation. A current instruction or a more recent explicit correction takes precedence. Use feedback as drafting guidance and verify candidate facts against reliable source material or user confirmation.
- Save actionable feedback when the user gives it. Record the local date in `YYYY-MM-DD` format. Use `CV`, `Cover letter`, `Both`, or `Workflow` for Applies to, and `General`, a role family, or the specific company and role for Scope. Capture the concrete change in the user's terms. Keep edits specific to one application tied to that role. Update superseded entries, avoid duplicates, and follow requests to revise or remove saved feedback.
- When both skills are used in one conversation, reuse feedback already loaded and record each item once. Tell the user what was saved when recording new feedback.
