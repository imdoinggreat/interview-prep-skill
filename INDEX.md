# 📦 Interview Prep Skill Package - 内容总览

## 文件结构

```
interview-prep-skill/
├── README.md                       # 主文档(英文,GitHub首页) ⭐
├── README_CN.md                    # 中文版README
├── HOW_TO_USE_WITH_CLAUDE.md      # 详细使用教程(最重要!) 📘
├── SKILL.md                        # 核心skill文档(完整方法论)
├── DESCRIPTION.md                  # Skill配置和元数据
├── EXAMPLES.md                     # 详细使用示例
├── QUICK_START_CN.md              # 中文快速开始指南
└── INDEX.md                        # 本文件(导航)
```

---

## 🎯 新用户：从这里开始

### 如果你想立即使用（5分钟）
👉 **阅读**: [HOW_TO_USE_WITH_CLAUDE.md](HOW_TO_USE_WITH_CLAUDE.md)  
这是**最重要的文档**！告诉你如何在Claude中使用这个技能包。

### 如果你想快速了解（10分钟）
👉 **阅读**: [QUICK_START_CN.md](QUICK_START_CN.md) (中文)  
或 [README.md](README.md) (English)

### 如果你想深入学习（30分钟）
👉 **阅读**: [SKILL.md](SKILL.md)  
完整的6阶段方法论，理解每个步骤的原理。

---

## 各文件说明

### 📘 SKILL.md (核心文档)
**这是最重要的文件 - 包含skill的完整实现逻辑**

内容包括：
- Skill描述和触发条件
- 6阶段核心工作流程：
  1. Phase 1: 公司与岗位研究
  2. Phase 2: 自我评估与匹配分析
  3. Phase 3: STAR故事库构建
  4. Phase 4: 问题预测
  5. Phase 5: 战略性提问准备
  6. Phase 6: 最终输出文档生成
- STAR故事模板
- 问题分类和框架
- 最佳实践和常见陷阱
- 输出格式规范

**何时查看**: 这是你（或AI系统）实际执行面试准备时遵循的完整指南

---

### 📖 README.md (使用说明)
**面向用户的完整使用手册**

内容包括：
- Skill功能概览
- 何时使用这个skill
- 所需输入和输出格式
- 关键特性（自适应角色类型、经验水平、特殊情况）
- 与传统面试准备的对比
- 高级功能说明
- 集成其他skills
- 限制和注意事项

**何时查看**: 第一次使用这个skill时，了解它能做什么、不能做什么

---

### 🏷️ DESCRIPTION.md (配置文档)
**Skill的元数据和技术规格**

内容包括：
- Skill名称和简短描述
- 触发短语列表
- 主要用例
- 输入/输出规格
- 自适应特性列表
- 成功标准和质量指标
- 集成点和依赖
- 预计执行时间
- 维护说明

**何时查看**: 
- 将skill集成到系统时
- 需要了解技术细节时
- 优化或调试skill时

---

### 💡 EXAMPLES.md (使用示例)
**6个详细的真实场景示例**

包含示例：
1. **Tech Startup PM角色** - 标准tech角色准备
2. **Career Switcher** (设计师转PM) - 转行场景
3. **Recent Graduate** - 应届生首份工作
4. **Technical Role with System Design** - 技术岗深度准备
5. **Leadership Role (VP/Director)** - 高管级准备
6. **International Candidate** - 跨文化面试

每个示例包含：
- 用户输入
- Claude的工作流程
- 特殊关注点
- 输出重点

**何时查看**: 想看具体使用案例，了解skill如何处理不同场景

---

### 🚀 QUICK_START_CN.md (中文快速开始)
**3分钟上手的简明中文指南**

内容包括：
- 最简单的使用方式（一句话触发）
- 3个对话示例
- 输出文档8个部分的快速预览
- 高级用法（针对特定面试轮次/角色/多个offer对比）
- 省时技巧（30分钟/2小时/1周准备计划）
- FAQ常见问题
- Pro Tips实用建议

**何时查看**: 
- 第一次使用，想快速上手
- 赶时间，需要核心要点
- 需要中文说明

---

## 推荐阅读顺序

### 如果你是用户（求职者）
1. **QUICK_START_CN.md** (5分钟) - 快速了解如何使用
2. **README.md** (15分钟) - 深入理解功能和限制
3. **EXAMPLES.md** (10分钟) - 看与你情况类似的案例
4. **开始使用！** 🎯

### 如果你是开发者/AI训练者
1. **DESCRIPTION.md** (10分钟) - 了解技术规格
2. **SKILL.md** (30-45分钟) - 理解完整实现逻辑
3. **EXAMPLES.md** (15分钟) - 看实际应用
4. **README.md** (10分钟) - 了解用户视角
5. **开始集成或改进！** 🔧

### 如果你赶时间（面试在即）
1. **QUICK_START_CN.md** 的"立即使用"部分 (2分钟)
2. **直接开始使用！** ⚡

---

## 如何使用这个Skill包

### 方法1: 直接与Claude对话使用（最简单）
不需要安装任何东西，直接对Claude说：
```
"使用interview-prep skill帮我准备[公司]的[职位]面试"
```
然后提供JD和简历即可。

### 方法2: 自己阅读并手动准备
如果你想自己准备面试：
1. 阅读SKILL.md了解完整方法论
2. 按照6个Phase的步骤自己执行
3. 使用STAR模板整理故事
4. 参考问题分类准备答案

### 方法3: 作为其他AI系统的Skill
如果你在开发AI系统：
1. 读取SKILL.md作为system prompt或tool specification
2. 使用DESCRIPTION.md中的trigger phrases识别用户意图
3. 按照SKILL.md的workflow执行
4. 输出符合SKILL.md中"Phase 6"定义的格式

---

## 核心价值

这个skill为你节省：
- ⏰ **2-4小时**的公司研究和信息收集
- 🧠 **1-2小时**的经历整理和STAR故事构建
- 📝 **1小时**的问题准备和答案框架
- 🎯 总计**4-7小时**的面试准备时间

同时提供：
- ✅ 系统化的准备流程（不会遗漏重要部分）
- ✅ 量化的匹配分析（知道自己的优势和gap）
- ✅ 结构化的输出（随时可以复习的文档）
- ✅ 战略性的问题（展现你的研究深度）

---

## 版本信息

**当前版本**: 1.0  
**发布日期**: 2026-04-06  
**作者**: Claude (Anthropic)  
**License**: MIT (开源，可自由使用、修改、分发)

---

## 下一步

### 对于求职者
→ 打开 **QUICK_START_CN.md**，3分钟学会使用

### 对于开发者
→ 打开 **SKILL.md**，了解完整实现

### 对于好奇者
→ 打开 **EXAMPLES.md**，看真实案例

---

**准备好了吗？开始准备你的下一个面试吧！** 🚀

有任何问题，随时提问！
