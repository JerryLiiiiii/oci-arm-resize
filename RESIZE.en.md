# OCI ARM Instance Auto-Resize

🌐 **English** | [简体中文](RESIZE.md)

This tool automatically retries resizing OCPU and memory on an **existing** Oracle Cloud Infrastructure (OCI) `VM.Standard.A1.Flex` (ARM) instance whenever host capacity is unavailable. It supports 24/7 GitHub Actions relay runs as well as local execution, without launching a new instance or modifying the boot volume.

---

## Features

- **Automatic `update_instance` retries**: Submits `shape_config` updates on a fixed interval and retries whenever OCI responds with `Out of host capacity`.
- **Work Request polling and spec verification**: Tracks the asynchronous `opc-work-request-id` work request and queries the instance again afterwards, confirming that both OCPU and memory actually match the target before declaring success (preventing false positives if a backend rollback occurs).
- **Non-disruptive retries**: When capacity is unavailable, OCI rejects the request during placement without rebooting or interrupting a running instance. OCI only performs a single reboot once capacity is found and the new shape actually applies.
- **Fail-fast on fatal errors**: Stops immediately with exit code `1` on non-retryable errors such as `LimitExceeded`, authentication errors, or missing instances instead of looping endlessly.
- **24/7 GitHub Actions relay**: Each job runs for ~330 minutes (exit code `124`) and seamlessly triggers the next job; once the resize succeeds (exit code `0`), the workflow automatically disables itself.
- **Flexible instance lookup**: Supports targeting an instance explicitly via `OCI_INSTANCE_ID`, or automatically locating it by display name or as the sole A1 instance in the root compartment.

---

## How It Works

```mermaid
flowchart TD
    A["Start script and fetch target instance"] --> B{"Already at target spec?"}
    B -- "Yes" --> C["Exit 0 (success / disable workflow)"]
    B -- "No" --> D["Submit update_instance resize request"]
    D -- "Out of capacity / transient error" --> E["Sleep RETRY_INTERVAL seconds and retry"]
    E --> B
    D -- "Quota / auth / parameter error" --> F["Exit 1 (stop relay and alert)"]
    D -- "Request accepted" --> G["Poll Work Request status"]
    G -- "Failed (capacity, etc.)" --> E
    G -- "Failed (quota / auth error)" --> F
    G -- "Succeeded" --> H["Wait for stable state and re-verify spec"]
    H -- "Target spec confirmed" --> C
    H -- "Not yet applied" --> E
```

### Exit Codes (used by GitHub Actions)

| Exit code | Meaning | GitHub Actions behavior |
|-----------|---------|-------------------------|
| `0` | Resize succeeded, or instance is already at the target spec | Auto-disables the `OCI ARM Resize` workflow |
| `1` | Configuration error, auth failure, or quota exceeded (e.g. `LimitExceeded`) | Stops the relay chain and fails the run for manual inspection |
| `124` | Single-run time limit reached (~330 min, returned by `timeout`) | Automatically dispatches the next job to continue |

---

## Prerequisites

- An existing `VM.Standard.A1.Flex` instance in your tenancy's home region.
- An OCI API key pair (`.pem` private key and configuration snippet).
- One of the following runtime environments:
  - **GitHub Actions**: A **public** repository (public repos receive unlimited free Actions minutes).
  - **Local machine**: Python 3 with the `oci` SDK installed (`pip install oci`).

---

## ⚠️ Cost and Limits

> Effective **June 15, 2026**, Oracle lowered the Always Free Ampere A1 allowance from 4 OCPUs / 24 GB RAM to **2 OCPUs / 12 GB RAM** per tenancy.  
> Official page: https://docs.oracle.com/en-us/iaas/Content/FreeTier/freetier_topic-Always_Free_Resources.htm

- **Default target exceeds the current Always Free allowance**: `oci_resize.py` defaults to **4 OCPUs / 24 GB RAM**.
- **Always Free accounts**: Attempting to resize to 4 OCPUs / 24 GB RAM without upgrading will likely fail with `LimitExceeded`; the script detects this and stops automatically.
- **Pay-As-You-Go (PAYG) accounts**: Resources beyond the free allowance may be billed. At roughly USD 0.01 per OCPU-hour and USD 0.0015 per GB-hour for Ampere A1, the extra 2 OCPUs + 12 GB RAM running a full month (730 hours) costs roughly **USD 28/month** (check Oracle's official pricing and your account billing terms).
- **Recommended checks before running**:
  1. Open **Limits, Quotas and Usage** in the OCI Console to verify your available `VM.Standard.A1.Flex` quota in your region.
  2. Set a low-threshold budget alert under **Billing & Cost Management → Budgets** to avoid unexpected charges.
  3. To stay within the current Always Free allowance (e.g. resizing from 1 OCPU / 6 GB to 2 OCPUs / 12 GB), set `TARGET_OCPUS = 2` and `TARGET_MEMORY_IN_GBS = 12` at the top of `oci_resize.py`.

---

## Configuration

The settings below live at the top of `oci_resize.py` and can be adjusted before committing:

| Setting | Default | Description |
|---------|---------|-------------|
| `INSTANCE_ID` | `""` | Target instance OCID; lower priority than the `OCI_INSTANCE_ID` env var / Secret |
| `INSTANCE_NAME` | `"arm-server"` | Display name searched in the root compartment when no OCID is set |
| `TARGET_OCPUS` | `4` | Target OCPU count |
| `TARGET_MEMORY_IN_GBS` | `24` | Target memory in GB |
| `RETRY_INTERVAL` | `90` | Wait time between retry attempts (seconds) |
| `WORK_REQUEST_TIMEOUT` | `1800` | Maximum wait time for a single Work Request or instance state stabilization (seconds) |
| `POLL_INTERVAL` | `15` | Polling interval for Work Request and instance state checks (seconds) |

**Instance lookup priority**:

1. Environment variable / GitHub Secret `OCI_INSTANCE_ID`
2. `INSTANCE_ID` at the top of the script
3. Unique non-terminated `VM.Standard.A1.Flex` instance matching `INSTANCE_NAME` in the root compartment (tenancy)
4. If no name matches, the sole non-terminated `VM.Standard.A1.Flex` instance in the root compartment

> **Note**: If your instance resides in a sub-compartment, or if the tenancy has multiple `VM.Standard.A1.Flex` instances, you must specify its OCID via `OCI_INSTANCE_ID` or `INSTANCE_ID`.

---

## GitHub Secrets

Configure these secrets under **Settings → Secrets and variables → Actions → New repository secret** (`OCI_SSH_PUBLIC_KEY` is **not** required):

| Secret name | Required | Value | Where to get it |
|-------------|----------|-------|-----------------|
| `OCI_USER` | Yes | `ocid1.user.oc1..xxxxxx` | `user` from the OCI API key configuration snippet |
| `OCI_FINGERPRINT` | Yes | `xx:xx:xx:xx:xx` | `fingerprint` from the configuration snippet |
| `OCI_TENANCY` | Yes | `ocid1.tenancy.oc1..xxxxxx` | OCI Console top-right Profile → Tenancy → OCID |
| `OCI_REGION` | Yes | e.g. `ap-singapore-1` | Your tenancy's home region identifier |
| `OCI_PRIVATE_KEY` | Yes | Full `.pem` file contents | Downloaded API private key (including `-----BEGIN/END PRIVATE KEY-----`) |
| `OCI_INSTANCE_ID` | Optional (recommended) | `ocid1.instance.oc1..xxxxxx` | OCI Console **Compute → Instances** → open the instance → Copy OCID |

---

## Usage

### Get an OCI API Key

1. Sign in to the OCI Console and open top-right **Profile** → **User settings** (or **My profile**).
2. Go to **Tokens and keys** → **Add API key**.
3. Choose **Generate API key pair** and download the private key (`.pem` file).
4. Click **Add**, then copy and save the configuration snippet (`user`, `fingerprint`, `tenancy`, `region`).

### GitHub Actions (Recommended)

1. **Get the code**: Fork this repository, or copy `oci_resize.py` and `.github/workflows/oci_resize.yml` into your own **public** repository.
2. **Add Secrets**: Fill in the 5 required secrets listed in [GitHub Secrets](#github-secrets) (plus `OCI_INSTANCE_ID`, recommended).
3. **Adjust settings (optional)**: Edit `TARGET_OCPUS`, `TARGET_MEMORY_IN_GBS`, or other constants at the top of `oci_resize.py` and commit.
4. **Run the workflow**:
   - Open the **Actions** tab (on a new fork, click **I understand my workflows, go ahead and enable them** first).
   - Select **OCI ARM Resize** on the left, then click **Run workflow** on the right.
5. **Verify**: Once the workflow auto-disables on success, SSH into the instance and run `nproc` and `free -h` to confirm the new resources.

### Using It Alongside the Retry Workflows

- GitHub Secrets are shared across all workflows in the same repository. If the repository already has `OCI_USER`, `OCI_FINGERPRINT`, `OCI_TENANCY`, `OCI_REGION`, and `OCI_PRIVATE_KEY` configured for `oci_retry.yml`, no re-entry is needed. Any existing `OCI_SSH_PUBLIC_KEY` secret is ignored and can be left in place.
- Adding the files via the GitHub web UI: from the repository root, click **Add file → Create new file**, type `.github/workflows/oci_resize.yml` as the path, paste the workflow file contents, and commit to the default branch (e.g. `main`); then use **Add file → Upload files** to add `oci_resize.py`.
- **Avoid rate limiting**: Before starting a resize run, disable **OCI ARM Retry** and **OCI Micro Retry** (**Actions** → select workflow → **⋯ → Disable workflow**) so concurrent requests on the same OCI account do not trigger `429 TooManyRequests`.

### Run Locally

1. Install the OCI Python SDK:
   ```bash
   pip install oci
   ```
2. Create `~/.oci/config` (`ssh_public_key_file` is not needed):
   ```ini
   [DEFAULT]
   user=ocid1.user.oc1..xxxxxx
   fingerprint=xx:xx:xx:xx:xx
   tenancy=ocid1.tenancy.oc1..xxxxxx
   region=ap-singapore-1
   key_file=/path/to/oci_api_key.pem
   ```
3. Run the script:
   ```bash
   OCI_INSTANCE_ID="ocid1.instance.oc1..xxxx" python3 oci_resize.py
   ```

---

## Log Messages

The script logs in Simplified Chinese; the table lists each prefix with its meaning.

| Log prefix | Meaning | Action needed |
|------------|---------|---------------|
| `❌ 容量不足 (Out of host capacity)` | No free ARM host capacity in the target AD; the script will keep retrying | None |
| `⏳ Work Request 状态：...` | Resize request accepted; waiting for OCI's asynchronous backend task | None |
| `⚠️ 请求被限流` / `⚠️ 网络超时` | Temporary rate limit or network timeout; the script backs off and retries | None |
| `🛑 ...` | Auth failure, invalid OCID, or quota exceeded (e.g. `LimitExceeded`); relay stopped | **Required**: check the log, fix the issue, and re-run |
| `✅ 扩容成功！` | Target spec confirmed on the instance; workflow auto-disables | None (verify over SSH) |

---

## After Resizing: Clean Up Credentials (Optional, Recommended)

After confirming the workflow has auto-disabled and verifying the new specs over SSH (`nproc`, `free -h`), clean up unused credentials following least-privilege practices:

1. **Delete the OCI API key (most effective)**: In the OCI Console, open top-right Profile → **User settings / My profile → Tokens and keys → API keys** → locate the row matching `OCI_FINGERPRINT` → **⋯ → Delete**. Once deleted, the private key stored elsewhere is immediately invalidated; you can always generate a new key later.
2. **Clean up GitHub data**:
   - Remove secrets individually under **Settings → Secrets and variables → Actions**;
   - Remove workflow run logs via **Actions** → **⋯ → Delete workflow run**;
   - Or delete the entire repository if no longer needed (**Settings → General → Danger Zone → Delete this repository**), which removes all secrets and run history at once.
3. **Clean up local files**: If run locally, remove unused `~/.oci/config` and `.pem` API private key files.

> **Do NOT delete active resources**:
> - The **VCN, Subnet, Internet Gateway, and Security Lists** used by your instance (deleting them breaks connectivity or fails while attached);
> - Your **SSH private key (`.key` / `.pem`)** used to log in to the server;
> - The **instance itself**.

---

## FAQ

### Will failed retries disrupt or reboot my running server?
No. When a resize fails due to `Out of host capacity`, OCI rejects the request before touching the instance. Only when capacity becomes available and the resize actually applies does OCI reboot a `RUNNING` instance once to activate the new CPU and memory allocation.

### What if my instance is in a sub-compartment or I have multiple ARM instances?
Automatic name lookup only searches the root compartment (tenancy). In either case, provide the exact instance OCID via the `OCI_INSTANCE_ID` GitHub Secret (or `INSTANCE_ID` in `oci_resize.py`).

### Why did the script stop with `LimitExceeded`?
The requested OCPU or memory exceeds your account's `VM.Standard.A1.Flex` limit in that region. Check **Limits, Quotas and Usage** in the OCI Console, or lower `TARGET_OCPUS` / `TARGET_MEMORY_IN_GBS` to fit within your quota.

### Why does the script retry even after a Work Request finishes with `SUCCEEDED`?
Occasionally an asynchronous task finishes while the instance remains at its previous shape. The script explicitly re-checks `shape_config` after the Work Request completes and only exits with success once the target OCPU and memory are confirmed.

### Can I keep the boot volume unchanged and attach a block volume instead?
Yes. OCI Always Free includes **200 GB** of block + boot volume storage **combined** (subtract your existing boot volumes from 200 GB to see how much free space remains).

1. **Create a block volume**: OCI Console → **Storage → Block Storage → Block Volumes → Create Block Volume**. Pick the **same Availability Domain** as your ARM instance and set the desired size.
2. **Attach it to the instance**: Open your instance details → **Storage / Attached block volumes → Attach block volume** → select the volume and choose **`Paravirtualized`** as the attachment type (no manual iSCSI setup required).
3. **Format and auto-mount inside the OS**:
   ```bash
   # 1. Identify the newly attached disk (e.g. /dev/sdb; never pick the boot disk sda)
   lsblk

   # 2. Format as ext4 ONLY on a brand-new empty disk (DO NOT run on a disk with existing data!)
   sudo mkfs.ext4 /dev/sdb

   # 3. Create a mount point and mount the disk
   sudo mkdir -p /mnt/data
   sudo mount /dev/sdb /mnt/data

   # 4. Find the UUID and add an entry to /etc/fstab for auto-mount on reboot
   sudo blkid /dev/sdb
   # Edit /etc/fstab and append (replace <UUID> with the value above; keep nofail):
   # UUID=<UUID>  /mnt/data  ext4  defaults,nofail,_netdev  0  2

   # 5. Test fstab syntax (no error means success)
   sudo mount -a
   df -h /mnt/data
   ```
   > Always include `nofail` in `/etc/fstab` so the instance still boots normally if the block volume is ever detached.

---

## Acknowledgements

The GitHub Actions relay and auto-disable design is based on [WendyChen330/oci-arm-retry](https://github.com/WendyChen330/oci-arm-retry).
