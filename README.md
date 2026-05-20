# nv_sleep (DSX Air Keeper)

[![DSX Air auto renew](https://github.com/ss22219/nv_sleep/actions/workflows/dsx-air-renew.yml/badge.svg)](https://github.com/ss22219/nv_sleep/actions/workflows/dsx-air-renew.yml)

这是一个用于自动对 **NVIDIA Air Simulation (DSX)** 进行续期的自动化工具。通过 GitHub Actions 定时运行 Bash 脚本，调用 NVIDIA Air API 延长仿真环境的 `sleep_at` 时间，确保开发/仿真环境不会因超时而自动休眠。

---

## 🌟 功能特点

- 🔄 **自动续期**：每 6 小时自动运行，将仿真环境的休眠时间（`sleep_at`）向后延长 71 小时。
- ⚙️ **重试机制**：包含健壮的 HTTP 请求重试逻辑（最多 5 次），完美应对网络波动与 NVIDIA API 临时错误（如 `429`、`5xx`）。
- 💬 **多渠道通知**：
  - **GitHub Step Summary**：直接在 GitHub Actions 的运行摘要中展示续期状态、更新后的休眠时间以及当前剩余时间。
  - **Discord Webhook**：支持通过 Discord 机器人发送精美的富文本（Embed）通知（成功与失败均有定制化通知样式）。

---

## 🚀 部署与使用方法

### 1. 导入/创建仓库
本仓库包含了所有需要的文件：
- `dsx_renew.sh`：核心续期 Shell 脚本，调用 NVIDIA Air API 进行 GET 与 PATCH 操作。
- `.github/workflows/dsx-air-renew.yml`：GitHub Actions 定时工作流配置文件。

### 2. 配置 GitHub Secrets
为了确保脚本能够安全地与 NVIDIA Air API 通信并发送通知，您需要在 GitHub 仓库中配置以下 Secrets。

进入您的 GitHub 仓库页面，依次点击：
**Settings** ➡️ **Secrets and variables** ➡️ **Actions** ➡️ **New repository secret**

添加以下 Secrets：

| 键名 (Secret Name) | 是否必填 | 描述与获取方式 |
| :--- | :---: | :--- |
| **`NVIDIA_AIR_API_KEY`** | **必填** | 您的 NVIDIA NGC / NVIDIA Air API 密钥。 |
| **`SIMULATION_ID`** | **必填** | 您需要自动续期的 Simulation ID。例如：`xxx-xxxx-xxxx-xxxx-xxxxxx`。 |
| **`DISCORD_WEBHOOK`** | *可选* | 接收运行状态通知的 Discord Webhook URL。如果不填，工作流仍会正常运行，但不会发送 Discord 消息。 |

### 3. 手动测试运行
配置好 Secrets 后，您可以立即手动测试工作流：
1. 访问仓库的 **Actions** 页面。
2. 在左侧列表中选择 **DSX Air auto renew**。
3. 点击右侧的 **Run workflow** 按钮，触发手动执行。
4. 运行成功后，您将在 **Actions Summary** 或配置的 Discord 频道中看到续期结果！

---

## 📝 续期脚本原理解析

脚本通过以下步骤安全地进行续期：
1. **计算目标休眠时间**：利用 Python 动态获取当前的 UTC 时间并累加 71 小时，格式化为符合 NVIDIA API 规范的 ISO 8601 标准字符串。
2. **获取当前状态 (GET)**：带上 NGC API Key 获取当前 Simulation 的详细信息，验证 Simulation 是否存在及其当前状态。
3. **提交更新 (PATCH)**：将目标休眠时间 `sleep_at` 作为 JSON Payload 发送给 API。
4. **校验更新**：再次检查 API 返回结果，确保修改后的 `sleep_at` 与我们预期的目标时间完全一致，确保成功率 100%。

---

## 🤝 许可证

本项目采用 MIT 许可证。
