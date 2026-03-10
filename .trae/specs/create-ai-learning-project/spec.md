# AI Chui Niu Master 项目规格文档

## Why
在人工智能快速发展的行业背景下，计算机行业从业者不仅需要掌握AI知识，更需要在各种职场场合中游刃有余：应对技术面试、向老板汇报、与同事交流、在会议上展现专业度。本项目旨在为从业者提供一套完整的"AI知识+吹牛话术"双轨学习体系，让你既懂技术，又会表达。

## What Changes
- 创建一个结构化的AI知识学习项目，包含Markdown格式的学习文档
- 每个技术主题配备"吹牛指南"——职场话术、面试技巧、汇报套路
- 设计从基础到进阶的学习路径
- 提供针对不同受众（同事/领导/老板/面试官）的沟通策略

## Impact
- 目标用户：计算机行业从业者，无AI基础，需要在职场中展现AI能力
- 交付物：可阅读的Markdown文档集合 + 吹牛话术指南
- 学习成果：掌握AI核心知识体系 + 职场沟通表达能力

## ADDED Requirements

### Requirement: 项目结构设计
The system SHALL provide a well-organized project structure for AI learning materials.

#### Scenario: 项目目录结构
- **WHEN** 用户浏览项目
- **THEN** 能够看到清晰的目录结构，包括：
  - README.md - 项目介绍和学习指南
  - roadmap.md - 学习路线图
  - docs/ - 学习文档目录
    - 01-fundamentals/ - AI基础 + 基础吹牛技巧
    - 02-classic-algorithms/ - 经典算法 + 算法吹牛指南
    - 03-deep-learning/ - 深度学习 + 深度学习话术
    - 04-frontier-technology/ - 前沿技术 + 前沿技术装逼指南
    - 05-practical-applications/ - 实际应用 + 项目吹牛案例
    - 06-chui-niu-guides/ - 吹牛专项指南
      - colleague-communication.md - 同事交流话术
      - boss-reporting.md - 向老板汇报技巧
      - interview-skills.md - 面试吹牛指南
      - meeting-performance.md - 会议表现技巧

### Requirement: 双轨内容设计
The system SHALL provide dual-track content: technical knowledge + communication skills.

#### Scenario: 文档内容结构
- **WHEN** 用户阅读任何技术文档
- **THEN** 文档应包含：
  - 技术内容：清晰的标题和层级结构、关键概念定义、代码示例、总结
  - 吹牛板块：
    - 【吹牛金句】—— 可以在不同场合使用的专业话术
    - 【同事面前】—— 如何向技术同事展示你的AI认知
    - 【领导面前】—— 如何向领导汇报AI项目/趋势
    - 【老板面前】—— 如何用老板听得懂的话讲AI价值
    - 【面试官面前】—— 面试中如何展现AI能力
    - 【避坑指南】—— 吹牛时不能犯的错误

### Requirement: 吹牛专项指南
The system SHALL provide dedicated guides for different communication scenarios.

#### Scenario: 同事交流话术
- **WHEN** 用户阅读 colleague-communication.md
- **THEN** 能够学习到：
  - 如何在茶水间聊AI而不露怯
  - 如何回应"AI会取代程序员吗"
  - 如何评价热门AI产品显得专业
  - 技术讨论中的插话技巧

#### Scenario: 向老板汇报技巧
- **WHEN** 用户阅读 boss-reporting.md
- **THEN** 能够学习到：
  - 如何把AI项目说得有商业价值
  - 如何用ROI说服老板投资AI
  - 如何解释AI技术风险而不吓跑老板
  - PPT汇报中的关键词使用

#### Scenario: 面试吹牛指南
- **WHEN** 用户阅读 interview-skills.md
- **THEN** 能够学习到：
  - 简历中AI技能的正确写法
  - 常见AI面试题的高分回答模板
  - 如何回答"你用过哪些AI工具"
  - 技术深度与广度的平衡技巧
  - 面对不懂装懂的面试官如何应对

#### Scenario: 会议表现技巧
- **WHEN** 用户阅读 meeting-performance.md
- **THEN** 能够学习到：
  - 技术会议中的发言时机
  - 如何用AI概念提升方案档次
  - 如何应对"这个能用AI做吗"的灵魂拷问
  - 会议中的质疑与回应技巧

### Requirement: 吹牛等级体系
The system SHALL provide a "Chui Niu Level" system to track progress.

#### Scenario: 等级展示
- **WHEN** 用户查看roadmap.md
- **THEN** 能够看到吹牛等级体系：
  - Level 1 - 青铜吹牛师：能听懂AI对话，偶尔插句话
  - Level 2 - 白银吹牛师：能参与技术讨论，发表观点
  - Level 3 - 黄金吹牛师：能向非技术人员解释AI
  - Level 4 - 铂金吹牛师：能在会议上主导AI话题
  - Level 5 - 钻石吹牛师：能让老板为AI项目买单
  - Level 6 - 王者吹牛师：面试官都觉得你懂AI

### Requirement: AI基础文档
The system SHALL provide comprehensive documentation covering AI fundamental concepts with chui-niu guides.

#### Scenario: 基础概念学习
- **WHEN** 用户学习AI基础
- **THEN** 能够阅读到涵盖以下内容的文档：
  - 什么是人工智能 + 一句话定义让老板听懂
  - AI发展历史与里程碑 + 聊历史显得有深度
  - 机器学习基础概念 + 区分ML和AI的话术
  - 数据与特征工程基础 + 强调数据重要性的技巧
  - 模型评估与选择 + 专业术语的正确使用

### Requirement: 经典算法文档
The system SHALL provide documentation on classic machine learning algorithms with practical talking points.

#### Scenario: 算法学习
- **WHEN** 用户学习经典算法
- **THEN** 能够阅读到涵盖以下算法的文档：
  - 线性回归与逻辑回归 + "这个用LR就能解决"的自信
  - 决策树与随机森林 + 集成学习的装逼说法
  - 支持向量机(SVM) + 核函数的神秘解释
  - K近邻算法(KNN) + 简单算法的巧妙包装
  - K-means聚类 + 无监督学习的价值阐述
  - 朴素贝叶斯 + 概率模型的优雅描述

### Requirement: 深度学习文档
The system SHALL provide documentation on deep learning fundamentals with impressive terminology.

#### Scenario: 深度学习学习
- **WHEN** 用户学习深度学习
- **THEN** 能够阅读到涵盖以下内容的文档：
  - 神经网络基础 + "其实就是模拟大脑"的通俗解释
  - 卷积神经网络(CNN) + 计算机视觉领域的专业表达
  - 循环神经网络(RNN) + 序列建模的重要性
  - 优化算法与正则化 + 调参经验的炫耀
  - 深度学习框架介绍 + "我用PyTorch/TensorFlow做过..."

### Requirement: 前沿技术文档
The system SHALL provide documentation on cutting-edge AI technologies with buzzword mastery.

#### Scenario: 前沿技术学习
- **WHEN** 用户了解前沿技术
- **THEN** 能够阅读到涵盖以下内容的文档：
  - Transformer架构 + "Attention is All You Need"的引用
  - 大语言模型(LLM) + ChatGPT/GPT-4的深度点评
  - 生成式AI + AIGC概念的正确使用
  - 多模态AI + 跨模态融合的专业说法
  - AI Agent + 智能体的未来展望

### Requirement: 实际应用文档
The system SHALL provide documentation on practical AI applications with business value articulation.

#### Scenario: 应用案例学习
- **WHEN** 用户学习实际应用
- **THEN** 能够阅读到涵盖以下应用的文档：
  - 计算机视觉应用 + 安防/医疗/自动驾驶案例
  - 自然语言处理应用 + 智能客服/内容生成场景
  - 推荐系统 + 电商/内容平台的商业价值
  - AI工具与平台使用 + "我每天都在用Copilot"
  - AI项目实战案例 + 从0到1的项目包装技巧

### Requirement: 文档格式规范
The system SHALL ensure all documentation follows consistent formatting standards with chui-niu sections.

#### Scenario: 文档阅读体验
- **WHEN** 用户阅读任何文档
- **THEN** 文档应包含：
  - 清晰的标题和层级结构
  - 关键概念的定义和解释
  - 代码示例（如适用）
  - 图表和示意图
  - 总结和要点回顾
  - 延伸阅读资源
  - 【吹牛指南】板块，包含：
    - 吹牛金句
    - 不同场景的话术
    - 避坑提醒
