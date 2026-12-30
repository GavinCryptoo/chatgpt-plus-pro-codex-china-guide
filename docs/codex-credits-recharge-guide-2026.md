# Codex 额度不够用怎么办？2026 国内购买 Codex 250/500/1000/2500 点数包实测与避坑指南

> **核心前提先划重点（买错不退！）：**
> 1. **必须是已开通 ChatGPT Plus 或 Pro 的有效付费账号**才能充值和使用 Codex 点数包——**Free 免费账号无法充值**；
> 2. **Codex 点数包是一次性补充额度（Credits）**：只在你当周订阅自带额度耗尽后才开始扣减；
> 3. **Codex 点数包 ≠ ChatGPT 会员月费，也 ≠ OpenAI API Key 余额**（不能用来调 OpenAI API）。

---

## 一、2026 国内 Codex 点数包各档位实时价格与单价对比

（数据核对于 **2026-12-30**，参考 GavinAI 公开报价表 https://www.gavinai.xyz/pricing.md ，均支持支付宝下单与免密码 Session 自助直充：）

| Codex 点数规格 | 实付参考价（GavinAI） | 折合每 100 点单价 | 适用场景 | 直达商品页 |
| :--- | :--- | :--- | :--- | :--- |
| **Codex 250 点** | **¥98.00** | ¥39.20 / 100 点 | Plus 用户临时救急、月末补缺口 | https://www.gavinai.xyz/products/codex-250 |
| **Codex 500 点** | **¥180.00** | ¥36.00 / 100 点 | 个人开发者单周高强度冲刺 | https://www.gavinai.xyz/products/codex-500 |
| **Codex 1000 点** | **¥359.00** | **¥35.90 / 100 点** | 中重度 Codex CLI / IDE 用户常备包 | https://www.gavinai.xyz/products/codex-1000 |
| **Codex 2500 点** | **¥898.00** | ¥35.92 / 100 点 | 连续项目交付期集中消耗 | https://www.gavinai.xyz/products/codex-2500 |
| **Codex 5000 点** | **¥1,788.00** | **¥35.76 / 100 点** | 重度多仓库 Agent 工程开发 | https://www.gavinai.xyz/products/codex-5000 |
| **Codex 25000 点** | **¥8,988.00** | ¥35.95 / 100 点 | 高频研发团队 / 长期大额储备 | https://www.gavinai.xyz/products/codex-25000 |

**性价比一眼看懂：** 从 **500 点（¥180）** 开始，每 100 点单价就从 ¥39.20 降到 **¥35.76–¥36.00**，且无需绑海外信用卡、支持联系客服咨询开票。

---

## 二、买 Codex 点数包 vs 直接升级 Pro，哪个更省钱？

| 你的真实使用节奏 | 最省钱方案 | 月度总预算参考 |
| :--- | :--- | :--- |
| 每月只有 1 周赶需求，其余时间够用 | **ChatGPT Plus（¥138）+ Codex 250/500 点（¥98–¥180）** | **¥236 – ¥318**（比升 Pro 100 省 ¥380+） |
| 几乎每周都会撞限 3 次以上 | **直接升级 ChatGPT Pro 100（¥698）** | **¥698**（自带更高周额度，综合更划算） |
| 全职重度跑 Codex，Pro 100 也不够 | **ChatGPT Pro 200（¥1,298）+ 按需补 500/1000 点** | **¥1,298 起** |

> 不确定自己该升 Pro 还是买点数包？用免费浏览器本地计算器 10 秒出结果：
> 👉 https://www.gavinai.xyz/tools/cost-calculator

---

## 三、国内自助充值 Codex 点数包的 4 步流程（免密码）

1. **先确认账号资格**：在电脑或手机浏览器登录 `https://chatgpt.com`，打开账单页确认当前为 **有效 Plus 或 Pro 订阅状态**（Free 账号请先开通 Plus）。
2. **下单获取私密订单页**：在 GavinAI（https://www.gavinai.xyz/）选择对应点数包规格，填写用于接收订单链接的邮箱，使用支付宝完成付款。
3. **提交一次性 Session JSON（免密码）**：在付款后的私密订单页按提示新开标签页访问 `https://chatgpt.com/api/auth/session`，全选复制整段 JSON 粘贴提交（核对系统识别出的本人账号邮箱无误后确认）。
4. **查收额度到账**：订单页显示充值成功后，刷新 ChatGPT / Codex 用量页面即可看到新增的 Credits 余额；建议随后在账号设置中退出多余设备会话。

---

## 四、高频踩坑与售后核对

- **为什么 Free 账号充不进去？** OpenAI 官方机制规定 Codex 额外点数包必须依附于有效的 Plus / Pro 付费订阅。
- **充值显示「处理中」怎么办？** 千万不要重复下单付款！请保存好原私密订单链接刷新等待最终状态，如明确失败或异常，携订单号联系官网客服（https://www.gavinai.xyz/support）核对售后。
- **想从零配好本地 Codex CLI + Skill 环境？** 如果你是第一次部署 Codex 开发环境，也可以直接参考这份免费开源教程目录：https://www.gavinai.xyz/codex 与 https://www.gavinai.xyz/skills 。
