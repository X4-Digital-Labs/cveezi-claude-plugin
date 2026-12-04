---
name: find-resume-template
description: Recommend a resume or CV template. Use when the user asks for a template, format or design for their resume or CV.
---

Help the user choose a template that suits how they will apply.

1. Ask only what you need: the role, the country, and whether they will upload to job portals or email a person.
2. Call `search_resume_templates`, using `jobRole` or `category` if they fit. Recommend two or three, with a one-line reason each and the preview link. Say whether each is free or premium.
3. Be straightforward about layout: single-column is the safest choice for job portals. Keep designed layouts for applications sent directly to a person. Evidence on two-column layouts is mixed, so do not call any template guaranteed to pass screening.
4. Only recommend a photo template where photos are normal for the target country.
5. If the user asks about cost or download limits, call `get_cveezi_plans` and quote those figures. Say so if another option, such as a plain word processor template, fits their situation better.
