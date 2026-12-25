# 安全策略 / Security Policy

## 支持版本 / Supported Versions

| 版本 / Version | 是否支持 / Supported |
| --- | --- |
| 最新发布版 / Latest release | ✅ |
| 历史版本 / Older releases | ❌ |

> 安全修复只进入最新发布版，请始终升级到最新版本。
> Security fixes land only in the latest release — always upgrade to the latest version.

## 报告安全漏洞 / Reporting a Vulnerability

我们高度重视安全问题。**请勿在公开 Issue 中披露安全漏洞。**

请通过邮件私下报告：

- 📮 aegiscrypto@139.com

请在报告中尽可能包含：

- 受影响的版本号；
- 复现步骤或概念验证（如可行）；
- 你的影响评估。

### 我们的承诺 / Our Commitment

- 收到报告后尽快确认收到；
- 在修复发布前与你保持沟通；
- 修复发布后，经你同意在版本说明中致谢（除非你要求匿名）。

### 负责任的披露 / Responsible Disclosure

- 在修复发布前，请勿公开漏洞细节；
- 我们会在修复后与你协商公开的时间点。

## 范围界定 / Scope

以下情况不属于本策略的漏洞范围：

- 需要已持有密钥或已获得解锁权限才能利用的问题；
- 依赖物理访问、社会工程或已失陷运行环境的问题；
- 第三方组件的已知问题（请直接上报对应上游项目）。

## 安全偏好 / Security Preferences

- 请使用 `cargo test` 与官方发布产物进行验证，不要在生产环境测试漏洞；
- 若你希望确认某类问题是否在范围内，可先发邮件询问，再深入验证。
