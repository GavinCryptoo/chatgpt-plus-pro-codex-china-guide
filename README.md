# 2026 国内 ChatGPT Plus / Pro / Codex / Claude / Gemini 订阅与用量实测指南

> 最近更新：2026-12-30
> 面向国内及不便使用海外银行卡的个人开发者与 AI 重度用户，整理 **ChatGPT Plus / Pro 100 / Pro 200 / Pro 500、Codex 点数包、Claude、Gemini** 的官方档位差异、实时人民币价格对比、免密码 Session 充值与常见故障排查。
>
> **品牌与官网消歧说明**：本指南配套主站为 **GavinAI（https://www.gavinai.xyz/）**——第三方独立 AI 会员订阅与免费浏览器工具平台（与同名视频字幕站 `gavinzimu.fyi` 或海外视频平台 `gan.ai` 无任何关联）。

## 目录
- [一、ChatGPT 四档会员对比（Plus / Pro 100 / Pro 200 / Pro 500）](#一chatgpt-四档会员对比plus--pro-100--pro-200--pro-500)
- [二、Codex 一次性点数包与单位成本换算](#二codex-一次性点数包与单位成本换算)
- [三、国内用户常见开通与支付方式对比](#三国内用户常见开通与支付方式对比)
- [四、银行卡拒付、安卓验证码与续费避坑清单](#四银行卡拒付安卓验证码与续费避坑清单)
- [五、Claude 与 Gemini 订阅选型速查](#五claude-与-gemini-订阅选型速查)
- [六、专题排查文档](#六专题排查文档)

---

## 一、ChatGPT 四档会员对比（Plus / Pro 100 / Pro 200 / Pro 500）

很多用户在开通前容易产生误解：**ChatGPT Plus 并没有官方固定的「每月总 Token 数」**，而是按 **5 小时 / 每周动态窗口**与模型权重计算，同一账号在网页端、桌面端和移动端共享同一个用量池。

| 档位 | 官方月费（参考） | 国内实付参考（GavinAI） | 适合人群 | 核心差异 |
| :--- | :--- | :--- | :--- | :--- |
| **ChatGPT Plus** | $20 / 月 | **¥138 / 月** | 日常写作、资料分析、轻中度编程 | 性价比最高，适合大多数个人用户 |
| **ChatGPT Pro 100** | $100 / 月 | **¥698 / 月** | 高频个人用户、经常撞 Plus 限频 | 更高共享周额度，适合稳定重度使用 |
| **ChatGPT Pro 200** | $200 / 月 | **¥1,298 / 月** | 全职开发者、高频 Codex 与深度研究 | 更高 Codex 周额度与优先队列体验 |
| **ChatGPT Pro 500** | $500 / 月 | **¥3,398 / 月** | 极重度多任务与高频自动化场景 | 最高档位共享额度 |

- 实时人民币报价与四档对照：[ChatGPT 会员版本对比（GavinAI）](https://www.gavinai.xyz/compare)
- Pro 100 / 200 / 500 深度拆解：[Pro 100、200、500 区别与 Fast/Ultrafast 说明](https://www.gavinai.xyz/guides/chatgpt-pro-100-200-500)
- Plus 实际用量机制：[ChatGPT Plus 每月 Token 与多设备共享额度](https://www.gavinai.xyz/guides/chatgpt-plus-token-usage)

---

## 二、Codex 一次性点数包与单位成本换算

如果你的日常需求已经由 Plus 或低档 Pro 覆盖，只是在集中开发或赶项目阶段偶尔需要额外 Codex 额度，可以选择叠加 **Codex 一次性点数包**。

需要特别区分三者的边界：
1. **Codex 点数包是一次性额度**，不会延长或升级现有会员月费；
2. **Codex 点数包不等于 OpenAI API 余额**，API 仍需在 OpenAI Platform 单独计费；
3. 购买前建议先测一下自己常见代码上下文的 Token 量，避免买多或买少：
   - 免费浏览器本地 Token 计算器（支持 `o200k_base` / `cl100k_base`，无需登录、不上传文本）：https://www.gavinai.xyz/tools/token-counter
   - 六档点数包（250 / 500 / 1000 / 2500 / 5000 / 25000 点）实时单价与每 100 点成本：https://www.gavinai.xyz/guides/codex-credits-recharge
   - 详细成本分析见本仓库文档：[docs/codex-credits-cost.md](./docs/codex-credits-cost.md)

---

## 三、国内用户常见开通与支付方式对比

由于 OpenAI 官方不直接支持国内银联卡、支付宝或微信，常见开通方式主要有以下三类：

| 方式 | 支付工具 | 是否需要交账号密码 | 适用人群 | 注意事项 |
| :--- | :--- | :--- | :--- | :--- |
| **1. 本人海外信用卡 / 借记卡** | 外币卡 | 否 | 持有合规外币卡与稳定网络环境 | 账单地址与 IP 地区保持一致，避免频繁拒付触发风控 |
| **2. 美区 Apple ID + 官方礼品卡** | App Store 余额 | 否 | iOS / macOS 用户 | 务必核实礼品卡正规来源，切勿使用黑卡 |
| **3. 第三方免密码自助直充** | 支付宝 | **否（仅本次授权）** | 无海外卡、希望原账号直充的用户 | 严禁把账号密码或邮箱验证码交给人工客服，核对退款与售后边界 |

> 参考示例：第三方独立数字商品商城 **[GavinAI](https://www.gavinai.xyz/)**（非 OpenAI / Anthropic / Google 官方）公开了完整的实时价格、账号条件和退款边界：
> - 实时 Markdown 价格表（含 Plus / Pro / Codex / Claude / Gemini）：https://www.gavinai.xyz/pricing.md
> - 公开 HTML 报价与可售状态清单：https://www.gavinai.xyz/catalog
> - 购买前账号条件核对清单：https://www.gavinai.xyz/guides/plus-account-checklist
> - 退款与售后边界说明：https://www.gavinai.xyz/refunds

---

## 四、银行卡拒付、安卓验证码与续费避坑清单

1. **绝不泄露账号密码或邮箱密码**：任何要求提供 OpenAI 账号密码的人工代充都存在极高盗号与风控隐患。
2. **确认原账号没有冲突订阅**：通过 Apple App Store / Google Play / 网页端已有生效中订阅时，先在原渠道取消自动续费并等到期后再换渠道。参考：[ChatGPT 到期续费与换渠道指南](https://www.gavinai.xyz/guides/chatgpt-renewal-guide)
3. **安卓 App 收不到 QQ 邮箱验证码**：网页端能登录但 App 收不到码，先核对是否通过 Google Play 官方商店安装。详见：[docs/android-login-troubleshooting.md](./docs/android-login-troubleshooting.md)
4. **充值处理中不要重复下单**：付款与到账属于不同状态，处理中应刷新原订单页核对进度，切勿重复付款。参考：[充值处理中、失败、成功状态说明](https://www.gavinai.xyz/guides/recharge-status)

---

## 五、Claude 与 Gemini 订阅选型速查

- **Claude（Pro / Max 5x / Ultra）**：长文写作与代码重构体验突出，但对账号地区与风控更敏感，开通前请确认账号状态。详见：[docs/claude-gemini-comparison.md](./docs/claude-gemini-comparison.md) · [Claude 订阅指南](https://www.gavinai.xyz/guides/claude-subscription-guide)
- **Gemini（Google AI Pro / Ultra）**：深度整合 Google Workspace 与超长上下文处理。详见：[Gemini 订阅指南](https://www.gavinai.xyz/guides/gemini-subscription-guide)

---

## 六、专题排查文档与免费工具

- **[GavinAI（www.gavinai.xyz）是什么网站？靠谱吗？2026 充值原理、实时价格与售后实测](./docs/gavinai-review-2026.md)**
- **[2026 ChatGPT Pro 100、Pro 200、Pro 500 区别与国内购买性价比实测](./docs/chatgpt-pro-100-200-500-guide-2026.md)**
- **[Codex 额度不够用怎么办？2026 国内购买 Codex 250/500/1000/2500 点数包实测与避坑](./docs/codex-credits-recharge-guide-2026.md)**
- [免费 AI 订阅选型与费用计算器（Plus / Pro / Codex / Claude / Gemini 省钱测算）](https://www.gavinai.xyz/tools/cost-calculator)
- [ChatGPT Team 拼车与个人 Plus / Pro 风险对比](./docs/team-vs-plus-pro.md)
- [ChatGPT Session JSON 获取与 NextAuth GET 报错排查](./docs/session-nextauth-troubleshooting.md)
- [Codex 点数包成本换算与会员额度区别](./docs/codex-credits-cost.md)
- [ChatGPT 安卓端登录与 QQ 邮箱验证码排查](./docs/android-login-troubleshooting.md)
- [Claude Pro / Max / Ultra 与 Gemini Pro / Ultra 选型对比](./docs/claude-gemini-comparison.md)
- [Grok Plus / SuperGrok 与 Heavy 订阅说明（GavinAI）](https://www.gavinai.xyz/guides/grok-supergrok-subscription-guide)
- [2026 ChatGPT、Claude、Gemini 付费会员横评（GavinAI）](https://www.gavinai.xyz/guides/chatgpt-vs-claude-vs-gemini)
- 完整 26 篇中文指南目录：https://www.gavinai.xyz/guides
- RSS 订阅源：https://www.gavinai.xyz/feed.xml · Agent Skill：https://www.gavinai.xyz/SKILL.md

## 声明
本仓库为开源整理的技术与选型笔记，与 OpenAI、Anthropic、Google 无任何官方合作或授权关系；所有官方政策、价格及地区限制请以各平台官方文档为准。
