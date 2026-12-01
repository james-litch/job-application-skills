---
name: job-application
description: Tailor a CV or resume to a job posting, review ATS readiness, and maintain the user's application tracker. Use for CV drafts, revisions, or feedback, combined CV and cover letter requests, application outcomes or hiring-stage updates, application workflow feedback, and explicit job-application requests. Route cover-letter-only drafting, revisions, and feedback to cover-letter.
---

# Job application

Prepare a role-specific copy of the user's CV and return it with ATS-readiness feedback. Treat application submission as a separate request.

## Load settings and feedback

- Read `references/tracker.md` in this skill folder for private settings, tracking, and feedback. Read relevant saved feedback before tailoring or revising a CV. Save actionable feedback when the user gives it, including follow-ups that only contain feedback.
- If the user provides only a status or hiring-stage update, record it against the matching application. For feedback-only and tracker-only requests, skip the CV drafting and review steps.
- Resolve the application row and any saved CV before creating a document. For a CV-only request, record the verified CV on the matching row when the tracker is available. Preserve any existing cover letter link, status, and stage unless the user gives an update.

## Read the role and CV

- Open the posting and read the full description, including the role title, employer, responsibilities, essential and desirable criteria, and any stated CV or file-format requirements. Prefer the employer's posting. If the link is inaccessible, use an accessible official listing for the same role when available or ask for the job description.
- Use the CV supplied for this role or the master CV from private settings. Read the full CV and inspect its structure before editing. Use the host's Google Drive and Docs tools when working with a Google Doc. If the source cannot be read, ask for a readable file or pasted text.
- Map the role's most important criteria to evidence in the CV. Ask concise, targeted questions when an answer would materially improve the fit, such as whether the user has experience with a required tool or can substantiate outcomes with figures. Ask related questions together and continue with supported work while awaiting answers. Use the CV and confirmed answers as the source of truth for claims about the candidate.

## When the user asks for both documents

- Use the `cover-letter` skill for the letter. If the host cannot invoke it directly, read and follow its installed instructions. If it is unavailable, complete the CV and report what remains. Reuse the resolved tracker row, recover any existing verified letter, and gather the relevant STAR examples and saved feedback.
- When a subagent can start with a scoped handoff and the letter can be drafted independently, delegate drafting the letter while you tailor the CV. Give it the `cover-letter` drafting instructions, employer and role, relevant posting criteria and format requirements, selected STAR evidence, applicable feedback, and current letter text for a revision. Include only the verified CV evidence needed for the letter. Ask it to return the draft, supporting evidence, and unresolved questions in draft-only mode. Draft the letter directly if delegation is unavailable or the handoff fails.

## Tailor the copy

- Reopen the verified role-specific draft for a retry or revision. Name a new draft using the configured CV filename template or the name the user specifies for this application. Copy the master if possible to preserve its formatting. If Google Docs creation is unavailable, produce a local copy in a supported format or return the tailored draft in chat. Keep the source intact.
- Prioritize relevant achievements, skills, and scope in the summary and experience bullets. Use wording from the posting where it accurately describes the user's experience. Preserve job titles, employers, dates, qualifications, and figures unless the user confirms a correction. Treat unsupported requirements as gaps or questions.
- Keep the existing layout where it is readable and suitable for the role. Use recognizable headings and readable dates. Simplify formatting when it could interfere with extraction or when the posting gives specific instructions. Reopen the copy to verify the content and inspect its structure before review.
- Use plain, specific language in CV edits and any job description or application summaries you write. Avoid stock phrases and em dashes. Use separate sentences or separate bullets for independent thoughts instead of joining them with semicolons. Keep concise CV bullets where they read naturally. Check the prose you wrote for both punctuation marks before delivery.

## Delegate the ATS review

- After editing, hand the review to a subagent and wait for its findings. Give it the posting, the tailored CV text and relevant layout details, and the original evidence or confirmed answers needed to check claims. Omit contact details where feasible while describing their placement. Ask it to review independently and return findings without editing the document.
- Ask the reviewer to check essential criteria coverage, accurate keyword use, job titles and dates, headings and reading order, likely text-extraction issues, and any stated submission-format requirements. Request prioritized findings that cite a specific requirement and CV section, suggest concrete edits where the evidence supports them, and identify genuine gaps or items needing confirmation. Frame the results as an ATS-readiness review. Report actual parsing only if tested, and attribute any measured result to the tool used.
- If delegation is unavailable, perform an ATS-readiness review directly and disclose who performed it.

## Deliver the application materials

- For a combined application, collect any delegated draft and check the letter against the CV and source evidence before saving it. Resolve inconsistencies in repeated claims such as job titles, dates, responsibilities, and results. Follow the cover-letter delivery instructions to save and verify the editable letter and any requested submission copy.
- The main agent owns the tracker and feedback writes. Record the verified document links together on the resolved row. If one draft cannot be completed, record whichever document was saved and report the remaining work.

- If the posting or user specifies PDF, DOCX, or another submission format, export or generate that file where supported and keep the editable draft. If the requested format differs from the employer's, provide both when supported and identify the submission copy. Reopen the exports to verify type, content, and layout where the host can render them. If a file cannot be produced or a check cannot be run, say what is outstanding.
- Return the saved draft and any verified submission copy, a short summary of changes, and the highest-priority ATS suggestions and outstanding questions. Present the ATS suggestions for the user's consideration unless they ask to apply them. Return the saved draft reference even if tracking fails. Confirm tracker and saved-feedback updates or state which could not be saved.
