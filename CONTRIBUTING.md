# Contributing

这是一个针对 `macrozheng/mall` 的个人接口自动化测试项目。欢迎提 issue 和 PR，尤其是新的缺陷复现、覆盖补充和文档修正。

## 跑测试

前置环境：Git、Java 17、Maven、Python 3.12、Docker Desktop。Windows 使用 PowerShell 5.1 或 7。

```powershell
git clone https://github.com/dotyucun/mall-commerce-api-automation.git
cd mall-commerce-api-automation
Copy-Item .env.example .env
```

在 `.env` 中填写本地专用密码后：

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\scripts\mall-test.ps1 bootstrap
powershell -NoProfile -ExecutionPolicy Bypass -File .\scripts\mall-test.ps1 test
powershell -NoProfile -ExecutionPolicy Bypass -File .\scripts\mall-test.ps1 report
```

`bootstrap` 拉取固定 mall commit、构建服务并初始化测试数据；`test` 排除 slow 用例；`full` 包含 RabbitMQ 慢用例。测试只在隔离的 Compose 环境中串行运行，不要连接生产数据库或共享消息队列。细节见 README「快速开始」。

独立框架自测不需要被测服务：

```powershell
python -m pytest qa -o addopts= -q
```

## 已知缺陷与 xfail

被测系统已确认的缺陷用 `known_issue` marker 标记，对应测试以 `xfail` 运行：当前 35 个回归实例中 22 个 passed、13 个 xfail，13 个 xfail 对应 8 类已确认缺陷，每类在 issues 里有一条带复现步骤的记录。

- 新增缺陷复现：先开 issue 写清被测版本、复现步骤、期望与实际结果，再加带 `known_issue` marker 的 xfail 用例并在用例中引用 issue 编号。
- 不要为了让 CI 变绿而弱化断言或把正常用例改成 xfail。xfail 只用于已确认的被测系统缺陷。
- 上游修复后，对应 xfail 用例会变成 XPASS，请同步移除 marker 并关闭 issue。

## Issue 约定

- 缺陷报告请包含：被测 mall commit、复现步骤、期望结果、实际结果，必要时附数据库或库存状态证据。
- 提交前先搜现有 issues，避免与 8 个已知缺陷重复。

## PR 约定

- 一个 PR 只做一件事，说明改了什么、为什么、如何验证。
- 新增用例需清理自己创建的测试数据，并保证可重复运行。
- CI 会跑 Ruff、框架自测、收集检查和非 slow 回归；PR 合并前请确保 CI 通过。
