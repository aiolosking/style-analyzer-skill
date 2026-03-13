---
name: style-analyzer
description: Analyze and mimic an author's writing style based on text samples, and use the extracted style to WRITE new articles. Use when the user uploads articles and asks to "analyze this style", "extract the author's writing style", or when the user asks to "write an article imitating this style" (模仿风格写文章).
---

# Style Analyzer & Mimicry Guide

This skill provides a structured methodology for analyzing an author's writing style across multiple text samples, extracting both their consistent traits and thematic adaptations, and using that profile to write new articles.

## Workflow

1. **Analyze (If requested or if samples are provided)**: 
   - Read the provided text samples.
   - Perform Cross-Text Comparison, Macro & Micro Analysis.
   - Generate the detailed style profile and mimicry guide based on the provided JSON structure.
2. **Write/Mimic (If requested to write an article)**:
   - If a style profile already exists in context (or was just generated), use the mimicry guidelines (especially thinking patterns, sentence structures, and signature phrases) to write the new article.
   - Ensure the new article strictly adheres to the "comprehensive_mimicry_guide".

## Analysis Dimensions (For Style Extraction)
- **Macro Style Dimensions**: Thinking Patterns, Value Orientation, Expression Intent, Cross-Text Consistency.
- **Micro Style Dimensions**: Language (sentence patterns, vocabulary), Structure, Narrative, Emotion, Uniqueness, Rhythm.

## Output Format for Analysis

Generate the analysis using the following structured format (JSON or Markdown representation of this structure):

```json
{
  "作者风格概要": {
    "风格核心定义": "...",
    "风格稳定性": "...",
    "风格适应性": "...",
    "风格独特性": "..."
  },
  "跨文本恒定特征": {
    "思维特征": { "核心思维模式": "...", "问题切入角度": "...", "论证结构": "...", "恒定思维模仿要点": "..." },
    "表达意图": { "核心目的": "...", "读者定位": "...", "互动模式": "...", "恒定意图模仿要点": "..." },
    "结构框架": { "通用结构模式": "...", "进展节奏": "...", "首尾处理": "...", "恒定结构模仿要点": "..." },
    "语言风格": { "恒定句式特征": "...", "核心词汇偏好": "...", "标志性表达": "...", "恒定语言模仿要点": "..." }
  },
  "主题相关适应特征": {
    "主题类型A": { "适应性思维特征": "...", "适应性结构特征": "...", "适应性语言特征": "...", "适应性模仿要点": "..." }
  },
  "单篇详细分析": {
    "文章1": {
      "宏观风格": { "思维模式": "...", "价值取向": "...", "表达意图": "...", "整体架构": "..." },
      "微观风格": { "language": "...", "structure": "...", "narrative": "...", "emotion": "...", "thinking": "...", "uniqueness": "...", "cultural": "...", "rhythm": "..." }
    }
  },
  "风格变化分析": {
    "主题影响": "...", "受众影响": "...", "风格进化": "...", "核心不变": "..."
  },
  "综合模仿指南": {
    "风格核心要素": [],
    "模仿优先级": { "必备元素": [], "重要元素": [], "可选元素": [] },
    "模仿步骤": {},
    "主题适配策略": {},
    "常见模仿误区": []
  }
}
```
