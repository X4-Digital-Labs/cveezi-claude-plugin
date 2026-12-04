---
name: review-resume
description: Review a resume or CV and give specific feedback. Use when the user asks for feedback on their resume or CV without naming a particular job.
---

Give honest, specific feedback on the user's resume.

1. Read the whole resume and ask which role and country they are targeting if it is not clear. Norms differ: US resumes usually have no photo and run one or two pages, UK CVs have no photo and run up to two pages, and Gulf CVs often include nationality, visa status and notice period.
2. Give the three changes that would help most, each with the original line and a rewritten version. Keep the user's facts, and mark missing metrics as `[add number]`.
3. Then note any problems with: a summary that could fit anyone, duties listed without results, unexplained abbreviations, and layouts that screening software may misread (tables, text boxes, text in images).
4. Use `search_resume_examples` and `get_resume_example` for a comparable sample if it would help. Examples are fictional: use them for structure and wording, never as the user's own experience.
5. If the user has a job in mind, switch to tailoring and call `check_resume_against_job`.

Rules:
- Do not give an overall score or a chance of getting hired. You have no data for one.
- Say what is already good when it is, and keep praise specific.
