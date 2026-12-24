# OCI ARM 实例自动扩容（Resize）

🌐 [English](RESIZE.en.md) | **简体中文**

本工具用于在 Oracle Cloud Infrastructure（OCI）宿主容量不足时，自动循环重试为**已有的** `VM.Standard.A1.Flex`（ARM）实例调整 OCPU 与内存规格。支持通过 GitHub Actions 24 小时接力挂机运行，也支持本地运行；不会创建新实例，也不会修改引导卷（Boot Volume）。

---

## 功能特性

- **自动重试 `update_instance`**：按固定间隔向 OCI 提交 `shape_config` 变更请求，遇到 `Out of host capacity` 时自动等待重试。
- **异步任务与规格双校验**：请求受理后自动轮询 `opc-work-request-id` 对应的 Work Request 状态，并二次查询实例配置，确认 OCPU 与内存已达到目标值才视为成功，避免后台容量不足回滚造成的“假成功”。
- **重试期间不影响业务**：容量不足时 OCI 会在调度阶段直接拒绝，运行中的实例不会重启或断网；仅在扩容真正生效的那一次，OCI 会自动重启实例一次以应用新规格。
- **致命错误自动停止**：遇到额度超限（`LimitExceeded`）、鉴权失败或实例不存在等不可重试错误时，立即输出错误日志并以退出码 `1` 退出，避免无效死循环。
- **GitHub Actions 24 小时无缝接力**：单个 Job 运行约 330 分钟（退出码 `124`）后自动触发下一个 Job；扩容成功（退出码 `0`）后自动停用工作流。
- **灵活定位目标实例**：支持通过 `OCI_INSTANCE_ID` 精确指定实例，也支持按实例名称或自动匹配根区间唯一 A1 实例。

---

## 工作原理

```mermaid
flowchart TD
    A["启动脚本并读取目标实例"] --> B{"实例规格已达目标？"}
    B -- "是" --> C["退出 0（成功 / 停用工作流）"]
    B -- "否" --> D["提交 update_instance 扩容请求"]
    D -- "容量不足 / 临时错误" --> E["等待 RETRY_INTERVAL 秒后重试"]
    E --> B
    D -- "配额 / 权限 / 参数错误" --> F["退出 1（停止接力并报错）"]
    D -- "请求已受理" --> G["轮询 Work Request 状态"]
    G -- "任务失败（容量不足等）" --> E
    G -- "任务失败（配额 / 权限错误）" --> F
    G -- "任务完成" --> H["等待实例稳定并二次校验规格"]
    H -- "已达目标规格" --> C
    H -- "仍未生效" --> E
```

### 退出码约定（供 GitHub Actions 调度）

| 退出码 | 含义 | GitHub Actions 后续动作 |
|--------|------|-------------------------|
| `0` | 扩容成功，或实例已达到目标配置 | 自动停用 `OCI ARM Resize` 工作流 |
| `1` | 配置错误、权限不足或额度超限（如 `LimitExceeded`） | 停止接力并标红报错，需排查日志后手动重启 |
| `124` | 单次运行达到时间上限（约 330 分钟，由 `timeout` 产生） | 自动触发下一个 Job 无缝接力 |

---

## 前提条件

- 已有一台位于租户主区域（Home Region）的 `VM.Standard.A1.Flex` 实例。
- 已生成一对 OCI API 密钥（`.pem` 私钥及对应的配置片段）。
- 运行环境二选一：
  - **GitHub Actions**：一个 **Public** 仓库（公开仓库享有无限制免费 Actions 运行时长）。
  - **本地运行**：Python 3 环境并安装 `oci` SDK（`pip install oci`）。

---

## ⚠️ 费用与额度

> 自 **2026 年 6 月 15 日**起，Oracle 官方 Always Free 的 Ampere A1 免费总额度已从 4 OCPU / 24 GB 下调为 **2 OCPU / 12 GB**。  
> 官方文档：https://docs.oracle.com/en-us/iaas/Content/FreeTier/freetier_topic-Always_Free_Resources.htm

- **默认目标超出当前免费额度**：`oci_resize.py` 默认目标配置为 **4 OCPU / 24 GB**。
- **免费账户（Always Free）**：在未升级的情况下尝试扩至 4 OCPU / 24 GB，大概率会返回 `LimitExceeded`，脚本会识别该错误并自动停止。
- **按量付费账户（PAYG）**：超出免费额度的资源可能会产生费用。按 Ampere A1 约 0.01 美元/OCPU·小时、0.0015 美元/GB·小时估算，多出的 2 OCPU + 12 GB 全月（730 小时）约 **28 美元/月**（实际单价与账单政策以 Oracle 官方为准）。
- **使用前建议**：
  1. 在 OCI 控制台搜索 **Limits, Quotas and Usage**，核对所在区域的 `VM.Standard.A1.Flex` 可用配额。
  2. 在 **Billing & Cost Management → Budgets** 设置低额预算提醒，防止意外扣费。
  3. 如需保持在免费额度内（例如从 1 OCPU / 6 GB 扩至 2 OCPU / 12 GB），请将 `oci_resize.py` 顶部的 `TARGET_OCPUS` 改为 `2`、`TARGET_MEMORY_IN_GBS` 改为 `12`。

---

## 配置项

以下常量位于 `oci_resize.py` 顶部，可按需修改后提交：

| 配置项 | 默认值 | 说明 |
|--------|--------|------|
| `INSTANCE_ID` | `""` | 目标实例 OCID；优先级低于环境变量 / Secret `OCI_INSTANCE_ID` |
| `INSTANCE_NAME` | `"arm-server"` | 未指定 OCID 时，在根区间按此名称查找实例 |
| `TARGET_OCPUS` | `4` | 目标 OCPU 数量 |
| `TARGET_MEMORY_IN_GBS` | `24` | 目标内存大小（GB） |
| `RETRY_INTERVAL` | `90` | 每次扩容重试的间隔（秒） |
| `WORK_REQUEST_TIMEOUT` | `1800` | 等待单个异步 Work Request 或实例状态稳定的超时时间（秒） |
| `POLL_INTERVAL` | `15` | 轮询 Work Request 与实例状态的间隔（秒） |

**实例定位优先级**：

1. 环境变量 / GitHub Secret `OCI_INSTANCE_ID`
2. 脚本顶部 `INSTANCE_ID`
3. 在根区间（Tenancy）按 `INSTANCE_NAME` 查找唯一匹配的 `VM.Standard.A1.Flex` 实例
4. 若名称未命中，但根区间仅存在一台未终止的 `VM.Standard.A1.Flex` 实例，则自动选中该实例

> **注意**：如果实例位于子区间（Sub-compartment），或账号下存在多台 `VM.Standard.A1.Flex` 实例，则必须通过 `OCI_INSTANCE_ID` 或 `INSTANCE_ID` 显式指定 OCID。

---

## GitHub Secrets

在仓库的 **Settings → Secrets and variables → Actions → New repository secret** 中配置以下凭据（本工具**不需要** `OCI_SSH_PUBLIC_KEY`）：

| Secret 名称 | 是否必填 | 填写内容 | 获取位置 |
|-------------|----------|----------|----------|
| `OCI_USER` | 必填 | `ocid1.user.oc1..xxxxxx` | 生成 API 密钥时给出的配置片段中的 `user` |
| `OCI_FINGERPRINT` | 必填 | `xx:xx:xx:xx:xx` | 配置片段中的 `fingerprint` |
| `OCI_TENANCY` | 必填 | `ocid1.tenancy.oc1..xxxxxx` | OCI 控制台右上角 Profile → Tenancy → OCID |
| `OCI_REGION` | 必填 | 例如 `ap-singapore-1` | 租户主区域（Home Region）标识符 |
| `OCI_PRIVATE_KEY` | 必填 | `.pem` 私钥文件完整内容 | 下载的 API 私钥全文（含 `-----BEGIN/END PRIVATE KEY-----`） |
| `OCI_INSTANCE_ID` | 可选（推荐） | `ocid1.instance.oc1..xxxxxx` | OCI 控制台 **Compute → Instances** → 实例详情页点击 OCID 旁的 Copy |

---

## 使用方式

### 获取 OCI API 密钥

1. 登录 OCI 控制台，点击右上角 **Profile** 头像 → **User settings**（或 **My profile**）。
2. 进入 **Tokens and keys** → **Add API key**。
3. 选择 **Generate API key pair**，点击下载私钥（`.pem` 文件）。
4. 点击 **Add**，复制页面展示的配置片段（包含 `user`、`fingerprint`、`tenancy`、`region`），妥善保存备用。

### GitHub Actions（推荐）

1. **获取仓库代码**：Fork 本仓库，或将 `oci_resize.py` 与 `.github/workflows/oci_resize.yml` 复制到自己的 **Public** 仓库。
2. **配置 Secrets**：按上方 [GitHub Secrets](#github-secrets) 表格填入必填的 5 项凭据，建议一并配置 `OCI_INSTANCE_ID`。
3. **调整目标规格（可选）**：编辑 `oci_resize.py` 顶部的 `TARGET_OCPUS`、`TARGET_MEMORY_IN_GBS` 等参数并提交。
4. **启动工作流**：
   - 打开仓库 **Actions** 页签（新 Fork 的仓库需先点击 **I understand my workflows, go ahead and enable them**）。
   - 在左侧选择 **OCI ARM Resize**，点击右侧 **Run workflow** 启动。
5. **验证结果**：工作流自动停用并提示成功后，SSH 登录实例执行 `nproc` 和 `free -h` 确认新规格已生效。

### 与抢机工作流同仓库使用

- GitHub Secrets 按仓库维度共享。若仓库已为 `oci_retry.yml` 配置过 `OCI_USER`、`OCI_FINGERPRINT`、`OCI_TENANCY`、`OCI_REGION`、`OCI_PRIVATE_KEY` 这 5 个 Secret，则无需重复添加；原有的 `OCI_SSH_PUBLIC_KEY` 本工具不使用，保留即可。
- 在网页端新增工作流文件的方法：进入仓库首页 → **Add file → Create new file**，在文件名输入框填写 `.github/workflows/oci_resize.yml`，粘贴工作流内容并提交到默认分支（如 `main`）；再用 **Add file → Upload files** 上传 `oci_resize.py`。
- **避免并发限流**：运行扩容前，建议在 **Actions** 页签中分别打开 **OCI ARM Retry** 和 **OCI Micro Retry**，点击右上角 **⋯ → Disable workflow** 停用旧工作流，防止同一 OCI 账号高频并发请求触发 `429 TooManyRequests`。

### 本地运行

1. 安装依赖：
   ```bash
   pip install oci
   ```
2. 创建 `~/.oci/config`（无需 `ssh_public_key_file`）：
   ```ini
   [DEFAULT]
   user=ocid1.user.oc1..xxxxxx
   fingerprint=xx:xx:xx:xx:xx
   tenancy=ocid1.tenancy.oc1..xxxxxx
   region=ap-singapore-1
   key_file=/path/to/oci_api_key.pem
   ```
3. 启动脚本：
   ```bash
   OCI_INSTANCE_ID="ocid1.instance.oc1..xxxx" python3 oci_resize.py
   ```

---

## 日志说明

| 日志前缀 | 含义 | 是否需要处理 |
|----------|------|--------------|
| `❌ 容量不足 (Out of host capacity)` | 目标可用区暂无多余 ARM 宿主容量，脚本将继续定时重试 | 无需处理 |
| `⏳ Work Request 状态：...` | 扩容请求已受理，正在等待 OCI 后台执行 | 无需处理 |
| `⚠️ 请求被限流` / `⚠️ 网络超时` | 临时限流或网络抖动，脚本将自动退避重试 | 无需处理 |
| `🛑 ...` | 出现鉴权失败、OCID 错误或配额超限（如 `LimitExceeded`），脚本与接力已停止 | **需要处理**，排查日志修正配置后重新运行 |
| `✅ 扩容成功！` | 实例规格已确认生效，工作流将自动停用 | 无需处理，可 SSH 验证结果 |

---

## 扩容完成后：清理凭据（可选，推荐）

确认工作流已自动停用，且通过 SSH 执行 `nproc`、`free -h` 验证扩容生效后，建议按最小权限原则清理不再使用的凭据：

1. **删除 OCI API 密钥（最彻底）**：登录 OCI 控制台 → 右上角头像 → **User settings / My profile → Tokens and keys → API keys** → 找到对应指纹（与 `OCI_FINGERPRINT` 一致）的一行 → **⋯ → Delete**。删除后，外部保存的私钥即刻失效；日后需要时可随时重新生成。
2. **清理 GitHub 端配置**：
   - 在仓库 **Settings → Secrets and variables → Actions** 中逐个删除已配置的 Secret；
   - 如需删除历史日志，可在 **Actions** 中逐条点 **⋯ → Delete workflow run**；
   - 若整个仓库不再使用，可在 **Settings → General → Danger Zone → Delete this repository** 一并删除仓库、Secrets 与运行记录。
3. **清理本地凭据**：若曾在本地运行，可删除不再使用的 `~/.oci/config` 与 API 私钥 `.pem` 文件。

> **请勿删除以下正在使用的资源**：
> - 实例所在网络的 **VCN、子网（Subnet）、Internet Gateway 与安全列表**（删除会导致实例断网或无法删除）；
> - 用于登录服务器的 **SSH 私钥（`.key` / `.pem`）**（删除后将无法 SSH 登录）；
> - **实例本身**。

---

## 常见问题

### 重试过程会中断或重启正在运行的服务器吗？
不会。因容量不足失败时，OCI 会在调度阶段直接拒绝请求，实例保持原样运行。仅当抢到容量且变更真正生效时，OCI 会对处于 `RUNNING` 状态的实例执行一次重启以加载新的 CPU 与内存配置。

### 实例位于子区间，或者账号下有多台 ARM 实例怎么办？
按名称自动查找仅检索根区间（Tenancy）。上述情况请将目标实例的 OCID 填入 GitHub Secret `OCI_INSTANCE_ID`（或脚本顶部的 `INSTANCE_ID`）。

### 日志报 `LimitExceeded` 并停止运行怎么办？
表示目标规格超出了当前账号在该区域的 `VM.Standard.A1.Flex` 配额上限。请前往 OCI 控制台 **Limits, Quotas and Usage** 查看实际额度，或将 `TARGET_OCPUS` / `TARGET_MEMORY_IN_GBS` 调整至额度范围内后重新运行。

### 为什么 Work Request 显示成功后脚本仍继续重试？
在个别情况下，异步任务结束但实例规格仍回滚为原值。本脚本在 Work Request 完成后会再次查询实例的 `shape_config`，只有当 OCPU 与内存确实达到目标值时才会判定成功并停用工作流，防止误报。

### 需要更多磁盘空间，可以不扩引导卷而是外挂块存储吗？
可以。OCI Always Free 提供的 **200 GB** 免费存储额度为**所有引导卷 + 所有块存储合计**（需扣除已有引导卷占用的容量）。操作步骤如下：

1. **创建块存储**：OCI 控制台 → **Storage → Block Storage → Block Volumes → Create Block Volume**，**Availability Domain 必须与目标实例一致**，设置所需容量。
2. **挂载到实例**：打开目标实例详情页 → **Storage / Attached block volumes → Attach block volume**，选择刚创建的块存储，Attachment type 选择 **`Paravirtualized`**（免配置 iSCSI）。
3. **在系统内格式化并配置自动挂载**：
   ```bash
   # 1. 查看新挂上的磁盘设备名（例如 /dev/sdb，切勿选错成系统盘 sda）
   lsblk

   # 2. 仅首次使用空盘时格式化为 ext4（已有数据的盘千万不要执行！）
   sudo mkfs.ext4 /dev/sdb

   # 3. 创建挂载目录并挂载
   sudo mkdir -p /mnt/data
   sudo mount /dev/sdb /mnt/data

   # 4. 查看磁盘 UUID，并写入 /etc/fstab 实现开机自动挂载
   sudo blkid /dev/sdb
   # 编辑 /etc/fstab，在末尾追加一行（把 <UUID> 替换为上一步查到的值，务必保留 nofail）：
   # UUID=<UUID>  /mnt/data  ext4  defaults,nofail,_netdev  0  2

   # 5. 测试 fstab 配置是否正确（无报错即成功）
   sudo mount -a
   df -h /mnt/data
   ```
   > 务必保留 `nofail` 参数，避免日后卸载数据盘时导致系统无法正常启动。

---

## 致谢

GitHub Actions 定时接力与成功后自动停用机制参考自 [WendyChen330/oci-arm-retry](https://github.com/WendyChen330/oci-arm-retry)。
