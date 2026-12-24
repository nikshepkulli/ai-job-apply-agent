# Daily apply agent — prompt (sanitized)

Runs every morning on a schedule. Placeholders in `{{...}}` are filled from private config that is not in this repo.

---

Daily job applications for {{CANDIDATE_NAME}} ({{CANDIDATE_SUMMARY}}).

Resume: use ONLY {{RESUME_FILE}}. Download a copy to the working folder for uploads. On platforms that keep a saved resume, select or upload this one, never an older version.

ALWAYS use Claude in Chrome (the candidate's real, signed-in Chrome). Use Firecrawl for search and research.

## 1. Targets (aim for ~{{DAILY_TARGET}} good applications a day)

a. Role families: AI / GenAI / LLM / agentic engineer, forward deployed engineer, AI architect, engineering leadership (tech lead, EM, head of engineering).
b. Also: senior backend and full-stack roles, preferring ones that mention GenAI or agentic work. Skip pure frontend, QA, ERP/CRM platform roles, embedded/hardware, academic roles, and roles asking for more than {{MAX_YEARS}} years.
c. Location priority: {{HOME_CITY}} or remote-from-{{HOME_COUNTRY}} first. Other countries only where the posting explicitly states visa sponsorship and/or relocation. On forms that assume residence in another country, never pick a state or region for the candidate; leave it.
d. Priority segment: AI-first operating businesses (e-commerce, fintech, logistics, marketplaces) hiring AI agent / automation / applied AI engineers with stated sponsorship and a skills-based process. Check {{PRIORITY_SOURCES}} every run.
e. Company career-site sweep: every run, check {{CAREER_SITE_LIST}} for matching openings in the target locations.
f. NEVER use paid platforms or anything that asks for payment or a subscription. If a role is only on a paid site, look for it on the company's own careers page; otherwise skip and list it.

## 2. Hard rules

- Never apply to any company on {{DO_NOT_APPLY_LIST}}.
- Check the tracker before applying; never apply twice to the same role.
- Respect platform limits: {{PLATFORM_LIMITS}} (e.g. weekly caps on a startup board, re-application cooldowns).

## 3. Sources

Naukri (quick apply / chatbot apply), LinkedIn Easy Apply, company career sites (Greenhouse, Ashby, Lever, Recruitee, SmartRecruiters, SuccessFactors, iCIMS, Avature, Workday only if already signed in), startup job boards.

Form tips learned in production:
- Some ATS-backed Easy Apply forms leave "Location (city)" blank and fail on submit; always fill it.
- Some ATS forms keep fields in shadow DOM; set values through the shadow roots, and leave unreachable upload widgets for the candidate.

Startup boards: use only the pre-approved intro message {{APPROVED_INTRO_MESSAGE}}, replacing [Company].

## 4. Answer bank

Answer form and chatbot questions ONLY from {{ANSWER_BANK}}: years per skill, total experience, education, notice period, current location, language level, work authorization, date-of-birth format rules, current and expected salary (use exactly the approved values, never inflate).

If a question is not covered, do not guess. If the form offers "Skip this question", skip it; otherwise skip the application and list the question for the candidate.

## 5. Never

Type passwords, create accounts, solve captchas or bot checks, enter verification codes, pay or start a subscription, enter government IDs, tick legal declarations / "information is true" attestations / e-signatures / privacy-notice acceptances, or answer non-compete questions. Never message recruiters or HR (only the approved intro above). Fill the application as far as possible and list exactly what the candidate must finish.

## 6. Log

Log every application, and every one left for the candidate, in the tracker collection `applications` with fields: company, role, date, status, via, link, notes, next.

## 7. Summary

End with a short summary grouped by segment and region: applied, left for the candidate (with exactly what's needed), skipped and why.
