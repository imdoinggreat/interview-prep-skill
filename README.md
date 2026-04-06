# 🎯 Interview Prep Skill

> An AI-powered interview preparation workflow for Claude that helps you research companies, analyze candidate-role fit, generate STAR stories, predict interview questions, and create customized prep materials.

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Version](https://img.shields.io/badge/version-1.0-green.svg)
![Language](https://img.shields.io/badge/language-English%20%7C%20中文-orange.svg)
![AI](https://img.shields.io/badge/AI-Claude-purple.svg)

**Languages:** English | [简体中文 (Chinese)](README_CN.md)

📘 **[Detailed Usage Guide: How to Use with Claude →](HOW_TO_USE_WITH_CLAUDE.md)**

---

## ✨ Features

- 🔍 **Automated Company Research**  
  Research company background, products, competitors, industry trends, and recent news

- 📊 **Quantified Fit Analysis**  
  Evaluate candidate-role fit with structured gap analysis and mitigation strategies

- 📚 **STAR Story Generation**  
  Extract and organize 10–15 compelling STAR stories from your resume with measurable outcomes

- 💬 **Question Prediction**  
  Generate 30+ role-specific interview questions with answer frameworks

- ❓ **Strategic Questions to Ask**  
  Create thoughtful, high-signal questions for recruiters, hiring managers, and teams

- 📄 **Complete Prep Document**  
  Produce a structured 8-section interview prep guide in one workflow

---

## 🚀 Quick Start

You can use this project in **three different ways**, depending on how hands-on you want to be.

---

### Method 1 — Direct Use in Claude (Easiest ⭐ Recommended)

This is the fastest and simplest option.

1. Open [Claude.ai](https://claude.ai)
2. Start a new conversation
3. Paste your job description
4. Upload your resume
5. Ask Claude to follow the workflow

#### Example prompt

```text
Help me prepare for my [Company] [Role] interview.

Please do the following:
1. Research the company (products, competitors, recent news, market position)
2. Analyze the job requirements against my resume
3. Extract 10-15 strong STAR stories from my experience
4. Predict likely interview questions and map them to my stories
5. Generate strategic questions I should ask the interviewer
6. Output a complete structured prep document

Here is the job description:
[paste JD here]
```

**Best for:** Most job seekers  
**Setup required:** None

📘 For more examples, troubleshooting, and advanced usage, see  
**[HOW_TO_USE_WITH_CLAUDE.md](HOW_TO_USE_WITH_CLAUDE.md)**

---

### Method 2 — Install as a Local Claude Skill (Best for Claude Code / Power Users)

If you use **Claude Code** or a local environment that supports Skills, you can install this repository as a local skill.

> ⚠️ This project is a **Claude Skill**, not a marketplace plugin.  
> Do **not** try to install it using plugin-style commands such as:
>
> ```bash
> claude install interview-prep-skill
> ```
>
> or:
>
> ```bash
> claude plugins add interview-prep-skill
> ```

#### Option A: Clone directly into your Claude Skills directory (Recommended)

```bash
mkdir -p ~/.claude/skills
cd ~/.claude/skills
git clone https://github.com/imdoinggreat/interview-prep-skill.git interview-prep
```

After installation, your folder structure should look like this:

```bash
~/.claude/skills/interview-prep/
├── SKILL.md
├── README.md
├── README_CN.md
├── HOW_TO_USE_WITH_CLAUDE.md
├── QUICK_START_CN.md
├── EXAMPLES.md
├── DESCRIPTION.md
└── INDEX.md
```

#### Option B: Clone anywhere, then symlink (Best for editing / development)

```bash
git clone https://github.com/imdoinggreat/interview-prep-skill.git ~/Desktop/interview-prep-skill
mkdir -p ~/.claude/skills
ln -s ~/Desktop/interview-prep-skill ~/.claude/skills/interview-prep
```

#### Verify installation

```bash
ls -la ~/.claude/skills
ls -la ~/.claude/skills/interview-prep
```

You should see at least:

```bash
SKILL.md
README.md
```

#### Required folder structure

Claude Code typically expects the skill file at:

```bash
~/.claude/skills/<skill-name>/SKILL.md
```

For example:

```bash
~/.claude/skills/interview-prep/SKILL.md
```

#### Common incorrect structure (avoid this)

```bash
~/.claude/skills/interview-prep/interview-prep-skill/SKILL.md
```

If the repository is nested one level too deep, Claude may fail to recognize it.

#### How to use after installation

Once installed, you can prompt Claude like this:

```text
Use the interview-prep skill to help me prepare for a Product Manager interview at ByteDance.
```

**Best for:** Claude Code users, repeat usage, local customization  
**Setup required:** Low

---

### Method 3 — Manual Execution (Best for Learning & Full Control)

If you want to understand the methodology deeply — or adapt it to your own workflow — you can use this repository manually.

#### How it works

1. Download or clone this repository
2. Read **[SKILL.md](SKILL.md)** for the full 6-phase workflow
3. Use Claude to execute one phase at a time, or do parts yourself
4. Customize the workflow based on your interview type, role, or industry

#### Best for

- People who want to learn the method, not just use the output
- Coaches / educators
- Recruiters / career advisors
- Users adapting the framework for other AI tools

**Best for:** Advanced users, educators, customization  
**Setup required:** None to low

---

## 🤔 Which Method Should You Choose?

| If you want... | Best method |
|---|---|
| The easiest way to prepare for an interview | **Method 1** |
| A reusable local Claude workflow | **Method 2** |
| To understand and customize the system deeply | **Method 3** |

---

## 👤 For Job Seekers (Fast Version)

If you just want to use this right away, say something like:

```text
Help me prepare for my [Role] interview at [Company].
```

Then provide:

- ✅ Job description (JD) — **required**
- ✅ Your resume — **strongly recommended**
- Optional:
  - Interview stage
  - Timeline
  - Specific concerns
  - Hiring manager / team context

### Typical output

A structured 8-section prep document including:

1. Executive Summary (TL;DR)
2. Company Intelligence Brief
3. Role Deep-Dive with Match Analysis
4. STAR Story Bank (10–15 stories)
5. Anticipated Questions (30+)
6. Strategic Questions to Ask
7. Talking Points Cheat Sheet
8. Pre-Interview Checklist

**Estimated completion time:** 45–90 minutes

---

## 📖 Documentation

| File | Description |
|------|-------------|
| **[HOW_TO_USE_WITH_CLAUDE.md](HOW_TO_USE_WITH_CLAUDE.md)** | 📘 Complete usage guide, examples, troubleshooting, and FAQ |
| **[QUICK_START_CN.md](QUICK_START_CN.md)** | 🇨🇳 3-minute Chinese quick start guide |
| **[SKILL.md](SKILL.md)** | 📘 Core workflow and implementation logic |
| **[EXAMPLES.md](EXAMPLES.md)** | 💡 Detailed real-world examples |
| **[DESCRIPTION.md](DESCRIPTION.md)** | 🏷️ Technical specs and metadata |
| **[INDEX.md](INDEX.md)** | 🗂️ File structure and navigation guide |

---

## 💡 What Makes This Different?

| Traditional Approach | Interview Prep Skill |
|---------------------|---------------------|
| Manual Googling and scattered notes | Structured company + role research workflow |
| “Think of some examples” | 10–15 STAR stories extracted systematically |
| Generic interview question lists | Role-specific predicted questions tied to your experience |
| Vague sense of “fit” | Explicit fit analysis with gap mitigation |
| Unstructured prep | Repeatable, comprehensive workflow |

---

## 🎯 Use Cases

### Role Types

- ✅ Technical (Engineering, Data Science, DevOps)
- ✅ Product (PM, APM, Product Operations)
- ✅ Marketing (Brand, Growth, MarTech)
- ✅ Design (UX, UI, Product Design)
- ✅ Sales (AE, SDR, Account Management)
- ✅ Operations (Business Ops, Supply Chain)
- ✅ Leadership (VP, Director, C-suite)

### Experience Levels

- ✅ Recent Graduates
- ✅ Mid-level Professionals
- ✅ Senior Candidates
- ✅ Executives

### Special Situations

- ✅ Career Switchers
- ✅ International Candidates
- ✅ Employment Gaps
- ✅ Internal Promotions

---

## 📚 Example Output Preview

### Company Intelligence Brief

```markdown
**AVIA Games** (AviaGames Inc.)
- Founded: 2016 | HQ: San Francisco Bay Area
- Business: Mobile skill-based gaming platform
- Flagship Product: Pocket7Games
- Key Metrics: 50M+ downloads, 400M+ monthly tournaments
- Status: Series B funded ($60M), profitable, global Top 50 mobile gaming

**Competitors**: Skillz, Papaya Gaming  
**Industry Trends**: Casual gaming growth, increased female gamer participation  
**Recent News**: Patent settlement, EU market expansion
```

### Match Analysis Matrix

```markdown
| Requirement | Your Evidence | Match | Gap / Strategy |
|------------|---------------|-------|----------------|
| Brand monitoring | Sentiment analysis from 10K+ data points | ⭐⭐⭐⭐⭐ | Strong |
| Marketing attribution | Built CRM + delivered 12 insight reports | ⭐⭐⭐⭐ | Strong |
| Gaming industry | Some adjacent experience | ⭐⭐⭐ | Emphasize transferability |
| Data analysis | Excel, Python, SQL | ⭐⭐⭐⭐⭐ | Strong |

**Overall Match**: 85/100 (Strong Fit)
```

### STAR Story Example

```markdown
**Story: Feishu CRM System 0→1**
**Category**: Problem-Solving + Product Thinking

**Situation**:
Sales data was fragmented, manual entry was slow, and tracking was inconsistent.

**Task**:
Design a CRM workflow from scratch to improve customer management efficiency.

**Action**:
1. Conducted stakeholder interviews
2. Designed a tagging and workflow system
3. Built an activity database
4. Created SOPs for onboarding and process standardization

**Result**:
- Efficiency improved by 35%
- Sales cycle shortened by 7 days
- Reporting supported strategic decision-making

**Skills Demonstrated**:
User research, systems thinking, data analysis, stakeholder alignment
```

---

## 🛠️ How It Works

### 6-Phase Workflow

**Phase 1: Company & Role Research**  
Research the company, market, products, competitors, news, and context

**Phase 2: Self-Assessment**  
Map resume evidence to role requirements and identify gaps

**Phase 3: STAR Story Bank**  
Extract and structure high-signal stories from experience

**Phase 4: Question Prediction**  
Generate likely interview questions and answer angles

**Phase 5: Strategic Questions**  
Prepare thoughtful questions for different interviewer types

**Phase 6: Final Prep Document**  
Compile everything into a practical interview prep package

---

## ⚠️ Limitations

This project is designed to make interview preparation **more structured and more complete** — not magical.

It does **not** replace:

- real work experience
- communication skills
- live interview performance
- judgment under pressure
- deep understanding of the target role

Use it as a preparation accelerator, not a substitute for substance.

---

## 🔒 Privacy & Data

- **No data collection** by this repository
- **Your resume and JD remain in your Claude workflow**
- **Company research relies on publicly available information**
- **No API keys required**

> Note: Actual privacy behavior depends on the AI platform / client you use.

---

## 🤝 Contributing

Contributions are welcome.

### Ideas for future improvements

- [ ] Additional language support
- [ ] Salary negotiation module
- [ ] Industry-specific interview packs
- [ ] Mock interview generator
- [ ] Resume / LinkedIn import helpers

### How to contribute

1. Fork this repository
2. Create a feature branch  
   ```bash
   git checkout -b feature/AmazingFeature
   ```
3. Commit your changes  
   ```bash
   git commit -m "Add AmazingFeature"
   ```
4. Push to your branch  
   ```bash
   git push origin feature/AmazingFeature
   ```
5. Open a Pull Request

---

## 📊 Why This Helps

Users typically benefit from:

- ⏰ Less prep time
- 🧠 Better recall of stories and metrics
- 🎯 More relevant interview answers
- 💬 Better interviewer questions
- 🔍 Stronger awareness of fit and gaps

---

## 📄 License

MIT License — see [LICENSE](LICENSE) for details.

Free to use, modify, and distribute for personal or commercial use.

---

## 🙏 Acknowledgments

Built for job seekers navigating high-stakes interviews.

Special thanks to:

- people who shared interview prep pain points
- the STAR framework and career coaching community
- open source contributors and early testers

---

## 📞 Support & Feedback

- 🐛 **Found a bug?** Open an issue
- 💡 **Have a suggestion?** Start a discussion
- ⭐ **Found it useful?** Give it a star

---

## 🔗 Quick Links

- 📘 [Full Workflow](SKILL.md)
- 📖 [How to Use with Claude](HOW_TO_USE_WITH_CLAUDE.md)
- 🚀 [Quick Start (Chinese)](QUICK_START_CN.md)
- 💡 [Examples](EXAMPLES.md)
- 🏷️ [Technical Specs](DESCRIPTION.md)
- 🗂️ [Project Index](INDEX.md)
