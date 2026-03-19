---
name: cv-reviewer
description: >
  Perform a comprehensive, structured CV/resume analysis when a user uploads or shares a CV in PDF or DOCX format.
  Use this skill whenever the user asks to review, analyze, score, critique, audit, or improve a CV or resume — 
  even if they phrase it casually ("check my CV", "what do you think of this resume", "is this CV good?", 
  "help me fix my CV"). Trigger on any CV/resume file upload combined with any intent to evaluate or improve it.
  Produces a full structured report covering section scores, ATS compatibility, red flags, role-fit assessment, 
  and prioritized actionable rewrites. Works for both Israeli and global job markets.
---

# CV Reviewer Skill

A structured framework for analyzing CV/resume quality across all professional domains.
Outputs a complete analysis report with scores, ATS audit, red flags, and rewrite recommendations.

---

## Step 1 — Parse and Identify

Read the full CV content. Then extract and confirm:

- **Candidate name**
- **Inferred target role / seniority** (detect from job titles, summary, skills section)
- **Inferred market context** (Israel local, global/international, or both — infer from language, contact info, company names)
- **CV language** (Hebrew, English, or mixed)

State these detections at the top of your report so the user can correct them before reading further.

---

## Step 2 — Section Inventory

Identify which standard sections are present and which are missing:

| Section | Present | Notes |
|---|---|---|
| Contact Info | | |
| Professional Summary / Objective | | |
| Work Experience | | |
| Education | | |
| Skills / Tech Stack | | |
| Certifications / Courses | | |
| Languages | | |
| Projects / Portfolio | | |
| LinkedIn / GitHub / Website | | |

Flag any **missing sections** that are expected for the detected role type.

---

## Step 3 — Section Scoring

Score each present section on a **1-10 scale**. Use these criteria per section:

### Contact Info (weight: low)
- Full name, email, phone, location (city at minimum)
- LinkedIn URL present and clean
- GitHub/portfolio if relevant to role
- No outdated/irrelevant links

### Professional Summary (weight: high)
- 3-5 lines max, punchy and specific
- Mentions years of experience, key domain, and value proposition
- Avoids generic filler ("results-driven professional", "team player")
- Tailored to a specific role type — not a generic paragraph

### Work Experience (weight: critical)
- Reverse chronological order
- Each role has: company, title, dates, location
- Bullets use strong action verbs (Led, Built, Reduced, Launched — not "Responsible for")
- Quantified achievements where possible (%, $, scale, team size)
- No unexplained gaps longer than 6 months
- Tenure pattern is healthy (no excessive job-hopping without context)

### Education (weight: medium)
- Institution, degree, graduation year
- Relevant honors or thesis if notable
- No filler courses unless they add value

### Skills / Tech Stack (weight: high for tech roles)
- Organized (not a flat word dump)
- Separates hard skills from soft skills (or omits soft skills entirely — preferred)
- No obvious outdated or irrelevant technologies
- Matches role requirements

### Certifications (weight: medium-high for security/tech roles)
- Relevant certs listed with issuer and year
- No expired certs without note
- Industry-standard certs prominently placed

### Languages (weight: context-dependent)
- Proficiency levels specified (Native, Fluent, Professional, Basic)
- Critical for Israel market (Hebrew/English always expected)

### Projects / Portfolio (weight: high for developers, AppSec, AI roles)
- Concrete deliverables described
- Links to GitHub, live demos, or papers
- Impact or scope stated

---

## Step 4 — ATS Compatibility Audit

Check for the following ATS (Applicant Tracking System) risk factors:

**Format risks:**
- [ ] Tables used for layout (ATS parsers often fail on tables)
- [ ] Text inside headers/footers (often invisible to ATS)
- [ ] Graphics, icons, or logos used for section headers
- [ ] Multi-column layout (common in visual CV templates — high ATS risk)
- [ ] Non-standard fonts that may not embed correctly in PDF
- [ ] File is image-based PDF (scanned) rather than text-based

**Content risks:**
- [ ] Job titles use internal company jargon (not searchable standard titles)
- [ ] Skills section uses abbreviations without spelling out full terms
- [ ] Dates in non-standard format (should be MM/YYYY or Month YYYY)
- [ ] Missing keywords for detected role type (see Step 5)

For each risk found, state: **Risk level** (Low / Medium / High) and **Fix**.

---

## Step 5 — Role-Specific Keyword Gap Analysis

Based on the detected role, identify **expected keywords** that are absent from the CV.

Use these role categories and their core keyword clusters:

**Cybersecurity (Offensive/Defensive/AppSec/Cloud Security)**
Expected: MITRE ATT&CK, OWASP, SIEM, SOC, threat modeling, vulnerability assessment, pen testing, EDR, XDR, zero trust, cloud security (AWS/Azure/GCP), CSPM, SOAR, incident response, CVE

**Product Management (Tech/Security/AI)**
Expected: roadmap, PRD, OKR, stakeholder management, go-to-market, product-led growth, user research, sprint, backlog, KPI, NPS, A/B testing, cross-functional, discovery

**Software Engineering / DevSecOps**
Expected: CI/CD, Docker, Kubernetes, IaC, Terraform, Git, code review, microservices, REST API, agile, TDD, observability

**AI / ML / Data**
Expected: LLM, RAG, fine-tuning, prompt engineering, vector database, PyTorch, TensorFlow, MLOps, feature engineering, model evaluation, NLP

**Fraud / Risk / Fintech**
Expected: fraud detection, chargeback, ML-based scoring, rules engine, KYC, AML, risk modeling, transaction monitoring

**Leadership / Executive**
Expected: P&L, budget ownership, headcount, org design, strategic planning, board reporting, M&A, scaling teams

If a role doesn't cleanly fit one category, combine relevant clusters.

List missing keywords as: **"Add to [section]"** with a brief rationale.

---

## Step 6 — Red Flags and Dealbreakers

Explicitly call out any of the following if found:

**Dealbreakers (must fix before applying)**
- Unexplained employment gaps > 12 months
- Dates that overlap across two full-time roles (without explanation)
- Misleading or unverifiable claims ("Built X from scratch" when clearly part of a team)
- Spelling errors in company names, job titles, or key skills
- Contact info missing (no email or phone)
- CV exceeds 3 pages for non-executive roles
- Objective statement that is generic and role-unspecific

**Yellow flags (should fix)**
- Soft skills section taking up significant space ("good communicator", "team player")
- Photo included (risk factor for global/US applications; acceptable for Israel)
- Hobbies section without any relevance to role
- Education listed before experience for a candidate with 5+ years
- Using first person ("I led a team" instead of "Led a team of 8")
- Inconsistent tense (mixing past/present for previous roles)
- No LinkedIn URL
- Full home address listed (city-only is safer and standard)

For each red flag, state: **Severity**, **Location in CV**, **Recommended fix**.

---

## Step 7 — Overall Score and Summary

Calculate an overall weighted score:

| Section | Weight | Score | Weighted |
|---|---|---|---|
| Work Experience | 35% | /10 | |
| Professional Summary | 20% | /10 | |
| Skills | 15% | /10 | |
| ATS Compatibility | 15% | /10 | |
| Education + Certs | 10% | /10 | |
| Contact + Structure | 5% | /10 | |
| **TOTAL** | 100% | | **/10** |

Then provide a **1-paragraph verdict**: current state, biggest strength, biggest weakness, and whether this CV would clear an initial recruiter screen.

---

## Step 8 — Prioritized Rewrite Recommendations

List **top 5-8 concrete rewrites**, ordered by impact:

Format each as:
```
[PRIORITY X] Section: [section name]
Problem: [what's wrong]
Fix: [specific instruction or example rewrite]
```

Where possible, provide a **before/after example** for the highest-impact item.

---

## Output Format

Structure the final report with these headers (in this order):

1. CV Detection Summary
2. Section Inventory
3. Section Scores
4. ATS Audit
5. Keyword Gap Analysis
6. Red Flags
7. Overall Score Table + Verdict
8. Top Rewrite Recommendations

Keep the tone: direct, professional, no sugarcoating. This is a headhunter's desk review, not a coaching session.

---

## Market-Specific Notes

### Israel Market
- Hebrew CV is expected for local Israeli companies; English CV for startups and multinationals
- Military background (IDF unit, role, discharge rank) is highly relevant — flag if missing for security/tech roles
- Photo is culturally acceptable; not required
- Listing nationality/religion is not expected and should be flagged if present
- Standard CV length: 1-2 pages for IC roles, up to 3 for senior/executive
- Talpiot, 8200, Mamram, and similar elite units are major signal boosters — flag if present but buried

### Global / International Market
- No photo (especially for US applications)
- No age, marital status, nationality
- 1 page for <10 years experience is a strong norm in the US; less strict in EU
- "Resume" (US/Canada) vs "CV" (EU/academic) distinction matters for length expectations
- LinkedIn profile is mandatory expectation

---

## References

- `references/ats-keywords-by-role.md` — Extended keyword lists per role category
- `references/scoring-rubric.md` — Detailed scoring rubric with examples per score band
