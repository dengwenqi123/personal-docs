# AI 周报

## UT 单元测试用例生成

1. 完成基于 cmocka 的 UT agent skill 开发，覆盖完整测试用例生成流程
2. 落地 UT agent，可准确生成符合 Vela/NuttX 规范的单元测试用例，显著降低手写 UT 成本

代码仓库：https://git.n.xiaomi.com/vela-engineering-platform/llm/ai-unit-test-generator

**下周计划：**
1. 整理各团队不同类型 UT 测试的 skills，扩大覆盖范围
2. 各团队选 2-3 人作为试点，迭代优化 UT 测试用例生成流程

---

## AI 辅助 JIRA Bug 解决

1. 完成 kiro crash 自动分析的 skill 扩展，解析模型升级至 claude-sonnet-4.6，为后续准确率迭代打好基础
2. 调研研发修复 crash 及测试用例失败问题的典型路径，梳理 AI 介入的关键节点

**下周计划：**
1. 推进 TMG 方案 Demo 可行性验证，跑通端到端流程
2. 基于已解决的 JIRA bug 验证 AI 分析流程，建立效果 baseline
3. 持续迭代 kiro crash 分析流程，提升根因定位准确率

---

## CR 代码评审

1. 完成 CR 插件开发，已可在 opencode 中直接使用
2. 持续沉淀 Vela CR 检查规则，构建团队专属规则库

**下周计划：**
1. 对 Vela 已合入的 gerrit patch 启动 AI CR 批量扫描，扫描问题自动创建 jira
2. 持续沉淀 Vela CR 检查规则


## AI 辅助JIRA Bug 解决
1. 基于kiro 自动分析crash 根因，增加了 skill 支持，同时将解析模型切换至 claude-sonnet-4.6
2. 在熟悉研发修复crash bug 和 测试用例失败问题的修复思路

**下周计划：**
1. 根据已经解决的JIRA bug, 尝试借助AI 自己分析走一遍流程
2. 尝试TMG 方案 Demo 的可行性
3. 迭代现有基于kiro 自动分析crash 的流程，提高分析的准确率
