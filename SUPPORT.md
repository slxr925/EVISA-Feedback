# 签证册技术支持 / Visa Book Support

欢迎使用 **签证册（Visa Book）**。如果你在使用中遇到问题、发现签证政策变动，或有功能建议，可以通过以下方式联系开发者。

- **技术支持邮箱 / Support Email**：[ranxu0925@gmail.com](mailto:ranxu0925@gmail.com)
- **问题反馈 / Issue Tracker**：[GitHub Issues](https://github.com/slxr925/EVISA-Feedback/issues)
- **隐私政策 / Privacy Policy**：[查看完整隐私政策 / Read Privacy Policy](https://slxr925.github.io/EVISA-Feedback/PRIVACY.html)

---

## 简体中文

### 联系与反馈建议

发送问题反馈时，建议一并提供：
1. App 版本号与 iOS 系统版本；
2. 问题复现步骤或具体页面；
3. 如涉及签证政策纠错，请附上目的地、适用护照签发地以及官方使领馆或移民局链接。

> 发送截图前，请先遮盖姓名、护照号、签证号等个人敏感信息。我们通常会在 1–2 个工作日内回复。

### 常见问题（FAQ）

#### 1. 护照、签证和旅行记录存在哪里？

所有证件资料、原件附件、办签清单与旅行记录均保存在你的设备本地，无需注册账号。证件库启用 iOS 文件保护，且排除在 iCloud 自动备份之外。你可以在「设置」中开启面容 ID 或触控 ID 应用锁。关于定位、城市搜索和联网服务的详细说明，请查看[隐私政策](https://slxr925.github.io/EVISA-Feedback/PRIVACY.html)。

#### 2. 换新手机或重装后，怎样迁移数据？

1. 在旧手机打开「设置 → 加密备份 → 导出」，设置至少 8 位密码，导出加密备份文件（`.evisa`，采用 PBKDF2 + AES-GCM 加密）。
2. 通过「文件」App 或隔空投送（AirDrop）将 `.evisa` 文件传输到新手机。
3. 在新手机上**直接点按该 `.evisa` 文件选择用「签证册」打开**，或打开「设置 → 加密备份 → 恢复」手动选择文件，输入密码验证预览后确认恢复。

> 请妥善保管备份密码。应用无法找回忘记的备份密码；覆盖恢复会以备份内容替换当前设备上的全部资料。

#### 3. 购买「签证册 Plus」后如何恢复？支持家人共享吗？

「签证册 Plus」为一次买断的非消耗型内购，无自动续费，支持 Apple 家人共享。在登录原购买 Apple 账户（或同一家庭群组账户）的设备上，打开「设置」顶部的「会员」入口，轻点底部「恢复购买」即可恢复全部权益。

#### 4. 相机扫码或电子签 PDF / 截图识别不准确怎么办？

MRZ 机读码扫描与电子签 OCR 均在设备本地运行。受光线、反光、排版或字体影响，识别结果可能存在误差。所有自动预填的字段都支持在保存前手动校对和修改，你也可以随时跳过扫描直接手动录入。

#### 5. 应用内的签证政策和使领馆最新要求不一致怎么办？

应用内置的 198 个目的地短期旅游入境规则仅作行前参考。签证册为独立个人工具，不隶属于任何政府或使领馆机构。出发或办签前，请务必以目的地官方移民局、使领馆或航空公司最新公告为准。你可以在「设置 → 签证政策数据」手动检查公开数据更新，或邮件告知我们修正。

---

## English

### Contacting Support

When reporting an issue or suggesting an improvement, please include:
1. Your app version and iOS version;
2. The steps to reproduce the issue;
3. For entry-rule corrections, the destination, passport issuer, and an official consular or immigration link.

> Please cover personal details such as your full name, passport number, or visa number before sharing screenshots. We typically respond within 1–2 business days.

### Frequently Asked Questions

#### 1. Where are my passport, visa, and travel records stored?

Passports, visas, attachments, application checklists, and travel logs are stored locally on your device—no account is required. Your document library uses iOS file protection and is excluded from automatic iCloud Backup. You can also turn on Face ID or Touch ID App Lock in **Settings**. For details on geocoding, city search, and network activity, see the [Privacy Policy](https://slxr925.github.io/EVISA-Feedback/PRIVACY.html).

#### 2. How do I transfer my records to a new iPhone?

1. On your old iPhone, open **Settings → Encrypted Backup → Export**, set a password (at least 8 characters), and save the `.evisa` file (encrypted with PBKDF2 + AES-GCM).
2. Transfer the `.evisa` file to your new iPhone using **Files** or **AirDrop**.
3. On your new iPhone, **tap the `.evisa` file to open it in Visa Book**, or go to **Settings → Encrypted Backup → Restore**, select the file, enter your password, review the backup summary, and confirm.

> Keep your backup password safe—Visa Book cannot recover a forgotten password. Overwrite restore replaces all existing records on that device.

#### 3. How do I restore Visa Book Plus? Is Family Sharing supported?

Visa Book Plus is a one-time, non-consumable purchase with no recurring subscription and supports Apple Family Sharing. On a device signed in with the purchasing Apple Account (or a Family Sharing member account), open the membership card at the top of **Settings** and tap **Restore Purchases**.

#### 4. What if camera MRZ scanning or e-Visa OCR misreads a field?

MRZ scanning and e-Visa PDF/screenshot OCR run entirely on your device. Lighting, glare, or layout differences can occasionally cause recognition errors. You can review and edit every prefilled field before saving, or enter any document manually.

#### 5. What if an entry rule in the app differs from an official announcement?

Bundled short-stay tourist entry rules for 198 destinations are provided for trip-planning reference only. Visa Book is an independent utility and is not affiliated with any government agency or embassy. Always verify current requirements with the destination's official immigration or consular website before applying or traveling. You can manually check for public dataset updates in **Settings → Visa Policy Data**, or email us with updated official links.
