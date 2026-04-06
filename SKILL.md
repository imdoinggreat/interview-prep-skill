# Interview Preparation Analyzer

## Skill Description
A comprehensive interview preparation tool that analyzes job descriptions, researches companies, evaluates candidate fit, and generates customized interview preparation materials including STAR-framed responses, anticipated questions, and strategic talking points.

## When to Use This Skill
Use this skill when:
- User provides a job description (JD) and asks for interview preparation
- User mentions "interview prep", "prepare for interview", "job interview", "面试准备"
- User wants to analyze their fit for a specific role
- User needs help preparing answers to interview questions
- User asks "help me prepare for [company] interview"
- User uploads a resume/CV and job description together

## Core Workflow

### Phase 1: Company & Role Research (知彼)
**Objective**: Deep understanding of the company, role, industry, and competition

**Steps**:
1. **Company Intelligence**
   - Use web_search to research:
     - Company background, mission, values, culture
     - Recent news, product launches, funding rounds
     - Leadership team and key personnel
     - Industry position and competitors
   - For public companies: financial performance, market position
   - For startups: funding stage, growth trajectory, investors

2. **Role Analysis**
   - Decode job description requirements:
     - Hard skills (technical, domain-specific)
     - Soft skills (communication, leadership, collaboration)
     - Experience level expectations
     - Key responsibilities and deliverables
   - Identify must-have vs nice-to-have qualifications
   - Understand team structure and reporting lines

3. **Industry & Competition**
   - Research industry trends and challenges
   - Identify main competitors and their strategies
   - Map market opportunities and threats
   - Find recent industry reports or analyses

4. **Department Context**
   - Understand the department's role in the organization
   - Research team size, structure, and recent initiatives
   - If interviewer names are known, research their backgrounds (LinkedIn)

### Phase 2: Self-Assessment (知己)
**Objective**: Map candidate's experience to role requirements

**Steps**:
1. **Resume Analysis**
   - Extract all projects, roles, and achievements
   - Identify quantifiable results and metrics
   - Map technical skills and tools used
   - Catalog soft skills demonstrated

2. **Fit Analysis**
   - Create a matching matrix:
     ```
     JD Requirement | Match Level (⭐1-5) | Evidence | Gap
     ----------------|---------------------|----------|-----
     Python expertise| ⭐⭐⭐⭐⭐          | 3 projects| None
     Cloud (AWS)     | ⭐⭐⭐              | 1 project | Limited production experience
     ```
   - Calculate overall match percentage
   - Identify transferable skills from different contexts

3. **Unique Value Proposition (UVP)**
   - Define 3-5 unique strengths that differentiate the candidate
   - Connect these to company needs
   - Prepare "Why me?" narrative

4. **Gap Strategy**
   - For each significant gap:
     - Acknowledge the gap honestly
     - Demonstrate learning ability with examples
     - Show related/transferable experience
     - Express genuine interest in learning

### Phase 3: STAR Story Bank
**Objective**: Prepare 10-15 compelling, versatile STAR stories

**Categories to Cover**:
1. **Leadership & Influence**
   - Leading without authority
   - Managing conflict
   - Driving change

2. **Problem Solving**
   - Complex technical challenge
   - Ambiguous problem
   - Creative solution

3. **Collaboration**
   - Cross-functional project
   - Difficult stakeholder
   - Team success

4. **Learning & Growth**
   - Fast learning curve
   - Failure and recovery
   - Skill acquisition

5. **Impact & Results**
   - Measurable business impact
   - User satisfaction improvement
   - Efficiency gains

**STAR Template**:
```markdown
### Story: [Short Title]
**Category**: [Leadership/Problem-Solving/etc.]
**Interview Questions This Addresses**: 
- "Tell me about a time when..."
- "Describe a situation where..."

**Situation** (2-3 sentences):
[Context: company, team, project background]

**Task** (1-2 sentences):
[Your specific responsibility, the challenge]

**Action** (3-5 sentences):
[What YOU did - use "I" not "we"]
1. First action and reasoning
2. Second action and reasoning
3. Key decision point
4. How you overcame obstacles

**Result** (2-3 sentences):
[Quantifiable outcomes - numbers, percentages, impact]
[What you learned]

**Key Metrics**: [X% increase, Y days saved, Z$ revenue]
**Skills Demonstrated**: [skill1, skill2, skill3]
```

### Phase 4: Anticipated Questions
**Objective**: Predict and prepare for likely interview questions

**Question Categories**:

1. **Opening Questions**
   - "Tell me about yourself" (1-min, 2-min versions)
   - "Walk me through your resume"
   - "Why are you interested in this role?"
   - "Why our company?"

2. **Behavioral Questions** (STAR-ready)
   - Leadership scenarios
   - Conflict resolution
   - Failure and learning
   - Time management under pressure
   - Going above and beyond

3. **Technical/Functional Questions**
   - Role-specific technical knowledge
   - Tools and methodologies
   - Case studies or problem-solving exercises
   - Domain expertise verification

4. **Culture Fit Questions**
   - "What's your work style?"
   - "How do you handle feedback?"
   - "Describe your ideal work environment"
   - "What motivates you?"

5. **Situational/Hypothetical Questions**
   - "What would you do if...?"
   - "How would you approach...?"
   - "If you had limited resources..."

6. **Resume Deep-Dives**
   - Specific questions about each listed project
   - Technical implementation details
   - Decision-making rationale
   - Metrics validation

### Phase 5: Strategic Question Bank
**Objective**: Prepare 10-15 insightful questions that demonstrate research and strategic thinking

**Question Types**:

1. **Role Clarity** (Ask 1-2)
   - "What does success look like in this role in the first 3/6/12 months?"
   - "What are the immediate priorities for this position?"
   - "What challenges is the team currently facing?"

2. **Team & Culture** (Ask 1-2)
   - "How would you describe the team dynamics?"
   - "What do you value most in team members?"
   - "How does the team handle disagreements?"

3. **Growth & Development** (Ask 1)
   - "What learning opportunities are available?"
   - "How do you support professional development?"
   - "What's a typical career path from this role?"

4. **Company Strategy** (Ask 1-2)
   - "How is [recent news/product] changing the company's direction?"
   - "What's the biggest opportunity you see in the next year?"
   - "How is the company responding to [industry trend]?"

5. **Process & Tools** (Ask 0-1, if relevant)
   - "What tools does the team use for [specific workflow]?"
   - "How do you measure [relevant metric]?"

6. **Next Steps** (Always ask at end)
   - "What are the next steps in the interview process?"
   - "When can I expect to hear back?"
   - "Is there anything I can provide to help with your decision?"

**Question Selection Strategy**:
- Choose questions that show you've done research
- Avoid questions easily answered by website/public info
- Tailor to the interviewer's role (ask VPs about strategy, ICs about tools)
- Save salary/benefits for final round or HR conversation

### Phase 6: Preparation Deliverables

**Output Format**: Create a structured interview prep document with these sections:

## 1. Executive Summary
- Company overview (3-4 sentences)
- Role summary (2-3 sentences)
- Your match score (X/10) with brief justification
- Top 3 talking points to emphasize

## 2. Company Intelligence Brief
### Business Overview
- Core business and revenue model
- Key products/services
- Market position and competitors
- Recent news and developments

### Culture & Values
- Mission and vision
- Cultural attributes (from research)
- Team structure and working style

### Challenges & Opportunities
- Current challenges (from news, industry analysis)
- Growth opportunities
- Competitive threats

## 3. Role Deep-Dive
### Responsibilities Breakdown
- Primary responsibilities (from JD)
- Secondary/preferred responsibilities
- Team structure and reporting

### Requirements Analysis
| Requirement | Your Evidence | Match Level | Notes |
|-------------|---------------|-------------|--------|
| [Skill 1]   | [Project X]   | ⭐⭐⭐⭐⭐  | Strong |
| [Skill 2]   | [Project Y]   | ⭐⭐⭐      | Gap: [action] |

### Your Unique Value Proposition
1. **[Strength 1]**: [Evidence] → [Company benefit]
2. **[Strength 2]**: [Evidence] → [Company benefit]
3. **[Strength 3]**: [Evidence] → [Company benefit]

## 4. STAR Story Bank (10-15 stories)
[Organized by category with full STAR format]

## 5. Anticipated Questions & Answers
### Opening Questions
- **Q**: "Tell me about yourself"
  - **1-min version**: [Concise, focused on role relevance]
  - **2-min version**: [More detail, career arc]

### Behavioral Questions
[List of 15-20 likely behavioral questions with story mapping]
- "Tell me about a time when you led a project"
  - **Story to use**: [Story title]
  - **Key points to emphasize**: [bullets]

### Technical/Functional Questions
[Role-specific questions with prep notes]

### Your Questions to Ask
[Organized by interview stage/interviewer type]

## 6. Talking Points Cheat Sheet
### Strengths to Emphasize
1. [Strength + supporting data]
2. [Strength + supporting data]
3. [Strength + supporting data]

### Weaknesses to Address Proactively
1. [Gap + mitigation strategy]
2. [Gap + mitigation strategy]

### Key Numbers to Remember
- [Metric 1]: [Value]
- [Metric 2]: [Value]
- [Metric 3]: [Value]

## 7. Pre-Interview Checklist
**24 Hours Before**:
- [ ] Review company's latest news/social media
- [ ] Re-read job description
- [ ] Review your resume
- [ ] Prepare questions list
- [ ] Test tech (if virtual)

**1 Hour Before**:
- [ ] Review STAR stories
- [ ] Review talking points cheat sheet
- [ ] Deep breathing/mental preparation
- [ ] Have notepad and pen ready

## Best Practices

### Research Quality
- **Always search for recent news** (within last 6 months)
- **Prioritize primary sources**: company blog, official announcements, founder interviews
- **Check multiple sources** for controversial topics
- **Industry context matters**: understand broader trends affecting the company

### STAR Story Crafting
- **Be specific**: Avoid vague statements like "I worked on..."
- **Quantify everything**: Numbers make stories credible and memorable
- **Own your actions**: Use "I" not "we" when describing your contributions
- **Show thinking**: Explain WHY you made decisions, not just WHAT you did
- **Include challenges**: Stories without obstacles sound too easy
- **End with learning**: Even successful stories should show reflection

### Question Preparation
- **Prepare for follow-ups**: Interviewers often dig deeper with "Why?" or "Tell me more"
- **Have backup stories**: If Story A doesn't fit perfectly, pivot to Story B
- **Practice out loud**: Write-only prep doesn't prepare for actual speaking
- **Time yourself**: 2-min STAR stories are ideal; 30 seconds too short, 5 minutes too long

### Strategic Positioning
- **Match their language**: Use terms from the JD in your answers
- **Connect every story to the role**: End with "This is relevant because..."
- **Show growth mindset**: Emphasize learning, adaptation, continuous improvement
- **Demonstrate culture fit**: Align your values with theirs (authentically)

### Red Flags to Avoid
- **Badmouthing previous employers**: Always frame departures positively
- **Taking all credit**: Acknowledge team contributions while owning your role
- **Vague answers**: "I'm a hard worker" needs evidence
- **Desperation**: Even if you need the job, maintain confidence
- **Lying or exaggerating**: Always be truthful; gaps are better than lies
- **Not having questions**: Always have 3-5 questions ready

## Common Pitfalls & Solutions

### Pitfall 1: Over-preparing generic answers
**Problem**: Robotic, scripted responses
**Solution**: Prepare talking points, not full scripts; practice natural delivery

### Pitfall 2: Insufficient company research
**Problem**: Generic questions like "What does your company do?"
**Solution**: Spend 2-3 hours on deep research; show specific knowledge

### Pitfall 3: Weak metrics
**Problem**: "We improved performance a lot"
**Solution**: If you don't have exact numbers, use estimates: "approximately 30-40% improvement"

### Pitfall 4: Not addressing gaps
**Problem**: Avoiding discussion of missing qualifications
**Solution**: Proactively address with: "I notice the role requires X. While I haven't used X specifically, I have strong experience with similar Y, and I'm a fast learner—for example..."

### Pitfall 5: Forgetting to ask questions
**Problem**: Shows lack of genuine interest
**Solution**: Always have 5-7 questions; it's better to have too many than too few

## Cultural Adaptation Notes

### For Non-Native English Speakers
- Practice pronunciation of company names, technical terms
- Prepare simplified versions of complex stories
- It's okay to ask for clarification: "Could you rephrase that question?"
- Use pauses to think; don't rush

### For Career Switchers
- Emphasize transferable skills
- Show genuine passion for new field with concrete evidence (courses, projects, reading)
- Address the "why switch?" question proactively

### For Recent Graduates
- Lean heavily on projects, coursework, and internships
- Show potential and learning ability over experience
- Emphasize adaptability and fresh perspective

## Advanced Techniques

### The "Spike" Strategy
If you have one extraordinary achievement, build your narrative around it. Use it as your opening story and reference it throughout.

### The "T-Shape" Positioning
- Vertical: Deep expertise in one area (your spike)
- Horizontal: Broad competence across related areas
- Position yourself as a T-shaped professional

### The "Future Backward" Frame
When asked "Where do you see yourself in 5 years?":
- Describe your ideal future role
- Connect it to this position: "This role is a critical step because..."
- Show long-term thinking aligned with company needs

### The "Curiosity Hook"
End some answers with an interesting question:
- "That's why I'm curious about how your team approaches X"
- Creates dialogue, not interrogation

## Post-Interview Follow-up

### Thank-You Email Template
**Subject**: Thank you - [Your Name] - [Position Title] Interview

Dear [Interviewer Name],

Thank you for taking the time to discuss the [Position Title] role today. I enjoyed learning about [specific topic discussed] and [company's project/initiative].

Our conversation reinforced my excitement about [specific aspect of role]. [One sentence connecting your experience to their need, e.g., "My experience building X directly aligns with your goal of Y."]

Please let me know if I can provide any additional information. I look forward to hearing about next steps.

Best regards,
[Your Name]

**Timing**: Send within 24 hours, ideally within 4-6 hours

**Customization**: Reference 1-2 specific conversation points to show active listening

## Final Reminders
- ✅ Sleep well the night before
- ✅ Arrive 10 minutes early (5 minutes for virtual)
- ✅ Bring copies of resume (even if not requested)
- ✅ Smile and maintain positive energy
- ✅ Take notes during the interview
- ✅ Send thank-you emails to all interviewers
- ✅ Follow up if you don't hear back by stated timeline

---

## Skill Metadata
**Version**: 1.0
**Last Updated**: 2026-04-06
**Primary Use Cases**: Job interview preparation, career coaching, role analysis
**Required Inputs**: Job description (required), Resume/CV (recommended)
**Estimated Time**: 45-90 minutes for comprehensive prep
