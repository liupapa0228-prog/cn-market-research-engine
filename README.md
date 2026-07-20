# 中文市场 · 竞品与行业研究引擎 (cn-market-research-engine)

> A Claude Code Skill for **rigorous competitor & market research in Chinese markets** — generic engine + pluggable vertical packs.

一套给 **中文市场**用的竞品与行业研究方法,封装成 Claude Code Skill。换一个"赛道包"即可从创始人 IP 切到香氛、母婴、任何中文赛道。

---

## 为什么需要它 (和别的营销 skill 有什么不同)

市面上的营销/竞品研究 skill 大多有两个问题,这个 skill 正好补上:

| 别的 skill 常见问题 | 本 skill |
|---|---|
| 英文 / SEO / 广告库导向,够不着中文平台 | **中文信源优先**:小红书 / 抖音 / 视频号 / 公众号 / 电商 / 垂直社区 |
| 喂个网址 → 模型**脑补**出"听起来很专业"的结论(幻觉重灾区) | **真实数据严谨性**:每条结论带证据等级,关键结论过对抗核验,**查不到就标黑盒,绝不编造** |
| 写死在一个赛道,换个行业用不了 | **通用引擎 + 可插拔赛道包**,任何中文赛道复用 |

**一句话:它不让模型替你编市场,它逼模型去查、去分级、去自我反驳。**

---

## 核心架构:引擎 + 赛道包

```
🔧 通用引擎(不限赛道)
   前置·意图确认 → 定对象 → 拆角度 → 采集 → 结构化 → 证据分级+对抗核验 → 双向对撞
   + 分析框架层(竞品维度 / 认知×成熟度 / Master Avatar / 独特机制 / 心智模型 / 波特五力 / STP)

🔌 赛道包(薄配置,按需换)
   信源 · 画像字段 · 头部对象 · 合规点
```

引擎是本体,赛道包是插件。做香氛就换香氛包,做母婴就换母婴包,引擎一行不动。

---

## 安装

```bash
# 克隆后,把 skill 文件夹拷进你的 Claude 个人 skills 目录
git clone https://github.com/liupapa0228-prog/cn-market-research-engine.git
cp -r cn-market-research-engine/cn-market-research-engine ~/.claude/skills/
```

装好后,当你说"帮我做 XX 赛道的竞品分析 / 行业调研 / 看看谁是头部"时,Claude 会自动调用。

## 怎么用

三种用法,按你用的工具选:

**1. Claude Code(推荐)**

把整个 skill 文件夹放进 `~/.claude/skills/`(或项目内的 `.claude/skills/`),重启会话后直接说"帮我调研XX赛道 / XX竞品分析"即可自动触发,**不需要任何额外提示词**;也可以显式说"用中文市场研究引擎分析XX"。

**2. claude.ai 网页版**

在设置里上传 Skill(把本 skill 文件夹 zip 打包后上传),之后同样在对话里直接提研究需求即可触发。

**3. 其他 AI 工具(无 skill 机制的)**

把 `SKILL.md` 全文作为系统提示词或首条消息粘贴进去,再提你的研究需求。

**开场白示例**(直接说人话即可):

> "我想调研香氛赛道的买手店模式能不能做,预算 X 万,我的资源是 XX——请按引擎跑,交付一页纸结论+完整报告"

- "帮我扒一下中文播客赛道,头部是谁、怎么赚钱、我有没有机会"
- "做个新中式茶饮的竞品和市场分析,要能拿来定位"

Claude 会先和你确认**目的 + 交付物**,然后走引擎七步,产出头版"1+1+1 结论区"+ 带证据等级的完整报告。

完整方法见 [`cn-market-research-engine/SKILL.md`](cn-market-research-engine/SKILL.md);输出长什么样见 [`examples/sample-output.md`](examples/sample-output.md)。

---

## 证据分级(本 skill 的硬规矩)

- **【可查证】** 有公开信源(官网 / 案例页 / 招聘 JD / 采访 / 媒体 / 平台公示)
- **【推断】** 从作品痕迹、定价、更新频率间接推断
- **【黑盒】** 查不到就如实说,**禁止编造**

---

## License

MIT — 见 [LICENSE](LICENSE)。欢迎 fork、加你自己的赛道包。

> v1.7,从实战沉淀、持续迭代。是默认起手式,不是教条。
