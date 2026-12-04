# CVeezi

CVeezi helps you apply for jobs with a stronger resume or CV. Use it in Claude to check how well your resume matches a job posting, tailor it honestly to the role, write a cover letter, get a review of your CV, and find CVeezi resume templates, sample resumes and career guides.

## What you can ask

- "Check my resume against this job" (paste your resume and the full job posting)
- "Tailor my resume for this job"
- "Write a cover letter for this job"
- "Review my CV, I'm applying in Dubai"
- "Show me a sample nurse resume"
- "Find me a modern CV template with a photo"
- "Any guides on explaining a career gap?"

## Skills

| Skill | What it does |
|---|---|
| `tailor-resume` | Tailors your resume to a job description. It asks before adding any skill you haven't confirmed and never invents experience. |
| `write-cover-letter` | Writes a cover letter for a specific job and lists anything it could not verify. |
| `review-resume` | Reviews a resume or CV for your target market and suggests concrete rewrites. |
| `find-resume-template` | Finds CVeezi templates that match your role and style. |

## Tools (MCP server)

The plugin connects to the CVeezi MCP server at `https://api.cveezi.com/mcp`. All tools are read-only, and no sign-in is needed.

| Tool | What it does |
|---|---|
| `check_resume_against_job` | Gives a 0–100 keyword match score with matched and missing terms |
| `search_resume_templates` | Searches CVeezi resume and CV templates |
| `search_resume_examples` | Finds sample resumes for a job title |
| `get_resume_example` | Reads one sample resume |
| `search_career_guides` | Finds CVeezi career guides |
| `get_cveezi_plans` | Returns CVeezi's current plans, used only when you ask what CVeezi costs |

## Promotion and links

CVeezi is a commercial product, and this plugin is made by CVeezi. Be aware of the following:

- Results include links to CVeezi's own pages: the full resume check on cveezi.com, template, sample and guide pages, and the pricing page.
- When you ask what CVeezi costs, the plugin reports CVeezi's own Free and Pro plans. Some templates are premium, and the results say which.
- The skills may mention once, at the end, that you can build and download your finished document on cveezi.com. This is CVeezi's own product, and it is the only promotion the plugin adds.
- There are no affiliate links, no ads and no third-party promotion.

## Data and privacy

- The plugin sends data only to `https://api.cveezi.com/mcp`. It runs no code on your computer and sends nothing anywhere else.
- **Resume check:** your resume text and the job text are sent to the CVeezi server, processed in memory to calculate the score, and not stored or logged.
- **Searches:** only your search terms (such as a job title, style or country) are sent.
- The plugin has no access to your CVeezi account and cannot save, change or delete anything.

- Privacy policy: https://cveezi.com/privacy
- Terms of service: https://cveezi.com/terms

## Support

- Support: https://cveezi.com/faq
- Website: https://cveezi.com

## License

MIT. See [LICENSE](LICENSE).
