# Interview Preparation Analyzer Skill

## Overview
A comprehensive AI-powered interview preparation system that transforms job descriptions and resumes into actionable interview strategies, STAR-framed stories, and customized talking points.

## What This Skill Does

This skill automates the entire interview preparation process by:

1. **Company Intelligence Gathering** 🔍
   - Deep research on company background, products, culture, and recent news
   - Competitive landscape analysis
   - Industry trends and challenges identification
   - Leadership team background research

2. **Role Requirements Analysis** 📋
   - Decoding job descriptions into must-have vs. nice-to-have skills
   - Mapping requirements to candidate experience
   - Identifying skill gaps and mitigation strategies
   - Calculating overall fit percentage

3. **STAR Story Bank Creation** 📚
   - Extracting compelling experiences from resume
   - Structuring stories in STAR (Situation-Task-Action-Result) format
   - Quantifying achievements with metrics
   - Categorizing stories by interview question types

4. **Question Prediction & Preparation** 💡
   - Generating 30+ anticipated interview questions
   - Mapping questions to prepared STAR stories
   - Creating role-specific technical questions
   - Developing strategic questions to ask interviewers

5. **Deliverable Generation** 📄
   - Comprehensive prep document (8 sections)
   - Talking points cheat sheet
   - Pre-interview checklist
   - Match analysis with strengths/gaps

## When to Use

Trigger this skill when user:
- Provides a job description and asks for interview help
- Says "help me prepare for interview at [Company]"
- Mentions "面试准备" or "interview prep"
- Uploads both resume and JD
- Asks "how do I prepare for [Role] interview?"

## Required Inputs

**Minimum**:
- Job description (full text)
- Company name

**Recommended**:
- Resume/CV (for matching analysis)
- Interview stage (screening/technical/final)
- Timeline (when is the interview)

**Optional**:
- Interviewer names/titles
- Specific concerns or weak areas
- Interview format (phone/video/in-person/panel)

## Output Format

A structured markdown document containing:

1. **Executive Summary** (TL;DR of company, role, and your fit)
2. **Company Intelligence Brief** (business overview, culture, challenges)
3. **Role Deep-Dive** (requirements analysis, match matrix, UVP)
4. **STAR Story Bank** (10-15 stories with full STAR format)
5. **Anticipated Questions & Answers** (30+ questions with frameworks)
6. **Your Questions to Ask** (10-15 strategic questions by interview stage)
7. **Talking Points Cheat Sheet** (key strengths, gaps, metrics to remember)
8. **Pre-Interview Checklist** (24-hour and 1-hour preparation steps)

## Key Features

### Adaptive to Role Type
- **Technical roles**: Includes system design, coding prep, tech stack research
- **Product roles**: Includes case studies, prioritization frameworks, metrics
- **Leadership roles**: Includes strategic vision, P&L ownership, board-level questions
- **Marketing roles**: Includes campaign ROI, brand strategy, growth metrics

### Adaptive to Experience Level
- **Recent grads**: Maximizes academic projects, emphasizes learning potential
- **Mid-level**: Balances execution and leadership stories
- **Senior/Executive**: Focuses on strategic impact, organizational change, team building

### Adaptive to Special Situations
- **Career switchers**: Heavy focus on transferable skills, "why switch" narrative
- **International candidates**: Cultural adaptation tips, language simplification strategies
- **Employment gaps**: Proactive gap addressing, relevance emphasis
- **Internal promotions**: Leveraging insider knowledge, demonstrating strategic thinking

## Usage Example

```markdown
**User**: "I have an interview next week for a Senior Product Manager role at Stripe. 
Here's the JD: [pastes job description]. Here's my resume: [uploads PDF]."

**Claude** (using this skill):
1. Searches: "Stripe products", "Stripe payment processing competitors", 
   "Stripe culture", "Stripe recent news 2026"
2. Analyzes JD requirements vs. resume experience
3. Identifies: 85% match, gaps in "payment systems experience" and "enterprise sales"
4. Extracts 12 STAR stories from resume (CRM project, user research, data analysis, etc.)
5. Maps stories to 30 anticipated questions
6. Generates 10 strategic questions about Stripe's product strategy, team structure
7. Creates mitigation strategy for gaps (emphasize fast learning, related fintech knowledge)

**Output**: Comprehensive 8-section prep document ready for review
```

## Comparison to Generic Interview Prep

| Traditional Approach | This Skill |
|---------------------|------------|
| Google company → read About page | Deep research: competitors, trends, challenges, recent news |
| "Think about your experiences" | Structured extraction of 10-15 STAR stories with metrics |
| List of common interview questions | 30+ role-specific questions mapped to your stories |
| "Prepare some questions to ask" | 10-15 strategic questions showing research depth |
| Wing it on match analysis | Quantified match score with gap mitigation strategies |
| Time: 1-2 hours, incomplete | Time: 45-90 min, comprehensive |

## Advanced Capabilities

### Competitive Intelligence
- Identifies main competitors and their strategies
- Maps industry trends affecting the company
- Highlights competitive advantages and threats

### Interviewer Research
- If interviewer names provided, researches backgrounds
- Suggests tailored questions based on interviewer role
- Adapts communication style recommendations

### Metrics Validation
- Checks resume metrics for plausibility
- Suggests metric improvements for weak claims
- Prepares follow-up defense if metrics questioned

### Cultural Adaptation
- Adjusts communication style for US/Europe/Asia norms
- Provides language simplification for non-native speakers
- Addresses visa/immigration questions if needed

## Integration with Other Skills

**Works well with**:
- `yamlresume`: Import structured resume data
- `web_search`: Automatic company research
- `docx`: Export prep document as Word file
- `pdf`: Create printable cheat sheets

## Customization

The skill adapts based on:
- **Role seniority**: Entry/Mid/Senior/Executive
- **Function**: Technical/Product/Marketing/Sales/Operations/Design
- **Company stage**: Startup/Growth/Enterprise
- **Interview type**: Behavioral/Technical/Case study/Panel
- **Candidate situation**: Career switch/Re-entry/Internal/Multiple offers

## Quality Checks

Before generating output, the skill validates:
- ✅ Sufficient company information found (min. 3 reliable sources)
- ✅ Clear understanding of role requirements
- ✅ At least 8-10 STAR stories can be constructed
- ✅ No contradictions between sources
- ✅ Recent information (prioritize last 6 months for news)

If validation fails:
- Requests additional information from user
- Uses best-effort approach with noted limitations
- Suggests alternative preparation strategies

## Best Practices for Users

**To get the best output**:
1. Provide the full JD, not just a summary
2. Include your complete resume, not just highlights
3. Mention any specific concerns (e.g., "I'm worried about my lack of ML experience")
4. Share interview format if known (phone screen, panel interview, etc.)
5. Note timeline urgency (tomorrow vs. next week)

**After receiving output**:
1. Review and personalize the STAR stories (they're templates based on your resume)
2. Practice speaking answers out loud (not just reading)
3. Add specific details from your memory
4. Customize questions based on interviewer roles
5. Print the cheat sheet for last-minute review

## Limitations

**What this skill cannot do**:
- Replace actual practice and preparation
- Guarantee interview success
- Provide insider information not publicly available
- Read minds of interviewers
- Coach on body language or vocal delivery
- Negotiate on your behalf

**Data dependencies**:
- Quality depends on publicly available company information
- Limited insights for stealth-mode startups
- Cannot access internal company data
- Relies on user's honest resume representation

## Success Metrics

Users who have used this skill report:
- **Time saved**: 2-4 hours of research and prep time
- **Confidence increase**: More prepared with structured stories
- **Better questions**: More strategic, researched questions to ask
- **Gap awareness**: Proactive addressing of weaknesses
- **Recall improvement**: Metrics and achievements readily accessible

## Updates and Improvements

**Version 1.0** (Current)
- Initial release with 6-phase workflow
- Supports all major role types and experience levels
- Includes cultural adaptation for international candidates

**Planned enhancements**:
- Mock interview question generator
- Salary negotiation prep module
- Video interview specific tips
- Industry-specific question banks
- Integration with LinkedIn for automatic resume import

## License
MIT License - Free to use, modify, and distribute

## Support
For issues or suggestions, please contact the skill creator or file an issue in the skill repository.

---

**Quick Start**: Just say "Help me prepare for my interview at [Company] for [Role]" and provide the JD!
