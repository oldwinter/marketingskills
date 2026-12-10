> **中文 fork 提示：** 本仓库是 [`coreyhaines31/marketingskills`](https://github.com/coreyhaines31/marketingskills) 的非官方中文 fork，当前同步上游 commit 为 `e3c5fbbd53ff1d45fd9e868025a78f23064383e3`。

# Marketing Skills 中文版

这是一套面向 AI Agent 的营销 Skill 集合，覆盖转化优化、文案、SEO、付费广告、分析、增长、留存、销售赋能、活动营销、转化跟踪、外链建设和竞品增长拆解。本 fork 为全部 53 个运行时 Skill 增加中文触发说明与中文执行导读，同时保留上游英文正文和 `references/` 作为精确技术契约。

## 安装中文版

使用 skills CLI 安装全部 Skill：

```bash
npx skills add oldwinter/marketingskills
```

只安装指定 Skill：

```bash
npx skills add oldwinter/marketingskills --skill cro copywriting
```

在 Claude Code 中通过 plugin marketplace 安装：

```text
/plugin marketplace add oldwinter/marketingskills
/plugin install marketing-skills
```

也可以直接 clone 中文 fork：

```bash
git clone https://github.com/oldwinter/marketingskills.git
cp -r marketingskills/skills/* .agents/skills/
```

## 使用方式

安装后直接用中文描述营销任务即可，例如：“审计这个落地页为什么转化率低，并给出可验证的 A/B 测试方案。”所有 Skill 会优先读取 `.agents/product-marketing.md` 中的产品、受众与定位上下文；新项目建议先使用 `product-marketing` Skill 建立该文件。

## 中文化边界

- `name`、Skill slug、plugin 名、命令、参数、路径、URL、事件名、指标、平台字段、schema 和代码保持原样。
- 中文导读负责触发、执行顺序与边界；详细框架、模板、法规说明和平台规格仍以同一 Skill 的英文正文及 `references/` 为准。
- 本 fork 不是 Corey Haines 的官方发行；上游作者与 MIT 许可信息保持不变。
- 同步策略、许可边界与验证要求见 [`docs/translation-profile.zh-CN.md`](docs/translation-profile.zh-CN.md)。

---

下面保留上游 README，方便核对原始说明、安装方式与维护信息。

# Marketing Skills for AI Agents

[![Marketing Skills](https://marketing-skills.com/badge/badge.svg)](https://marketing-skills.com/?utm_source=github&utm_medium=readme&utm_campaign=readme-badges&utm_content=marketingskills_badge) [![Subscribe to Swipe Files](https://marketing-skills.com/badge/subscribe.svg)](https://swipefiles.com/?utm_source=github&utm_medium=readme&utm_campaign=readme-badges&utm_content=marketingskills_subscribe)

A collection of AI agent skills focused on marketing tasks. Built for technical marketers and founders who want AI coding agents to help with conversion optimization, copywriting, SEO, analytics, and growth engineering. Works with Claude Code, OpenAI Codex, Cursor, Windsurf, and any agent that supports the [Agent Skills spec](https://agentskills.io).

Built by [Corey Haines](https://corey.co?ref=marketingskills). Need hands-on help? Check out [Conversion Factory](https://conversionfactory.co?ref=marketingskills) — Corey's agency for conversion optimization, landing pages, and growth strategy. Want to learn more about marketing? Subscribe to [Swipe Files](https://swipefiles.com?ref=marketingskills). Want to get dangerously good at using AI for marketing? Check out [AI Marketing Training](https://conversionfactory.co/offers/ai-marketing-training?ref=marketingskills). Want an autonomous AI agent that uses these skills to be your CMO? Try [Magister](https://magistermarketing.com?ref=marketingskills).

New to the terminal and coding agents? Check out the companion guide [Coding for Marketers](https://codingformarketers.com?ref=marketingskills).

Want your agent to read your marketing accounts? Follow the [guided tool connection workflow](tools/SETUP.md) for scoped credentials and a first read-only result.

**Contributions welcome!** Found a way to improve a skill or have a new one to add? [Open a PR](#contributing).

Run into a problem or have a question? [Open an issue](https://github.com/oldwinter/marketingskills/issues) — we're happy to help. Upstream source of record: [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills).

## Partners

The library is free and MIT-licensed. [Verified Partners](tools/REGISTRY.md#verified-partners) fund the work — vetted, disclosed tool integrations, listed alongside the neutral options and never influencing what the core skills recommend. The full rules and boundaries are in [tools/PARTNERS.md](tools/PARTNERS.md). [Become a partner →](https://marketing-skills.com/sponsorship)

<!-- PARTNERS:START -->
> ◆ **[Converly](https://converly.io)** — *Conversion tracking / attribution.* Server-side conversion tracking that fires when someone submits a form, books a meeting, or starts a chat — passing click IDs and identifiers for Enhanced Conversions (Google) and stronger match quality (Meta), across about 100 tools. CLI + MCP so your agent sets it up in minutes. → [Integration guide](tools/integrations/converly.md)

> ◆ **[Ploy](https://ploy.ai)** — *AI website & growth platform.* AI marketing platform built around a hosted website builder — an in-app agent that builds and publishes pages, PloyDB for pages at scale, routing to add pages to an existing site, built-in analytics and visitor identification, and a CLI for coding agents. → [Integration guide](tools/integrations/ploy.md)

> ◆ **[AISA](https://aisa.one)** — *SEO, search & social data.* One AISA key, pay as you go, instead of a subscription to every data platform. Agents get SEO, search, social, and market data from Similarweb, Semrush, Ahrefs, DataForSEO, Tavily, Reddit, X, and more through REST or MCP, and pay only for the calls they make. → [Integration guide](tools/integrations/aisa.md)

> ◆ **[Omnia](https://www.useomnia.com)** — *AI search visibility (AEO).* Omnia tracks how AI engines answer your customers' questions every day: visibility, citations, Share of Voice and sentiment for your brand and competitors. Connect the Omnia MCP to Claude and these skills run on real AI answers data instead of guesses. Or let your Omnia Agent turn it into prioritized work that you review and approve. → [Integration guide](tools/integrations/omnia.md)

> ◆ **[Livestorm](https://livestorm.co)** — *Webinars & virtual events.* Browser-based platform for webinars, virtual events, and online meetings, with registration pages, live engagement, recordings, and analytics. A REST API, webhooks, and an official MCP server let agents create events, manage registrants, and pull attendance data. → [Integration guide](tools/integrations/livestorm.md)

> ◆ **[Manifold MCP](https://manifoldmcp.com)** — *SEO tools.* One MCP server sign-in gives Claude, ChatGPT, or Cursor live data from Google search, AI answers, Search Console, Analytics, Google Maps, Reddit, TikTok, Instagram, YouTube, Facebook, LinkedIn, ad libraries, app stores, Amazon, Google Shopping, and company/people enrichment — without an account at each platform. Free plan includes 250 credits/month. → [Integration guide](tools/integrations/manifold-mcp.md)

> ◆ **[AXL](https://axl.tech)** — *AI-native sales & marketing OS.* Comes with a hosted MCP server. Agents can build and operate connected websites, CRM, booking, payments, email campaigns, AI chatbots, messaging, courses, live and automated webinars, video hosting and automations from one customer history. → [Integration guide](tools/integrations/axl.md)
<!-- PARTNERS:END -->

<!-- The Partners block above is generated from partners.json — run `node scripts/sync-partners.mjs` after editing it. -->

## What are Skills?

Skills are markdown files that give AI agents specialized knowledge and workflows for specific tasks. When you add these to your project, your agent can recognize when you're working on a marketing task and apply the right frameworks and best practices.

## How Skills Work Together

Skills reference each other and build on shared context. The `product-marketing` skill is the foundation — every other skill checks it first to understand your product, audience, and positioning before doing anything.

```
                            ┌──────────────────────────────────────┐
                            │          product-marketing           │
                            │    (read by all other skills first)  │
                            └──────────────────┬───────────────────┘
                                               │
    ┌──────────────┬─────────────┬─────────────┼─────────────┬──────────────┬──────────────┐
    ▼              ▼             ▼             ▼             ▼              ▼              ▼
┌──────────┐ ┌──────────┐ ┌──────────┐ ┌────────────┐ ┌──────────┐ ┌─────────────┐ ┌───────────┐
│  SEO &   │ │   CRO    │ │Content & │ │  Paid &    │ │ Growth & │ │  Sales &    │ │ Strategy  │
│ Content  │ │          │ │   Copy   │ │Measurement │ │Retention │ │    GTM      │ │           │
├──────────┤ ├──────────┤ ├──────────┤ ├────────────┤ ├──────────┤ ├─────────────┤ ├───────────┤
│seo-audit │ │cro       │ │copywritin│ │ads         │ │referrals │ │revops       │ │mktg-ideas │
│ai-seo    │ │signup    │ │copy-edit │ │ad-creative │ │free-tools│ │sales-enable │ │mktg-psych │
│site-arch │ │onboarding│ │cold-email│ │ab-testing  │ │churn-    │ │launch       │ │customer-  │
│programm  │ │popups    │ │emails    │ │analytics   │ │ prevent  │ │pricing      │ │ research  │
│schema    │ │paywalls  │ │social    │ │            │ │community │ │competitors  │ │reverse-   │
│content   │ │          │ │video     │ │            │ │lead-magnt│ │comp-profile │ │ eng-mktg  │
│aso       │ │          │ │image     │ │            │ │co-mktg   │ │directory    │ │           │
│link-build│ │          │ │sms       │ │            │ │          │ │prospecting  │ │           │
└────┬─────┘ └────┬─────┘ └────┬─────┘ └─────┬──────┘ └────┬─────┘ └──────┬──────┘ └─────┬─────┘
     │            │            │              │             │              │              │
     └────────────┴─────┬──────┴──────────────┴─────────────┴──────────────┴──────────────┘
                        │
         Skills cross-reference each other:
           copywriting ↔ cro ↔ ab-testing
           revops ↔ sales-enablement ↔ cold-email
           seo-audit ↔ schema ↔ ai-seo
           customer-research → copywriting, cro, competitors
```

See each skill's **Related Skills** section for the full dependency map.

## Available Skills

<!-- SKILLS:START -->
| Skill | Description |
|-------|-------------|
| [ab-testing](skills/ab-testing/) | 当用户要规划、执行或解读 A/B 测试，或要判断结果是否真实、能否停止、哪个版本胜出、是否值得测试时使用：样本量、时长、显著性、假设与实验 backlog；英文触发词包括 A/B test、split... |
| [ad-creative](skills/ad-creative/) | 当用户要撰写或评审广告创意，或要判断投放/淘汰哪条广告、hook 或 angle 时使用：Google、Meta、LinkedIn、TikTok 的 headlines、primary text... |
| [ads](skills/ads/) | 当用户要规划、执行或修复 Google、Meta、LinkedIn 付费广告，或要判断广告是否值得做、渠道与预算如何分配、CPA 为何上升、是否关停 campaign 时使用：PPC、ROAS、Performance... |
| [ai-seo](skills/ai-seo/) | 当用户要在 AI 回答（ChatGPT、Perplexity、AI Overviews）中被引用和推荐，或要弄清 AI 为何引用竞品、哪类内容会被引用、llms.txt 或某种页面格式是否值得做时使用：AEO、GEO、AI... |
| [analytics](skills/analytics/) | 当用户要搭建或审计分析体系，或要确认某个指标算法是否正确、该埋什么事件、事件如何命名时使用：tracking... |
| [aso](skills/aso/) | 当用户要审计或优化 App Store、Google Play 商店页，或要决定标题、关键词、截图，或排查下载量为何偏低时使用：subtitle、description、评分以及与竞品商店页对比；英文触发词包括 ASO audit、app... |
| [attribution](skills/attribution/) | 当用户要判断哪些营销真正带来收入、某个渠道是否有效、该信哪套数字，或要衡量 podcast、dark social 的贡献时使用：归因模型、平台虚高、MMM、incrementality 与 holdout... |
| [churn-prevention](skills/churn-prevention/) | 当用户要降低流失，或要弄清客户为何取消、该给折扣还是暂停、如何设计挽留与催收时使用：取消流程、exit survey、save offer、dunning 与失败支付恢复。召回邮件参见 emails，应用内升级屏参见 paywalls。... |
| [co-marketing](skills/co-marketing/) | 当用户要寻找联合营销伙伴或策划共同 campaign，或要判断伙伴是否合适、体量不匹配是否有影响、如何分工与分配线索时使用：integration partner、cross-promotion、co-branded... |
| [cold-email](skills/cold-email/) | 当用户要撰写或执行 B2B 冷启动外联，或要判断开场白、联系理由、邮件是否有效、为何无人回复时使用：cold email、follow-up、sending... |
| [community-marketing](skills/community-marketing/) | 当用户要建立或增长线上社区，或要判断社区是否值得做、托管在哪、成员为何沉默时使用：Discord、Slack、论坛、参与度、community-led growth、advocate。推荐计划参见 referrals，创作者合作参见... |
| [competitor-profiling](skills/competitor-profiling/) | 当用户要把竞品研究成带日期的档案，或要弄清对手的定价、对外宣称与动作，或要检验某个竞品结论是否公允时使用：定位、定价、功能、评价、SEO，并把观察到的事实与推断分开。比较页参见 competitors，battle card 参见... |
| [competitors](skills/competitors/) | 当用户要创建或审计对比页与替代方案页（'X vs Y'、'X alternative'、'best X alternatives'），或要确认公开页面可以怎样描述竞品时使用：页面格式、合规表述与过期页面清理。竞品调研参见... |
| [content-strategy](skills/content-strategy/) | 当用户要规划内容、决定优先做哪个主题或哪一篇、或排查内容为何带不来客户时使用：topic cluster、编辑日历、与客户和搜索需求挂钩的内容路线图。撰写参见 copywriting，SEO 审计参见 seo-audit，社交内容参见... |
| [conversion-tracking](skills/conversion-tracking/) | 当用户要搭建、审计或修复 Google Ads、Meta、GA4、LinkedIn、TikTok 的转化跟踪，或排查转化缺失、重复计数时使用：GTM、pixel、CAPI、Enhanced Conversions、offline... |
| [copy-editing](skills/copy-editing/) | 当用户要编辑、收紧、校对或刷新已有文案，或要判断某句该保留、删除还是修改时使用，不重写整篇。每次编辑都清除 AI 腔：'it's not X, it's Y' 式反转、'no X, no Y, no Z'... |
| [copywriting](skills/copywriting/) | 当用户要撰写或改写页面文案（首页、落地页、定价页、功能页），或要决定用哪个 headline、承诺与信息主线时使用。先判断输入类型（空白... |
| [cro](skills/cro/) | 当用户要提升页面或表单转化，或要弄清页面为何不转化、应先改什么、该增加还是删除字段与元素时使用：落地页、定价页、lead form，或只给一个 URL 求诊断。注册流程参见 signup，激活参见 onboarding，弹窗参见... |
| [customer-research](skills/customer-research/) | 当用户要开展或综合客户研究，或要判断客户引述、评价与反馈的真实含义、可以安全得出什么结论、下一步该问什么时使用：访谈、问卷、VOC、persona、JTBD，以及从 Reddit 和评价中挖掘客户语言。用研究写文案参见... |
| [directory-submissions](skills/directory-submissions/) | 当用户要把产品提交到创业、SaaS、AI、MCP 与评测目录，或要判断哪些目录值得投、收录是否有效时使用：Product Hunt、G2、Capterra、AlternativeTo、MCP registry、awesome... |
| [emails](skills/emails/) | 当用户要创建或改进自动化邮件序列，或要决定发什么、何时发、某封邮件或流程是否有效时使用：welcome、onboarding、nurture、win-back 流程。避免 'it's not X, it's Y'、'no X, no Y,... |
| [events](skills/events/) | 当用户要规划、执行、赞助或演讲活动，或要判断活动或展位是否值回成本时使用：webinar、conference、booth、meetup、到场率，以及活动后跟进转 pipeline。发布参见 launch，联合 webinar 参见... |
| [free-tools](skills/free-tools/) | 当用户要把免费工具作为营销手段规划或实现，或要判断某个工具点子是否值得做、该选哪一个时使用：calculator、grader、generator 等用于获客、SEO 与外链的互动工具。可下载 lead magnet 参见... |
| [image](skills/image/) | 当用户要创建、生成、编辑或优化营销图像，或要决定采用生成、设计还是拍摄方式时使用：博客头图、社交图、产品 mockup、banner、OG image。广告图参见 ad-creative，视频参见 video。 Use when the... |
| [influencer-marketing](skills/influencer-marketing/) | 当用户要做创作者、influencer 或品牌大使合作，或要判断哪些创作者合适、付多少、买哪些权利、赞助是否有效时使用：筛选、合同、brief、UGC、newsletter 与播客赞助、FTC 披露。联盟分成参见... |
| [launch](skills/launch/) | 当用户要规划产品或功能发布，或要判断是否已就绪、何时公布、如何获得关注时使用：Product Hunt、beta 与 early access、waitlist、发布 GTM、检查清单、release notes。发布后的持续营销参见... |
| [lead-magnets](skills/lead-magnets/) | 当用户要规划或改进 lead magnet，或要决定用什么换取邮箱、索取多少信息（gating、表单字段）时使用：checklist、模板、ebook、gated guide、content upgrade。互动工具参见... |
| [link-building](skills/link-building/) | 当用户要获取能提升排名与 AI 引用的外链和提及，或要弄清如何让对方链接、某种手法是否安全、可以去哪里购买位置时使用：link gap、未链接提及、失效链接、guest post、link marketplace。付费链接先说明... |
| [marketing-council](skills/marketing-council/) | 当用户想要多位专家对某个营销决策的独立看法，或想知道某位著名营销人会怎么说时使用：模拟顾问团（Seth Godin、David Ogilvy、April Dunford、Byron Sharp... |
| [marketing-ideas](skills/marketing-ideas/) | 当用户要为软件产品找营销点子或增长战术，或要在时间与预算有限、常规渠道已用尽时决定下一步试什么时使用：来自 139 条点子的库。具体渠道参见对应 Skill（ads、social、emails 等），完整计划参见... |
| [marketing-loops](skills/marketing-loops/) | 当用户要让 AI Agent 按节奏或触发条件运行可重复的营销任务，或要定义每周/每日自动检查该做什么、记住什么、何时停止时使用：SEO 与广告巡检、流失监控、外联分诊。一次性点子参见 marketing-ideas，测试循环参见... |
| [marketing-plan](skills/marketing-plan/) | 当用户需要为客户、被投企业或自有产品制定完整营销或 GTM 计划，或要在固定团队与预算下安排多项举措的优先级与顺序时使用：渠道、预算、团队、AARRR 目标、市场规模测算。先做定位参见 product-marketing，只要点子参见... |
| [marketing-psychology](skills/marketing-psychology/) | 当用户要把心理学用于营销，或要解释买家为何这样行为与估值、某种说服手法是否诚实时使用：认知偏差、心智模型、anchoring、social proof、scarcity、loss aversion、framing。页面应用参见... |
| [offers](skills/offers/) | 当用户要设计或强化 offer 本身，或要弄清为何卖不动、如何诚实地制造紧迫感时使用：value stacking、bonus、guarantee、scarcity、分期付款、upsell。最适合服务、课程、教练与高客单 B2B；自助式... |
| [onboarding](skills/onboarding/) | 当用户要改进引导与激活，或要弄清新用户为何留不住、首次会话应完成什么时使用：first-run experience、aha moment、检查清单、空状态、time to value。注册流程参见 signup，引导邮件参见... |
| [paywalls](skills/paywalls/) | 当用户要创建或改进应用内付费墙与升级时机，或要决定何时、以多强力度让免费用户付费（应在其见到价值之后）时使用：升级屏、upsell modal、feature gate、额度用尽与试用到期页、移动订阅付费墙。公开定价页参见... |
| [popups](skills/popups/) | 当用户要创建或改进 popup、modal、slide-in、sticky bar、banner，或要判断它是否有用、是否扰人、何时展示时使用：exit intent、邮箱收集、滚动与时间触发、公告。弹窗之外的表单与页面参见 cro。... |
| [pricing](skills/pricing/) | 当用户要设定价格与套餐，或要决定收多少、是否涨价、如何迁移老客户时使用：tier、value metric、per-seat 与用量计费、freemium 与试用、支付意愿、定价页。应用内升级屏参见 paywalls，服务/课程/高客单... |
| [product-marketing](skills/product-marketing/) | 当用户要创建或更新产品营销上下文文档（.agents/product-marketing.md），或要确定其中应包含什么、定位与 ICP 是否清晰时使用：产品、ICP、定位、竞品、客户语言、品牌语气。新项目在调用其他营销 Skill... |
| [programmatic-seo](skills/programmatic-seo/) | 当用户要用模板与数据规模化生成 SEO 页面，或要判断某批页面能否排名、是否会显得单薄时使用：location、integration、comparison、directory 与 '[X] for [Y]'... |
| [prospecting](skills/prospecting/) | 当用户要为外联寻找并筛选潜客，或要决定先打谁、优先哪个信号、去哪里找有该痛点的买家时使用：购买信号、数据补全、邮箱验证、账户研究。发序列前先验证邮箱，绝不抓取 LinkedIn：在 Sales Navigator... |
| [public-relations](skills/public-relations/) | 当用户要争取媒体报道，或要决定如何回应记者、某个故事是否具备新闻价值、如何应对公关危机时使用：pitch、新闻稿、媒体名单、HARO、op-ed、播客访谈准备、newsjacking；此处 PR 指 public relations，不是... |
| [referrals](skills/referrals/) | 当用户要做推荐或联盟计划、口碑增长，或要决定奖励什么、付多少、先做哪个循环时使用：refer-a-friend、佣金与结算、partner program、'made with' 徽章、评价征集。发布期传播参见... |
| [reverse-engineer-marketing](skills/reverse-engineer-marketing/) | 当用户想弄清另一家公司如何增长、哪些做法可以借鉴，或要还原竞品在什么时间做了什么时使用：用公开数据、历史存档、招聘信息、评价与其漏斗，按日期记录竞品动作并与自身数据对比，输出可执行打法并路由到对应... |
| [revops](skills/revops/) | 当用户要设计收入运营，或要决定线索何时适合交给销售、销售与市场为何对线索质量判断不一致时使用：生命周期阶段、MQL 与 SQL、lead scoring、routing、交接、pipeline 阶段、CRM 自动化。外联文案参见... |
| [sales-enablement](skills/sales-enablement/) | 当用户要制作销售物料，或要决定给 champion 或销售代表什么、如何回应异议、如何论证价值时使用：deck、one-pager、异议处理、demo 脚本、talk track、battle card、proposal、win-loss... |
| [schema](skills/schema/) | 当用户要添加、修复或校验 schema markup（JSON-LD），或要判断某种类型是否适合某页面、某标记是否被允许时使用：product、review、recipe、FAQ、富结果资格（FAQ 已不再获得 Google... |
| [seo-audit](skills/seo-audit/) | 当用户要审计或诊断 SEO、排查流量下跌、页面不排名，或要确认 canonical、hreflang、redirect 配置是否正确时使用：技术 SEO、索引、Google 算法更新、on-page 与标题、Core Web... |
| [signup](skills/signup/) | 当用户要改进注册、账户创建与试用开通流程，或要决定删减哪些字段与步骤、是否必须绑卡时使用：SSO，以及账号尚未建立前的流失。注册之后参见 onboarding，不创建账号的 lead form 参见 cro。 Use when the... |
| [site-architecture](skills/site-architecture/) | 当用户要规划或重构网站，或要确定需要哪些页面、某个内容该放在哪里时使用：层级、导航、URL 结构、内链、建站工具与迁移；不含 XML sitemap（参见 seo-audit）。结构化数据参见 schema。 Use when the... |
| [sms](skills/sms/) | 当用户要做 SMS、MMS 或 WhatsApp 营销，或要判断短信是否值得、某条消息是否合规时使用：弃购、召回与促销短信，WhatsApp 模板与 24 小时窗口，TCPA 与 A2P 10DLC 合规，SMS 与 email... |
| [social](skills/social/) | 当用户要为 LinkedIn、X、Instagram、TikTok、Facebook 制作自然流量内容，或要决定发什么、优先哪种格式、用哪个账号时使用：post、thread、carousel、短视频脚本、内容日历、从 commit 生成... |
| [video](skills/video/) | 当用户要用 AI 工具或代码制作视频，或要决定采用录屏、AI 数字人、生成式还是模板化方案、如何可重复地量产时使用：产品 demo、AI 生成（Veo、Sora、HeyGen）、Remotion 程序化视频。发布渠道参见... |
<!-- SKILLS:END -->

## Installation

This fork's copy-paste install source is `oldwinter/marketingskills`. [`coreyhaines31/marketingskills`](https://github.com/coreyhaines31/marketingskills) is the upstream attribution, not the command to copy.

### Option 1: CLI Install (Recommended)

Use [npx skills](https://github.com/vercel-labs/skills) to install skills directly:

```bash
# Install all skills
npx skills add oldwinter/marketingskills

# Install specific skills
npx skills add oldwinter/marketingskills --skill cro copywriting

# List available skills
npx skills add oldwinter/marketingskills --list
```

The CLI detects which agents you have installed and asks where to install. For Claude Code it installs into `.claude/skills/`; universal agents share `.agents/skills/`.

> [!TIP]
> If you run the command from **inside** an agent session (e.g., asking Claude Code to install the skills for you), the CLI runs non-interactively and may only install to the universal `.agents/skills/` directory, which Claude Code does not read. Pass the agent explicitly:
>
> ```bash
> npx skills add oldwinter/marketingskills -a claude-code
> ```

### Option 2: Claude Code Plugin

Install via Claude Code's built-in plugin system:

```bash
# Add the marketplace
/plugin marketplace add oldwinter/marketingskills

# Install all marketing skills
/plugin install marketing-skills
```

> **Note:** `/plugin` is only available in an interactive Claude Code CLI session. It is **not** available in Claude Code on the web, GitHub Actions, or other non-interactive/remote environments — in those cases you'll see `/plugin isn't available in this environment`. Use **Option 1 (`npx skills`)** instead, or the equivalent CLI commands:
>
> ```bash
> claude plugin marketplace add oldwinter/marketingskills
> claude plugin install marketing-skills@marketingskills
> ```

### Option 3: OpenAI Codex Plugin

Install via Codex's plugin system:

```bash
# Add the marketplace
codex plugin marketplace add oldwinter/marketingskills

# Then browse and install from inside a Codex session
/plugins
```

Select **marketing-skills** to install all skills. To pick up new releases later, run `codex plugin marketplace upgrade`.

### Option 4: Clone and Copy

Clone the entire repo and copy the skills folder:

```bash
git clone https://github.com/oldwinter/marketingskills.git
cp -r marketingskills/skills/* .agents/skills/
```

### Option 5: Git Submodule

Add as a submodule for easy updates:

```bash
git submodule add https://github.com/oldwinter/marketingskills.git .agents/marketingskills
```

Then reference skills from `.agents/marketingskills/skills/`.

### Option 6: Fork and Customize

1. Fork this repository
2. Customize skills for your specific needs
3. Clone your fork into your projects

### Option 7: SkillKit (Multi-Agent)

Use [SkillKit](https://github.com/rohitg00/skillkit) to install skills across multiple AI agents (Claude Code, Cursor, Copilot, etc.):

```bash
# Install all skills
npx skillkit install oldwinter/marketingskills

# Install specific skills
npx skillkit install oldwinter/marketingskills --skill cro copywriting

# List available skills
npx skillkit install oldwinter/marketingskills --list
```

### Option 8: Claude Web Skill ZIPs

Download the desired `<name>-claude-web.zip` from [Releases](https://github.com/oldwinter/marketingskills/releases/latest), then use **Customize → Skills → + Create skill → Upload a skill** in Claude. Each archive contains one skill. Account permissions and code execution must allow skills.

The web-target archive uses an explicitly reviewed shorter description; its instructions and resources are preserved. The attached web manifest lists any skills whose description still needs review; newly created release notes also summarize omissions. Installing a ZIP does not configure local CLIs, MCP servers, credentials, or related skills. See [release packaging and verification](docs/skill-release-packaging.md) for archive contents, source variants, and unverified client limitations.

### Option 9: Perplexity Computer Skill ZIPs

Download the desired `<name>-perplexity.zip` from [Releases](https://github.com/oldwinter/marketingskills/releases/latest), then in Perplexity Computer use **Plugins → Add custom → Skill → Upload skill**. These archives keep the original skill files with `SKILL.md` at the root, which Perplexity requires; the source and Claude web ZIPs nest the skill in a folder and won't upload there. Installing a ZIP doesn't configure local CLIs, MCP servers, or related skills.

## Upgrading from v1.x to v2.0

v2.0 renames 17 skills and consolidates `page-cro` + `form-cro` into a single `cro` skill. If you installed the v1.x skills, you'll have **stale old-name folders** in your install directory after upgrading — the new skills install alongside the old ones, so you'll see both `skills/page-cro/` and `skills/cro/`, etc. Clean them up:

```bash
# From the directory where you installed the skills (e.g., .agents/skills/ or .claude/skills/)
rm -rf page-cro form-cro \
       ab-test-setup analytics-tracking aso-audit competitor-alternatives \
       email-sequence free-tool-strategy launch-strategy onboarding-cro \
       paid-ads paywall-upgrade-cro popup-cro pricing-strategy \
       product-marketing-context referral-program schema-markup \
       signup-flow-cro social-content
```

Then reinstall the v2.0 skills via your usual method (e.g., `npx skills add oldwinter/marketingskills`).

### Migrate the product marketing context file

In v2.0 the context file moved from `.claude/` to `.agents/` and was renamed from `product-marketing-context.md` to `product-marketing.md`. Move your existing context file:

```bash
mkdir -p .agents
# v2.0 file (or pre-v2.0 file with new name)
mv .claude/product-marketing.md .agents/product-marketing.md 2>/dev/null
# pre-v2.0 file with legacy name
mv .claude/product-marketing-context.md .agents/product-marketing.md 2>/dev/null
```

Skills will still check `.claude/` and the legacy `product-marketing-context.md` filename as fallbacks, so nothing breaks if you don't migrate.

### Full rename map

| Old | New |
|-----|-----|
| `ab-test-setup` | `ab-testing` |
| `analytics-tracking` | `analytics` |
| `aso-audit` | `aso` |
| `competitor-alternatives` | `competitors` |
| `email-sequence` | `emails` |
| `form-cro` | merged into `cro` |
| `free-tool-strategy` | `free-tools` |
| `launch-strategy` | `launch` |
| `onboarding-cro` | `onboarding` |
| `page-cro` | `cro` |
| `paid-ads` | `ads` |
| `paywall-upgrade-cro` | `paywalls` |
| `popup-cro` | `popups` |
| `pricing-strategy` | `pricing` |
| `product-marketing-context` | `product-marketing` |
| `referral-program` | `referrals` |
| `schema-markup` | `schema` |
| `signup-flow-cro` | `signup` |
| `social-content` | `social` |

## Usage

Once installed, just ask your agent to help with marketing tasks:

```
"Help me optimize this landing page for conversions"
→ Uses cro skill

"Write homepage copy for my SaaS"
→ Uses copywriting skill

"Set up GA4 tracking for signups"
→ Uses analytics skill

"Create a 5-email welcome sequence"
→ Uses emails skill
```

You can also invoke skills directly:

```
/cro
/emails
/seo-audit
```

## Skill Categories

### Conversion Optimization
- `cro` - Pages and forms
- `signup` - Registration flows
- `onboarding` - Post-signup activation
- `popups` - Modals and overlays
- `paywalls` - In-app upgrade moments

### Content & Copy
- `copywriting` - Marketing page copy
- `copy-editing` - Edit and polish existing copy
- `cold-email` - B2B cold outreach emails and sequences
- `emails` - Automated email flows
- `social` - Social media content
- `image` - AI image generation, design tools, and optimization

### SEO & Discovery
- `seo-audit` - Technical and on-page SEO
- `ai-seo` - AI search optimization (AEO, GEO, LLMO)
- `link-building` - Earned links and mentions on AI-cited pages
- `programmatic-seo` - Scaled page generation
- `site-architecture` - Page hierarchy, navigation, URL structure
- `competitors` - Comparison and alternative pages
- `schema` - Structured data

### Paid & Distribution
- `ads` - Google, Meta, LinkedIn ad campaigns
- `events` - Webinars, conferences, sponsorships, speaking
- `ad-creative` - Bulk ad creative generation and iteration
- `social` - Social media scheduling and strategy

### Measurement & Testing
- `analytics` - Event tracking setup
- `conversion-tracking` - Pixels, conversion tags, server-side delivery, and tracking audits
- `ab-testing` - Experiment design

### Retention
- `churn-prevention` - Cancel flows, save offers, dunning, payment recovery

### Growth Engineering
- `co-marketing` - Partner identification and joint campaigns
- `free-tools` - Marketing tools and calculators
- `referrals` - Referral and affiliate programs

### Strategy & Monetization
- `marketing-ideas` - 140 SaaS marketing ideas
- `marketing-psychology` - Mental models and psychology
- `launch` - Product launches and announcements
- `pricing` - Pricing, packaging, and monetization
- `reverse-engineer-marketing` - Growth teardowns of any company, with plays to copy

### Sales & RevOps
- `revops` - Lead lifecycle, scoring, routing, pipeline management
- `sales-enablement` - Sales decks, one-pagers, objection docs, demo scripts

## Related Libraries

- [design-skills](https://github.com/zstvns/design-skills) by Zach Stevens: brand, logo, web, collateral, and motion design skills. It reads `.agents/product-marketing.md` for audience, voice, and competitors, and writes `.agents/brand.md` and `.agents/design.md`, which `image`, `ad-creative`, `video`, `social`, and `sales-enablement` read for colors, type, and logo files.

## Contributing

Found a way to improve a skill? Have a new skill to suggest? PRs and issues welcome!

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines on adding or improving skills.

## License

[MIT](LICENSE) - Use these however you want.

[![Marketing Skills. Built by Corey Haines.](https://marketing-skills.com/badge/footer.svg)](https://marketing-skills.com/?utm_source=github&utm_medium=readme&utm_campaign=readme-badges&utm_content=marketingskills_footer)

<br />
<br />
<a href="https://vercel.com/open-source-program">
  <img alt="Vercel OSS Program" src="https://vercel.com/oss/program-badge-2026.svg" />
</a>
