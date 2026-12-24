# OCI ARM Instance Auto-Resize · OCI ARM 实例自动扩容

Automatically retry resizing an **existing** Oracle Cloud `VM.Standard.A1.Flex` (ARM) instance's OCPU and memory until host capacity is available — runs 24/7 on GitHub Actions, no new instance, boot volume untouched.

在 OCI 宿主容量不足时，自动循环重试为**已有的** `VM.Standard.A1.Flex`（ARM）实例扩容 OCPU 与内存——可在 GitHub Actions 上 24 小时挂机运行，不新建实例，不改动引导卷。

## 📖 Documentation · 文档

| Language · 语言 | Document · 文档 |
|-----------------|-----------------|
| 🇺🇸 English | **[RESIZE.en.md](RESIZE.en.md)** |
| 🇨🇳 简体中文 | **[RESIZE.md](RESIZE.md)** |

## ✨ Highlights · 亮点

- Retries `update_instance` on `Out of host capacity`, then verifies the Work Request and the instance's actual shape to avoid false success.  
  遇到 `Out of host capacity` 自动重试，并校验 Work Request 与实例实际规格，避免“假成功”。
- Failed attempts never touch the running instance; OCI reboots it once only when the resize applies.  
  重试失败不影响运行中的实例；仅在扩容真正生效时由 OCI 自动重启一次。
- Stops immediately on `LimitExceeded`, auth, or OCID errors.  
  遇到 `LimitExceeded`、鉴权或 OCID 错误时立即停止。
- GitHub Actions relays a new job every ~330 minutes and disables itself after success.  
  GitHub Actions 约每 330 分钟自动接力，成功后自动停用工作流。

## 🚀 Quick Start · 快速开始

1. Fork this repository (keep it public). · Fork 本仓库（保持 Public）。
2. Add Secrets `OCI_USER`, `OCI_FINGERPRINT`, `OCI_TENANCY`, `OCI_REGION`, `OCI_PRIVATE_KEY` (and optionally `OCI_INSTANCE_ID`). · 添加上述 Secrets（`OCI_INSTANCE_ID` 可选，推荐）。
3. Adjust `TARGET_OCPUS` / `TARGET_MEMORY_IN_GBS` in `oci_resize.py` if needed. · 按需修改 `oci_resize.py` 顶部的目标配置。
4. **Actions → OCI ARM Resize → Run workflow.** · 在 **Actions** 中运行 **OCI ARM Resize**。

See the full guide for details. · 详细步骤请见完整文档：[English](RESIZE.en.md) · [简体中文](RESIZE.md)

## ⚠️ Cost Notice · 费用提醒

Since June 15, 2026 the Always Free Ampere A1 allowance is **2 OCPUs / 12 GB** per tenancy. The default target (**4 OCPUs / 24 GB**) exceeds it: free accounts will likely hit `LimitExceeded`, and PAYG accounts may be billed for the extra resources.

自 2026 年 6 月 15 日起，Always Free Ampere A1 额度为每个租户 **2 OCPU / 12 GB**。默认目标（**4 OCPU / 24 GB**）超出该额度：免费账户大概率报 `LimitExceeded`，PAYG 账户超出部分可能计费。

## 📁 Files · 文件

| File · 文件 | Description · 说明 |
|-------------|--------------------|
| [`oci_resize.py`](oci_resize.py) | Resize script · 扩容脚本 |
| [`.github/workflows/oci_resize.yml`](.github/workflows/oci_resize.yml) | GitHub Actions relay workflow · 接力工作流 |
| [`RESIZE.en.md`](RESIZE.en.md) | Full guide (English) · 英文完整文档 |
| [`RESIZE.md`](RESIZE.md) | Full guide (Chinese) · 中文完整文档 |

## 🙏 Acknowledgements · 致谢

The GitHub Actions relay and auto-disable design is based on [WendyChen330/oci-arm-retry](https://github.com/WendyChen330/oci-arm-retry).  
GitHub Actions 接力与自动停用机制参考自 [WendyChen330/oci-arm-retry](https://github.com/WendyChen330/oci-arm-retry)。
