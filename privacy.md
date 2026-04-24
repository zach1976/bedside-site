# 枕边 Bedside · 隐私政策 / Privacy Policy

*生效日期 / Effective date: 2026-04-25*

---

## 中文

**枕边**（下称"本应用"）是一个本地运行的个人专注 / 睡眠辅助工具。我们不设账号、不设服务器、不在你的设备之外收集或传输任何数据。

### 我们收集什么

**什么都没收集。** 本应用没有申请任何网络权限（查看 entitlements 可验证），因此从技术上无法上传你的任何信息——包括但不限于：

- 你选择屏蔽的 App 清单
- 你的屏蔽时间段
- 你的解锁 / 冷静 / 任务完成记录
- 设备标识符、IP 地址、位置

### 本地存储的数据

为了本应用正常运作，下列数据只保存在你这台设备上，具体位置是 App 的 App Group 容器（`group.com.bedside.shared`）和系统 Keychain：

- 你设置的屏蔽窗口（开始 / 结束时间、启用状态）
- 你通过系统 Screen Time 选择器选中的 App（以 Apple 提供的不透明 token 形式）
- 每日的解锁次数计数
- 你自己设置的监督人密码的哈希值（存于 Keychain；原始密码从不保存）
- 本地事件日志（用于统计页展示）

**系统在屏蔽决策时会访问你对某些 App 的选择**。这些选择通过 Apple 的 Family Controls 框架保存在系统安全沙箱里，作者（枕边开发者）以及任何第三方都无法读取具体是哪些 App。

### Apple 的 Screen Time / Family Controls 数据

本应用使用 Apple 的 FamilyControls、ManagedSettings、DeviceActivity 三个框架。这些框架由 iOS 系统管理，本应用只能收到 Apple 允许的信息（例如屏蔽生效、时段到点）。我们不会把这些数据用于广告、不会与第三方共享、不会用于除本应用功能之外的任何用途。

### 删除

卸载本应用会删除所有本地数据，包括 Keychain 中存的监督人密码哈希（如果你设过）。没有需要另外联系我们删除的服务端数据。

### 第三方

本应用不集成任何第三方 SDK、广告网络、分析工具、崩溃上报服务。

### 你的权利

因为我们从不收集你的数据，GDPR / CCPA 下"访问 / 删除 / 修正"这些权利不适用——没有可访问或可删除的东西。

### 隐私政策变更

本政策若有变更，会更新本页最上方的"生效日期"，并在 App 更新说明里提示。

### 联系方式

如有疑问，发邮件至：**zachsong@gmail.com**

---

## English

**Bedside** (the "App") is a local-only personal focus and sleep tool. We do not operate accounts or servers. No data leaves your device.

### What we collect

**Nothing.** The App does not request the network entitlement (verifiable in its entitlements file), so it is technically incapable of uploading any information about you. This includes:

- The apps you choose to block
- Your block schedule
- Your unlock / cooldown / task records
- Device identifiers, IP address, location

### What is stored locally

For the App to function, the following is stored on your device (in the App Group container `group.com.bedside.shared` and the system Keychain):

- Your block windows (start / end, enabled flag)
- The apps you picked via the system's Screen Time app picker (as opaque tokens provided by Apple)
- Daily unlock counters
- A hash of the guardian password you set, if any (stored in Keychain; the plaintext password is never kept)
- A local event log, used by the Stats screen

**Your app selections are held in Apple's secure sandbox** via the Family Controls framework. The author of this app — and any third party — cannot read which specific apps you selected.

### Screen Time / Family Controls data

The App uses Apple's FamilyControls, ManagedSettings, and DeviceActivity frameworks. These are managed by iOS itself. The App only receives what Apple permits (e.g. shield activation, interval boundaries). We do not use this data for advertising, do not share it with third parties, and do not use it for anything outside the App's core function.

### Deletion

Uninstalling removes all local data including the guardian password hash (if you set one). There is no server-side data to request deletion of.

### Third parties

No third-party SDKs, ad networks, analytics, or crash reporters are integrated.

### Your rights

Because we do not collect your data, the access / delete / correction rights under GDPR / CCPA do not apply — there is nothing on our side to access or delete.

### Changes

If this policy changes, the "Effective date" at the top will be updated and noted in App release notes.

### Contact

Questions: **zachsong@gmail.com**
