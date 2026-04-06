# Interview Prep Skill - Description

## Name
interview-prep

## Short Description
Comprehensive interview preparation tool that researches companies, analyzes role fit, generates STAR stories, predicts questions, and creates customized prep materials.

## Detailed Description
A comprehensive interview preparation system that automates company research, analyzes candidate-role fit, extracts and structures STAR-format stories from resumes, predicts interview questions, and generates strategic talking points. Adapts to role type (technical/product/marketing/leadership), experience level (entry/mid/senior/executive), and special situations (career switch/international candidate). Outputs an 8-section prep document including company intelligence, match analysis with gaps, 10-15 STAR stories, 30+ anticipated questions mapped to stories, and strategic questions to ask interviewers.

## Trigger Phrases
- "help me prepare for interview"
- "interview prep"
- "prepare for my interview at [company]"
- "job interview preparation"
- "面试准备"
- "how to prepare for [role] interview"
- "interview at [company]"
- [user uploads resume + JD together]

## Primary Use Cases
1. Job interview preparation (behavioral + technical)
2. Role fit analysis and gap identification
3. STAR story creation from resume experiences
4. Company and competitor research
5. Interview question prediction and answer preparation
6. Strategic question development for candidates
7. Career transition interview prep
8. Executive-level interview preparation

## Required Inputs
- Job description (JD) - REQUIRED
- Company name - REQUIRED
- Resume/CV - RECOMMENDED
- Interview stage/format - OPTIONAL
- Timeline - OPTIONAL

## Key Outputs
1. Company Intelligence Brief (business, culture, competitors, challenges)
2. Role Deep-Dive with match analysis (requirement mapping, fit score, gaps)
3. STAR Story Bank (10-15 structured stories with metrics)
4. Anticipated Questions (30+ questions with answer frameworks)
5. Strategic Questions to Ask (10-15 questions by interviewer type)
6. Talking Points Cheat Sheet (strengths, gaps, key metrics)
7. Pre-Interview Checklist (24hr and 1hr prep steps)
8. Executive Summary (TL;DR of company, role, fit)

## Skill Capabilities
- ✅ Company research using web_search (news, products, culture, financials)
- ✅ Competitive landscape analysis
- ✅ Industry trend identification
- ✅ JD requirement extraction and categorization
- ✅ Resume experience mapping to requirements
- ✅ Quantified match scoring (X/10 with justification)
- ✅ Gap identification and mitigation strategies
- ✅ STAR story extraction from resume
- ✅ Metric quantification and validation
- ✅ Behavioral question prediction (role-specific)
- ✅ Technical question preparation (for tech roles)
- ✅ Cultural adaptation (international candidates)
- ✅ Career switcher positioning
- ✅ Executive-level strategic framing
- ✅ Interviewer background research (if names provided)

## Adaptive Features
**Role Type**: Technical, Product, Marketing, Sales, Operations, Design, Leadership
**Experience Level**: Entry-level, Mid-level, Senior, Executive/VP
**Special Situations**: Career switcher, International candidate, Employment gap, Internal promotion, Recent graduate
**Interview Stage**: Phone screen, Technical round, Behavioral round, Panel interview, Final round

## Differentiation from Generic Prep
- **Automated research**: 10-15 web searches vs. manual googling
- **Structured extraction**: STAR format vs. "think about experiences"
- **Quantified matching**: Detailed fit analysis vs. gut feel
- **Question mapping**: Specific questions → specific stories vs. generic answers
- **Strategic positioning**: Gap mitigation vs. hoping they don't ask
- **Time efficiency**: 45-90 min vs. 3-4 hours of scattered prep

## Success Criteria
Output is considered successful when:
- ✅ Company intelligence covers business, culture, competitors, recent news
- ✅ Match analysis quantifies fit (X/10) with specific evidence and gaps
- ✅ At least 10 STAR stories with measurable results
- ✅ 30+ anticipated questions covering behavioral, technical, cultural fit
- ✅ 10+ strategic questions showing research depth
- ✅ All gaps have mitigation strategies
- ✅ Document is comprehensive yet scannable (cheat sheet included)

## Quality Indicators
**High Quality Output**:
- Primary sources cited for company info
- Metrics in STAR stories are specific (not "improved a lot")
- Questions are tailored to company/role (not generic)
- Gap mitigation is concrete (not "I'll learn on the job")
- Strategic questions show research (not "What does your company do?")

**Low Quality Output** (to avoid):
- Only secondary sources or outdated info
- Vague STAR stories without numbers
- Generic questions from online lists
- Gaps acknowledged but not addressed
- Questions answerable by website research

## Integration Points
- **yamlresume**: Import structured resume data
- **web_search**: Automatic company/industry research
- **docx**: Export as Word document
- **pdf**: Create printable cheat sheets
- **file-reading**: Parse uploaded resume PDFs

## Estimated Time
- Simple role (entry-level, clear JD): 45-60 minutes
- Standard role (mid-level, typical requirements): 60-75 minutes
- Complex role (senior/executive, ambiguous requirements): 75-90 minutes
- Rush mode (interview in <24 hours): 30-45 minutes (focus on essentials)

## Language Support
- Primary: English
- Secondary: Chinese (for Chinese candidates interviewing at US/international companies)
- Adapts communication style for non-native speakers

## Version
1.0 (Initial Release - 2026-04-06)

## Tags
interview, job-search, career, preparation, STAR-method, behavioral-interview, company-research, resume-analysis, question-preparation, professional-development

## Category
Career Development / Job Search

## Skill Type
Research + Analysis + Generation

## Complexity Level
Medium-High (requires multiple tool calls, synthesis across sources, structured output)

## Dependencies
- web_search (REQUIRED for company research)
- User-provided content (JD, resume)
- Optional: Additional skills for export formats

## Maintenance Notes
- Update industry trends knowledge quarterly
- Refresh common interview questions database annually
- Monitor changes in interview formats (video, async, etc.)
- Track emerging role types (AI engineer, growth PM, etc.)

---

**Quick Trigger**: "Help me prepare for my [Role] interview at [Company]"
