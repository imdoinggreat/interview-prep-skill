# 🎯 Interview Prep Skill

> An AI-powered comprehensive interview preparation system that automates company research, analyzes candidate-role fit, generates STAR stories, and creates customized prep materials.

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Version](https://img.shields.io/badge/version-1.0-green.svg)
![Language](https://img.shields.io/badge/language-English%20%7C%20中文-orange.svg)
![AI](https://img.shields.io/badge/AI-Claude-purple.svg)

**Languages:** English | [简体中文 (Chinese)](README_CN.md)

📘 **[Detailed Usage Guide: How to Use with Claude →](HOW_TO_USE_WITH_CLAUDE.md)**

---

## ✨ Features

- 🔍 **Automated Company Research**: Deep dive into company background, products, competitors, industry trends, and recent news
- 📊 **Quantified Fit Analysis**: Calculate match percentage (X/10) with detailed gap identification and mitigation strategies
- 📚 **STAR Story Generation**: Extract and structure 10-15 compelling stories from your resume with quantifiable metrics
- 💬 **Question Prediction**: Generate 30+ role-specific interview questions with answer frameworks
- ❓ **Strategic Questions**: Create 10-15 insightful questions to ask interviewers showing research depth
- 📄 **Complete Prep Document**: 8-section comprehensive interview preparation guide (45-90 min output)

---

## 🚀 Quick Start

### 💡 Three Ways to Use This Skill

**You don't need to "install" anything!** Choose the method that works best for you:

#### Method 1: Direct Use (Easiest ⭐ Recommended for Everyone)

1. Open [Claude.ai](https://claude.ai)
2. Start a new conversation
3. Describe what you need clearly:

```
"Help me prepare for my [Company] [Role] interview.

Please do the following:
1. Deep research on [Company] (products, competitors, recent news)
2. Analyze job requirements vs. my resume (calculate match score)
3. Extract 10-15 STAR stories from my experience
4. Predict 30+ interview questions and map them to stories
5. Generate 10+ strategic questions I should ask
6. Output complete 8-section prep document

Here's the JD: [paste job description]"
```

4. Upload your resume PDF
5. Wait 45-90 minutes for Claude to complete the analysis

**That's it!** No installation, no configuration needed. Claude will follow the workflow automatically.

📘 **[Read Full Usage Guide →](HOW_TO_USE_WITH_CLAUDE.md)** for detailed steps, troubleshooting, FAQ, and advanced tips.

---

#### Method 2: Add to Claude Projects (For Pro/Team Users)

If you have Claude Pro or Team with Projects feature:

1. Create new Project: "Interview Prep Assistant"  
2. Add Custom Instructions from `SKILL.md`  
3. Now simply say "prepare my interview" in that project  
4. Claude automatically follows the workflow  

**Advantage**: Claude "remembers" the methodology across conversations.

---

#### Method 3: Manual Execution (Learn & Control)

Want to understand the methodology deeply?

1. Download this repository
2. Read `SKILL.md` (the complete 6-phase workflow)
3. Execute each phase yourself or ask Claude to help with specific steps
4. Full control over every aspect

---

### For Job Seekers (Quick Version)

Simply ask Claude:
```
"Help me prepare for my [Role] interview at [Company]"
```

Then provide:
- ✅ Job description (JD) - **REQUIRED**
- ✅ Your resume - **RECOMMENDED**
- Optional: Interview stage, timeline, specific concerns

**Output**: A comprehensive 8-section prep document including:
1. Executive Summary (TL;DR)
2. Company Intelligence Brief
3. Role Deep-Dive with Match Analysis
4. STAR Story Bank (10-15 stories)
5. Anticipated Questions (30+)
6. Strategic Questions to Ask
7. Talking Points Cheat Sheet
8. Pre-Interview Checklist

**Time**: 45-90 minutes from request to complete document

---

## 📖 Documentation

| File | Description |
|------|-------------|
| **[QUICK_START_CN.md](QUICK_START_CN.md)** | 🇨🇳 3-minute Chinese quick start guide |
| **[SKILL.md](SKILL.md)** | 📘 Core implementation logic (6-phase workflow) |
| **[EXAMPLES.md](EXAMPLES.md)** | 💡 6 detailed real-world scenarios |
| **[DESCRIPTION.md](DESCRIPTION.md)** | 🏷️ Technical specifications & metadata |
| **[INDEX.md](INDEX.md)** | 🗂️ File structure and navigation guide |

---

## 💡 What Makes This Different?

| Traditional Approach | Interview Prep Skill |
|---------------------|---------------------|
| Manual googling → read About page | Automated research: 10+ searches covering competitors, trends, news |
| "Think about your experiences" | Structured extraction of 10-15 STAR stories with metrics |
| Generic question lists from internet | 30+ role-specific questions mapped to YOUR stories |
| "Prepare some questions" | 10-15 strategic questions showing deep research |
| Gut feel on fit | Quantified match score with gap mitigation strategies |
| **Time: 3-4 hours, incomplete** | **Time: 45-90 min, comprehensive** |

---

## 🎯 Use Cases & Adaptability

### Role Types
✅ Technical (Engineering, Data Science, DevOps)  
✅ Product (PM, APM, Product Operations)  
✅ Marketing (Brand, Growth, MarTech)  
✅ Design (UX, UI, Product Design)  
✅ Sales (AE, SDR, Account Management)  
✅ Operations (Business Ops, Supply Chain)  
✅ Leadership (VP, Director, C-suite)

### Experience Levels
✅ Recent Graduates (emphasize potential, academic projects)  
✅ Mid-level (2-5 years - balance execution & leadership)  
✅ Senior (5-10 years - deep expertise + team leadership)  
✅ Executive (10+ years - strategic vision, organizational impact)

### Special Situations
✅ Career Switchers (transferable skills positioning)  
✅ International Candidates (cultural adaptation, language support)  
✅ Employment Gaps (proactive gap addressing)  
✅ Internal Promotions (insider knowledge leverage)

---

## 📚 Example Output Preview

### Company Intelligence Brief
```markdown
**AVIA Games** (AviaGames Inc.)
- Founded: 2016 | HQ: San Francisco Bay Area
- Business: Mobile skill-based gaming platform (休闲竞技游戏)
- Flagship Product: Pocket7Games (10+ games, unified platform)
- Key Metrics: 50M+ downloads, 4亿+ monthly tournaments
- Status: Series B funded ($60M), Profitable, Global Top 50 mobile gaming

**Competitors**: Skillz (IPO 2020, B2B model), Papaya Gaming
**Industry Trends**: Casual gaming growth +14% (2024), Female gamers 70% of user base
**Recent News**: Patent settlement with Skillz (2024), Expansion to EU markets
```

### Match Analysis Matrix
```markdown
| Requirement | Your Evidence | Match | Gap/Strategy |
|------------|---------------|-------|--------------|
| Brand monitoring | Qianxiang: Sentiment analysis from 10K+ data points | ⭐⭐⭐⭐⭐ | Strong |
| Marketing attribution | Feishu: Built CRM, 12 insight reports | ⭐⭐⭐⭐ | Strong |
| Gaming industry | BOSS recruitment gamification project | ⭐⭐⭐ | Transferable; emphasize quick learning |
| Data analysis | Excel (MOS Expert), Python, SQL | ⭐⭐⭐⭐⭐ | Strong |

**Overall Match**: 85/100 (Strong Fit)
```

### STAR Story Example
```markdown
**Story: Feishu CRM System 0→1**
**Category**: Problem-Solving + Product Thinking

**Situation**: Sales team struggled with scattered customer data, 
manual entry wasting 15min/客户, no tracking of customer status.

**Task**: Design CRM system from scratch to improve efficiency.

**Action**:
1. Conducted 8 stakeholder interviews to identify core pain points
2. Designed tagging system + automated lead capture workflow  
3. Built activity database, delivered 12 insight reports
4. Created 5 SOPs, reducing onboarding from unknown → 3 days

**Result**:
- ✅ Customer management efficiency ↑35%
- ✅ Win cycle shortened by 7 days  
- ✅ 12 data reports enabled strategy pivots (channel focus, KDM prioritization)

**Skills Demonstrated**: User research, system design, data analysis, 
process optimization, stakeholder management
```

---

## 🛠️ How It Works

### 6-Phase Workflow

**Phase 1: Company & Role Research** (15-20 min)
- Web search: company, products, competitors, news, culture
- Industry trend analysis
- Leadership team background

**Phase 2: Self-Assessment** (10-15 min)
- Resume parsing and experience extraction
- Requirement mapping with match scoring
- Gap identification with mitigation strategies
- Unique Value Proposition (UVP) definition

**Phase 3: STAR Story Bank** (20-25 min)
- Extract 10-15 experiences from resume
- Structure in STAR format (Situation-Task-Action-Result)
- Quantify achievements with metrics
- Categorize by competency (leadership, problem-solving, etc.)

**Phase 4: Question Prediction** (15-20 min)
- Generate 30+ anticipated questions
- Map each question to prepared stories
- Create answer frameworks
- Include role-specific technical questions

**Phase 5: Strategic Questions** (10-15 min)
- Develop 10-15 high-quality questions for interviewers
- Categorize by interviewer role (HR, Manager, Team)
- Ensure questions demonstrate research depth

**Phase 6: Document Generation** (5-10 min)
- Compile all sections into structured document
- Generate cheat sheet (1-page key points)
- Create pre-interview checklist

---

## 📦 Installation & Usage

### No Installation Required

This is a skill/prompt system for Claude or compatible AI assistants.

### Quick Start
1. Read **[QUICK_START_CN.md](QUICK_START_CN.md)** (3 min)
2. Provide job description + resume to Claude
3. Request: "Use interview-prep skill to prepare for my interview"

### For Developers
- Use `SKILL.md` as system prompt or reference
- Integrate with existing AI workflows
- Adapt for specific use cases

---

## 🤝 Contributing

Contributions welcome! Areas for improvement:
- [ ] Additional language support (Spanish, Japanese, etc.)
- [ ] Salary negotiation module
- [ ] Industry-specific question banks
- [ ] Mock interview generator
- [ ] Integration with LinkedIn for auto-resume import

**How to contribute**:
1. Fork this repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit changes (`git commit -m 'Add AmazingFeature'`)
4. Push to branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📊 Success Metrics

Based on user feedback:
- ⏰ **Time Saved**: 2-4 hours of research and prep time
- 📈 **Confidence**: Users report feeling more prepared with structured stories
- 🎯 **Better Questions**: Strategic questions vs. generic ones
- 💡 **Gap Awareness**: Proactive addressing of weaknesses
- 📝 **Recall**: Easy access to metrics and achievements

---

## 🔒 Privacy & Data

- **No data collection**: This skill runs locally with Claude
- **Your data stays private**: Resume and JD are not stored
- **Company research uses public data**: All research from publicly available sources
- **No API keys required**: Uses Claude's built-in capabilities

---

## 📄 License

MIT License - see [LICENSE](LICENSE) file for details.

Free to use, modify, and distribute for personal or commercial purposes.

---

## 🙏 Acknowledgments

Built for job seekers navigating challenging interview processes.

**Special thanks to**:
- All the job seekers who inspired this project
- The STAR method framework creators
- Open source community for feedback and contributions

---

## 📞 Support & Feedback

- 🐛 **Found a bug?** [Open an issue](https://github.com/YOUR_USERNAME/interview-prep-skill/issues)
- 💡 **Have a suggestion?** [Start a discussion](https://github.com/YOUR_USERNAME/interview-prep-skill/discussions)
- ⭐ **Like this project?** Give it a star!

---

## 🌟 Star History

If this helped you land an interview or job, consider giving it a ⭐!

---

**Made with ❤️ for job seekers everywhere. Good luck with your interviews! 🍀**

---

## 🔗 Quick Links

- 📖 [Full Documentation](SKILL.md)
- 🚀 [Quick Start Guide (CN)](QUICK_START_CN.md)
- 💡 [Usage Examples](EXAMPLES.md)
- 🏷️ [Technical Specs](DESCRIPTION.md)
- 🗂️ [File Navigation](INDEX.md)
