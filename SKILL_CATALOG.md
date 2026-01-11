# 技能目录

> 所有可用技能的完整清单

## Master型技能 (总控调度)

### art-master
**描述**: 艺术风格主控 - 自动生成艺术风格提示词
**功能**: 艺术风格识别、色彩系统生成、风格方案输出
**子模块**: color-analyzer, style-generator, art-optimizer

### design-master
**描述**: 设计系统主控 - 完整品牌视觉方案
**功能**: 品牌定位、视觉设计、设计规范
**子模块**: brand-analyzer, visual-designer, spec-generator

### product-master
**描述**: 产品设计主控 - 产品摄影与展示
**功能**: 产品分析、摄影方案、场景设计
**子模块**: product-analyzer, photographer, scene-designer

### prompt-master
**描述**: 提示词主控 - 智能提示词生成与优化
**功能**: 意图识别、模块路由、提示词组装
**子模块**: intent-analyzer, module-router, prompt-assembler

### video-master
**描述**: 视频创作主控 - 视频脚本与分镜
**功能**: 脚本生成、分镜设计、镜头规划
**子模块**: script-writer, storyboard-artist, camera-planner

## Worker型技能 (专注执行)

### domain-classifier
**描述**: 领域分类器 - 智能识别任务领域
**功能**: 领域识别、意图分析、复杂度评估
**输入**: 自然语言描述
**输出**: 领域标签 + 置信度

### prompt-generator
**描述**: 提示词生成器 - 基于模板生成提示词
**功能**: 模板选择、参数填充、内容生成
**输入**: 主题 + 风格
**输出**: 完整提示词

### prompt-analyzer
**描述**: 提示词分析器 - 多维度质量评估
**功能**: 结构分析、质量评分、问题诊断
**输入**: 提示词
**输出**: 分析报告 + 改进建议

## Analysis型技能 (逆向分析)

### prompt-extractor
**描述**: 模块提取器 - 提取提示词结构化模块
**功能**: 模块识别、分类提取、结构化输出
**输入**: 原始提示词
**输出**: JSON结构化模块

### prompt-xray
**描述**: 提示词X光 - 深度分析与规律提取
**功能**: 逆向工程、规律发现、知识提取
**输入**: 优秀提示词案例
**输出**: 知识库 + 优化模板

## Learning型技能 (知识积累)

### universal-learner
**描述**: 通用学习器 - 持续学习与知识库更新
**功能**: 特征扫描、新特征识别、库更新
**输入**: 新案例/新Prompt
**输出**: 更新后的知识库 + 学习报告

## Module型技能 (子功能)

### learner.md
**描述**: 学习模块 - 知识积累与更新
**功能**: 特征学习、库更新、版本管理
**调用方式**: 被Master型技能调用

## 技能使用示例

### 示例1: 生成电影级肖像
```
输入: "生成张艺谋风格的亚洲女性肖像"
流程: art-master → domain-classifier → prompt-generator → QA
输出: 完整提示词 + 技术参数
```

### 示例2: 优化提示词
```
输入: "优化: A woman with eyes"
流程: prompt-extractor → prompt-analyzer → prompt-generator → learner
输出: 优化后提示词 + 分析报告 + 知识更新
```

### 示例3: 品牌视觉系统
```
输入: "为护肤品设计品牌视觉"
流程: design-master → 多团队并行 → 整合 → QA → 知识沉淀
输出: 完整方案 + 设计规范 + 组件库
```

## 技能选择指南

需要调度其他技能? → Master型
需要持续学习? → Learning型
需要逆向分析? → Analysis型
需要被调用? → Module型
单一功能? → Worker型

---

**技能总数**: 15+  
**覆盖领域**: 艺术、设计、产品、视频、提示词  
**版本**: v1.0  
**更新**: 2026-01-11
