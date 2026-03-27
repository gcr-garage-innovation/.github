# 🔒 安全策略 / Security Policy

## 支持的版本 / Supported Versions

本组织中所有**未归档**的仓库均接受安全报告。
All **non-archived** repositories in this organization accept security reports.

## 报告安全漏洞 / Reporting a Vulnerability

如果你发现了安全漏洞，请**不要**在公开 Issue 中报告。
If you discover a security vulnerability, please **do NOT** report it in a public issue.

### 报告方式 / How to Report

1. **优先方式 / Preferred:** 通过 [GitHub Security Advisories](https://github.com/gcr-garage-innovation/.github/security/advisories/new) 私密报告
   Report privately via [GitHub Security Advisories](https://github.com/gcr-garage-innovation/.github/security/advisories/new)

2. **备选方式 / Alternative:** 联系组织管理员 / Contact organization administrators
   - 在 [Discussions](https://github.com/gcr-garage-innovation/innovation-playbook/discussions) 中私信管理员
   - Send a private message to admins in [Discussions](https://github.com/gcr-garage-innovation/innovation-playbook/discussions)

### 我们的承诺 / Our Commitment

- ⏱️ **48 小时内**确认收到报告 / Acknowledge report within **48 hours**
- 🔍 **7 天内**完成初步评估 / Complete initial assessment within **7 days**
- 🛡️ 在修复发布前不会公开披露 / No public disclosure before a fix is released
- 🙏 感谢负责任的安全披露 / We appreciate responsible disclosure

## 安全最佳实践 / Security Best Practices

所有创新项目应遵循以下基本安全准则：
All innovation projects should follow these basic security guidelines:

- ❌ **不要**在代码中硬编码密钥、密码或 Token / **Never** hardcode secrets, passwords, or tokens
- ❌ **不要**使用真实客户或生产数据 / **Never** use real customer or production data
- ✅ 使用 `.gitignore` 排除 `.env` 等敏感文件 / Use `.gitignore` to exclude `.env` and sensitive files
- ✅ 使用环境变量管理配置 / Use environment variables for configuration
- ✅ 定期检查依赖项安全更新 / Regularly check dependencies for security updates
