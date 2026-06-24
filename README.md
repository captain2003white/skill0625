# topdown-level-design

> AI 协作俯视角射击关卡设计工具箱  
> AI-collaborative Top-down Shooter Level Design Toolkit

一个结构化的 AI 协作方法体系，用于从概念到完整设计文档的关卡设计流程。包含 **12 种 AI 协作方法** 和 **4 轮迭代式设计流程**。

A structured AI collaboration methodology for game level design — from concept to production-ready design documents. Includes **12 AI collaboration methods** and a **4-round iterative design process**.

---

## 12 种 AI 协作方法

| # | 方法 | 适用轮次 | AI 角色 |
|---|------|---------|--------|
| ① | **多轮对话推进** (Multi-turn Dialogue) | 全流程 | 结构化倾听者 |
| ② | **发散与收敛** (Diverge & Converge) | 概念/细化 | 多元方案生成器 |
| ③ | **魔鬼代言人** (Adversarial Review) | 细化/Review | 反对派/挑刺者 |
| ④ | **竞品模式迁移** (Pattern Transfer) | 概念 | 模式提取器 |
| ⑤ | **节奏曲线推演** (Pacing Simulation) | 概念 | 节奏分析师 |
| ⑥ | **设计叙事化** (Design Narrative) | 细化/Review | 叙事者/体验模拟器 |
| ⑦ | **玩家体验模拟** (Player XP Simulation) | 细化/Review | 玩家替身 |
| ⑧ | **资源经济推演** (Resource Economy) | 细化/文档 | 数值计算器 |
| ⑨ | **意图一致性检查** (Intent-Experience Align) | 细化/Review | 一致性审查员 |
| ⑩ | **新手引导审计** (Onboarding Audit) | Review | 完全新手模拟器 |
| ⑪ | **多方案压力测试** (Stress Test) | Review | 假设生成器 |
| ⑫ | **场景制作规范** (Scenario Bridge) | 文档 | 设计→工程翻译器 |

## 4 轮迭代流程

```
第一轮：概念确立  ──→  第二轮：细化设计  ──→  第三轮：设计文档  ──→  第四轮：Review
   ②发散与收敛         ①多轮对话推进        ①多轮对话推进          ③魔鬼代言人
   ④竞品迁移           ⑦玩家体验模拟        ⑫场景制作规范          ⑪压力测试
   ⑤节奏推演           ⑧资源经济推演        ⑥设计叙事化            ⑩新手引导
                        ⑨意图一致性                                 ⑨意图一致性
```

## 设计原则

此 Skill 内置了俯视角射击关卡的核心设计原则：

- **心流三角**：引导 → 挑战 → 奖励
- **路线节奏**：起 → 承 → 转 → 合
- **时序性**：空间锁钥 > 时间门槛 > 能力门槛

## 输出产物

每次完整设计产出：
```
mapN.md  ← 完整设计文档（含场景制作规范）
```

包含：体验定位 → 节奏蓝图 → 房间详情 → 特殊机制 → 波次配置 → 场景制作规范

## 使用方式

在 Claude Code 中调用此 skill：

```
/topdown-level-design 开始设计第 N 张地图，主题是 XXX
/topdown-level-design 修改 mapN.md，重点在 XXX
```

## 许可

MIT
