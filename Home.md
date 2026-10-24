# 欢迎来到 jianhao-travel-planner（见好 · 旅行规划器）

**一个装在 AI 助手里的旅行路书工作流**：联网实查 + 多源交叉验证，产出可核验、能执行的旅行攻略——覆盖吃/住/行/玩/拍/避雷全维度，附美食情报卡、基准骨架与机械校验工具。

## 快速入口

| 你想 | 去这里 |
|---|---|
| 第一次使用（30 分钟跑通） | [TUTORIAL.md](https://github.com/awangwang123/jianhao-travel-planner/blob/main/TUTORIAL.md) |
| 做一本出境路书 | [[出境指南]]（签证/双币种/过境签/领保） |
| 看成品长什么样 | [[案例与样张]]（国内 5 天 4 晚 + 出境 7 天样张） |
| 遇到问题 | [[常见问题]] |

## 当前版本：v1.17（2026-10-24）

- ✅ **独立生成工具链**：不装技能也能用——按 schema 填 trip_data.json，四步机械全链（数据校验 V01-V22 → 生成 → 导览图 → 成品检查）
- ✅ tools/ 随包八件：生成器 / 数据校验器 / 导览图程序化 / 事实候选结构 / 计费口径 / 统一入口 / 配置检测 / 验图，附合成样本与四套回归测试
- ✅ 检查器改进：日程区块属性形态兼容 / 零时段明确报错不漏检 / 餐段误报收紧
- ✅ 作息默认节奏：默认 09:30—10:00 开始游玩，路书不写起床细节；早间玩法列可选建议
- ✅ 此前（v1.14）：出境能力包 / 真底图导览图 / 数据预抓 / 三档位交付
- ⬇️ **稳定版下载**：[Releases 页](https://github.com/awangwang123/jianhao-travel-planner/releases)（主分支为最新开发态，使用以 Releases 为准）；完整版本史见主仓 [CHANGELOG](https://github.com/awangwang123/jianhao-travel-planner/blob/main/CHANGELOG.md)

## 两条使用路线

- **路线 A：Claude Code**（功能最全，hooks 可强制交付闸）
- **路线 B：任意 AI 助手**（Kimi/DeepSeek/通义千问等——贴 SKILL.md + 开工口令即可）

## 这个项目的不同

普通攻略给你「答案」，这个项目教你**核验答案**：每条关键信息带来源与时戳、查不到的明说【未核实】、交稿前过 24 项机械检查——因为 AI 会犯错，所以把「错」设计成可被抓出来的。

> Star 变化、版本规划与讨论见 [Discussions](https://github.com/awangwang123/jianhao-travel-planner/discussions) 与 [CHANGELOG](https://github.com/awangwang123/jianhao-travel-planner/blob/main/CHANGELOG.md)。
