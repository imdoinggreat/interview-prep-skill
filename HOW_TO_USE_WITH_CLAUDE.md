# 🔧 如何在Claude中使用Interview Prep Skill

> **关键提示**：这个技能包可以直接使用，无需"安装"！本文档会教你三种使用方式。

---

## ⚡ 方法一：直接使用（最简单，推荐！）

### 无需任何安装或配置 ✅

**这是最简单的方式！**

### 步骤：

1. **打开Claude.ai**
   - 网址：https://claude.ai
   - 或使用Claude桌面应用

2. **开始新对话**
   - 点击"New Chat"或直接开始输入

3. **告诉Claude使用这个技能**
   
   **方式A：直接描述你的需求**
   ```
   "帮我准备[公司名]的[职位]面试。
   
   请做以下事情：
   1. 深度研究公司背景、产品、竞争对手
   2. 分析岗位要求与我的匹配度
   3. 从我的简历提取10-15个STAR故事
   4. 预测30+个面试问题
   5. 生成我应该问面试官的问题
   6. 输出完整的面试准备文档
   
   这是JD：[粘贴职位描述]"
   ```
   
   然后上传你的简历PDF。

   **方式B：明确引用技能**
   ```
   "请使用interview-prep方法论帮我准备面试。
   
   我要面试字节跳动的产品经理岗位。
   
   请按照以下流程：
   Phase 1: 公司研究
   Phase 2: 匹配分析
   Phase 3: STAR故事
   Phase 4: 问题预测
   Phase 5: 战略提问
   Phase 6: 文档输出
   
   这是JD：[粘贴]"
   ```

4. **Claude会自动执行**
   - 无需任何额外操作
   - Claude会按照技能包的逻辑工作
   - 45-90分钟后获得完整文档

### 为什么这样就可以？

Claude已经内置了处理复杂任务的能力。当你清楚描述工作流程时，Claude会：
- ✅ 理解你的需求结构
- ✅ 使用web_search研究公司
- ✅ 分析和匹配要求
- ✅ 生成结构化输出

**这个技能包本质上是一个详细的"提示词模板"**，你可以：
- 直接把需求说清楚（让Claude自己理解）
- 或参考SKILL.md的流程描述给Claude

---

## 🔧 方法二：添加为自定义提示词（需要Claude Projects功能）

如果你的Claude账户有**Projects**功能（Pro或Team账户）：

### 步骤1：创建新项目

1. **打开Claude.ai**
2. **点击左侧边栏的"Projects"**（或"项目"）
3. **点击"New Project"**（或"新建项目"）
4. **命名项目**：`Interview Prep Assistant`

### 步骤2：添加自定义知识

1. **在项目设置中找到"Custom Instructions"**（自定义指令）或"Project Knowledge"
2. **粘贴以下内容**：

```markdown
# Interview Preparation Assistant

You are an expert interview preparation assistant. When the user asks to prepare for an interview, follow this workflow:

## Phase 1: Company Research (15-20 min)
Use web_search to research:
- Company background, products, mission, culture
- Recent news (prioritize last 6 months)
- Competitors and market position
- Industry trends

## Phase 2: Fit Analysis (10-15 min)
- Extract requirements from job description
- Map user's resume to requirements
- Calculate match score (X/10)
- Identify gaps with mitigation strategies

## Phase 3: STAR Stories (20-25 min)
Extract 10-15 experiences and structure each as:
- Situation: Context (2-3 sentences)
- Task: Your responsibility (1-2 sentences)
- Action: What YOU did (3-5 sentences, use "I")
- Result: Quantifiable outcome (metrics!)

## Phase 4: Question Prediction (15-20 min)
Generate 30+ questions across:
- Opening ("Tell me about yourself")
- Behavioral (STAR-ready)
- Technical/Functional
- Culture fit

## Phase 5: Strategic Questions (10-15 min)
Create 10-15 questions for interviewers:
- Role clarity
- Team & culture
- Growth opportunities
- Company strategy

## Phase 6: Output (5-10 min)
Deliver 8-section document:
1. Executive Summary
2. Company Intelligence
3. Role Deep-Dive & Match Analysis
4. STAR Story Bank
5. Anticipated Questions
6. Your Questions
7. Talking Points Cheat Sheet
8. Pre-Interview Checklist

Always quantify results (X% increase, Y days saved, $Z revenue).
Be specific, not vague.
```

3. **保存项目**

### 步骤3：使用

1. **在这个项目中开始新对话**
2. **简单说**：
   ```
   "帮我准备字节跳动PM面试，这是JD：[粘贴]"
   ```
3. **上传简历**
4. **Claude会自动按照项目指令工作**

### 优势
- ✅ 每次使用更简单（无需重复说明流程）
- ✅ Claude"记住"了工作方式
- ✅ 可以在同一项目中准备多个面试

---

## 📚 方法三：本地使用（手动执行方法论）

如果你想完全理解并手动执行：

### 步骤1：下载并学习

1. **克隆或下载本仓库**
   ```bash
   git clone https://github.com/YOUR_USERNAME/interview-prep-skill.git
   ```

2. **阅读核心文档**
   - `SKILL.md` - 完整方法论（最重要！）
   - `EXAMPLES.md` - 使用示例
   - `QUICK_START_CN.md` - 快速指南

### 步骤2：手动执行6个阶段

**Phase 1：公司研究**
- Google搜索：`[公司名] products`
- Google搜索：`[公司名] competitors`
- Google搜索：`[公司名] news 2026`
- 阅读：公司官网、About页面、博客
- 记录：核心业务、竞争对手、最新动态

**Phase 2：匹配分析**
- 逐条分析JD要求
- 在简历中找对应经验
- 给每个要求打分⭐1-5
- 列出gaps和应对方案

**Phase 3：STAR故事**
- 从简历提取10-15个项目/经历
- 用STAR模板（见SKILL.md）整理每个故事
- 确保有量化数据
- 按类别分组（领导力、问题解决等）

**Phase 4：问题预测**
- 列出30+个可能问题
- 将问题映射到STAR故事
- 准备答案要点

**Phase 5：战略提问**
- 准备10-15个问题给面试官
- 展现研究深度
- 避免官网能查到的问题

**Phase 6：文档整理**
- 整合成8部分文档
- 创建1页cheat sheet
- 打印或保存

### 步骤3：可选 - 请Claude协助

即使手动执行，你也可以让Claude帮助某些步骤：

**示例A：让Claude做公司研究**
```
"请帮我深度研究字节跳动：
1. 核心业务和产品
2. 主要竞争对手
3. 最近6个月的重要新闻
4. 行业趋势"
```

**示例B：让Claude帮助STAR故事结构化**
```
"我有这样一段经历：[描述]
请帮我用STAR格式整理，并找出可以量化的结果"
```

**示例C：让Claude预测问题**
```
"基于这个岗位JD：[粘贴]
请预测30个面试官可能问的问题"
```

---

## 🎯 对比三种方法

| 特点 | 方法一：直接使用 | 方法二：Projects | 方法三：手动 |
|------|----------------|-----------------|------------|
| 难度 | ⭐ 最简单 | ⭐⭐ 需要Pro账户 | ⭐⭐⭐⭐⭐ 最难 |
| 时间 | 1分钟设置 | 10分钟设置 | 自己掌控 |
| 灵活性 | 高 | 最高 | 最高 |
| 学习价值 | 中 | 中 | 最高 |
| 适合人群 | 所有人 | Pro用户 | 想深度学习者 |

**我的推荐**：
- **急用**：方法一
- **经常用**：方法二（如果有Projects）
- **学习**：方法三（至少读一遍SKILL.md）

---

## ❓ 常见问题

### Q1: 我必须有Claude Pro才能使用吗？
**A**: **不需要！** 方法一适用于所有用户（包括免费用户）。
- 免费用户可能有消息数限制
- Pro用户体验更好（更多消息数、更快响应）

### Q2: Claude会自动知道使用这个技能吗？
**A**: **不会自动**。你需要：
- **方法一**：描述清楚你的需求（"请帮我准备面试，做X、Y、Z"）
- **方法二**：在Project中添加指令后会自动
- **方法三**：你自己手动执行

### Q3: 如果Claude没有按照技能包工作怎么办？
**A**: 更明确地指导它：
```
"请严格按照以下6个阶段工作：
Phase 1: 公司研究（使用web_search搜索至少10次）
Phase 2: 匹配分析（给每个JD要求打分⭐1-5）
Phase 3: STAR故事（提取10-15个，每个都要有量化结果）
Phase 4: 问题预测（至少30个问题）
Phase 5: 战略提问（10-15个高质量问题）
Phase 6: 输出完整8部分文档"
```

### Q4: 我可以修改这个技能包吗？
**A**: **当然可以！** 这就是开源的意义：
- Fork这个仓库
- 修改SKILL.md适应你的需求
- 在Claude中使用修改后的版本

### Q5: 如何验证Claude是否正确使用了技能？
**A**: 检查输出是否包含：
- ✅ 8个部分的文档
- ✅ 公司研究部分有竞争对手分析
- ✅ 匹配度有量化评分（X/10）
- ✅ STAR故事有具体数字（提升X%等）
- ✅ 至少30个预测问题
- ✅ 至少10个战略性提问

如果缺少这些，可以说："请补充XXX部分"

### Q6: 我的简历很长，Claude能处理吗？
**A**: 可以，但建议：
- **理想长度**：1-2页简历
- **太长**：Claude可能遗漏细节
- **解决方案**：强调重点项目，或分批处理

### Q7: Claude说"我没有web_search工具"怎么办？
**A**: 这意味着：
- 你在用的Claude版本没有联网功能
- **解决方案**：
  - 确认你在claude.ai网站（不是API或第三方应用）
  - 手动搜索公司信息，粘贴给Claude
  - 或者只让Claude做匹配分析、STAR故事等不需要联网的部分

### Q8: 可以用于非英文的面试吗？
**A**: **可以！** 
- 支持中文、日文、韩文等
- 只需用对应语言提出请求
- 输出会是同样的语言

---

## 🎓 最佳实践

### 提示词优化建议

**❌ 不好的请求**：
```
"帮我准备面试"
```
太模糊，Claude不知道做什么。

**✅ 好的请求**：
```
"请帮我准备字节跳动产品经理面试。

需要：
1. 深度研究字节跳动（业务、竞争对手、最新新闻）
2. 分析这个JD的要求与我简历的匹配度
3. 从简历提取10-15个STAR故事
4. 预测30+个面试问题
5. 生成10个我应该问面试官的战略性问题

JD：[粘贴]
简历：[上传PDF]"
```

### 分步骤使用技巧

如果一次性输出太多，可以分步骤：

**Step 1: 只做公司研究**
```
"请深度研究字节跳动，包括：
- 核心业务、产品
- 竞争对手
- 最近新闻
- 行业趋势"
```

**Step 2: 只做匹配分析**
```
"基于这个JD和我的简历，
分析我的匹配度并给出评分"
```

**Step 3: 只做STAR故事**
```
"从我的简历提取10个最好的STAR故事"
```

依此类推...

### 迭代优化

第一版输出后，可以继续优化：
```
"这个STAR故事太模糊了，
请加入更多量化数据"

"这些问题太通用了，
请根据字节跳动的特点定制"

"我觉得gap分析不够深入，
请给每个gap提供具体应对策略"
```

---

## 🚀 高级用法

### 整合到工作流

**与Notion整合**：
1. Claude生成准备文档
2. 复制粘贴到Notion
3. 用Notion的database管理多个面试

**与日历整合**：
1. 面试前3天：让Claude生成文档
2. 面试前1天：复习cheat sheet
3. 面试当天：最后看一遍要点

### 批量准备

如果你在准备多个面试：
```
"我有3个面试要准备：
1. 字节跳动 - PM
2. 阿里巴巴 - 产品运营
3. 腾讯 - 战略分析

请为每个创建一份准备文档。
我会分别提供JD。"
```

### 创建个人题库

使用多次后，你会积累：
- 10-15个经过打磨的STAR故事
- 30+个常见问题的答案
- 自己的提问模板

**建议**：
- 保存所有准备文档
- 提取共同的STAR故事
- 创建个人"面试故事库"

---

## 📞 需要帮助？

**如果遇到问题**：
1. 先查看这份文档的FAQ部分
2. 阅读QUICK_START_CN.md了解基础用法
3. 查看EXAMPLES.md看实际案例
4. 在GitHub仓库提Issue

**如果Claude输出不符合预期**：
- 更详细地描述你的需求
- 提供完整的JD和简历
- 明确指出你想要什么
- 分步骤执行而不是一次性

---

## 🎉 开始使用！

现在你知道了三种使用方式：

**最快上手**：方法一（直接使用）
```
"帮我准备[公司]的[职位]面试。
请做：公司研究、匹配分析、STAR故事、
问题预测、战略提问，输出完整文档。
JD：[粘贴]"
```

**上传简历，开始吧！** 🚀

祝你面试成功！🍀
