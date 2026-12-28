# ChatGPT 安卓端登录异常与 QQ 邮箱验证码收不到排查清单

> 更新日期：2026-12-28

## 常见现象
- 电脑浏览器打开 `chatgpt.com` 能正常登录、正常收到 QQ 邮箱一次性验证码；
- 安卓手机打开 ChatGPT App 登录时，一直收不到验证码，或提示网络/验证异常。

## 逐步排查方法

1. **优先核对安装包来源**：确认安卓端 ChatGPT 是通过 **Google Play 官方商店**安装，而非第三方聚合站提取的旧包或修改包（非 Play 渠道常触发 Play Integrity 校验失败）。
2. **检查 Google Play Services 状态**：确保设备具备正常工作的 Google 服务框架，并且未在后台被省电策略强杀。
3. **核对 QQ 邮箱拦截箱与收件规则**：部分一次性验证邮件会被归入垃圾箱或延迟投递，同时不要在短时间内连续多次点击「重新发送」导致触发冷却。
4. **保持登录网络环境一致**：尽量避免在登录发码瞬间频繁切换不同国家/地区的代理节点。

更详细的图文排查步骤与常见报错对照见：
- https://www.gavinai.xyz/guides/chatgpt-android-login-code
- 短信验证码与接码风控说明：https://www.gavinai.xyz/guides/sms-verification-safety
