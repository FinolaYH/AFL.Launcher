# AFL — A Friendly Launcher

**一个独立、注重安全与易用性的 Minecraft Java 版 Windows 启动器。**

**An independent, security-conscious and user-friendly Windows launcher for Minecraft: Java Edition.**

---

## 1. 项目介绍 | About AFL

AFL 是一个面向 Windows 平台的独立 Minecraft Java 版启动器项目。

我们希望为玩家提供一个简单、安全、方便的游戏管理体验，让新手也能够轻松完成游戏安装、版本管理、模组配置和整合包管理。

AFL is an independent Minecraft: Java Edition launcher project for Windows.

Our goal is to provide a simple, secure, and convenient game management experience, making it easier for players, especially beginners, to install Minecraft, manage versions, configure mods, and manage modpacks.

## 2. 项目目标 | Project Goals

- 简洁直观的用户界面
- 正版微软账号登录
- Minecraft 游戏所有权验证
- 游戏版本与实例管理
- 模组及整合包管理
- 稳定可靠的下载系统
- 隐私保护与本地数据安全
- 可扩展的启动器架构

- Clean and intuitive user interface.
- Legitimate Microsoft account authentication.
- Minecraft game ownership verification.
- Game version and instance management.
- Mod and modpack management.
- Reliable download infrastructure.
- Privacy protection and local data security.
- Extensible launcher architecture.

## 3. 技术架构 | Technology Stack

| 项目 | 技术 Technology |
|---|---|
| 编程语言 | C# |
| UI 框架 | WPF |
| 运行环境 | .NET Framework 4.8 |
| 目标平台 | Windows |
| 身份认证 | MSAL.NET |
| 认证协议 | OAuth 2.0 Device Code Flow |
| 本地凭据保护 | Windows DPAPI |
| 架构设计 | MVVM（逐步完善） |

## 4. 身份认证与安全 | Authentication & Security

AFL 采用微软官方身份认证体系，允许用户使用自己的 Microsoft 个人账户进行身份验证。

认证设计包括：

- Microsoft OAuth 2.0 身份认证。
- 使用 MSAL.NET 管理认证与令牌缓存。
- Xbox Live 与 XSTS 身份验证。
- Minecraft Java Edition 游戏所有权验证。
- Minecraft 玩家资料获取。
- 使用 Windows DPAPI 保护本地认证数据。

AFL 使用用户自己的 Microsoft 账户进行身份验证，不会要求用户向启动器直接提供 Microsoft 密码。

AFL is designed to use Microsoft's authentication infrastructure and allows users to authenticate with their own personal Microsoft accounts.

The authentication architecture includes:

- Microsoft OAuth 2.0 authentication.
- Token management through MSAL.NET.
- Xbox Live and XSTS authentication.
- Minecraft Java Edition ownership verification.
- Minecraft player profile retrieval.
- Windows DPAPI-protected local credential storage.

AFL does not ask users to provide their Microsoft passwords directly to the launcher.

**API 接入状态 | API Access Status**

AFL 正在申请 Minecraft Java Edition Game Service API 的独立应用接入资格。目前尚未获得最终批准。

AFL is currently seeking approval for its own Minecraft Java Edition Game Service API application registration. Approval has not yet been granted.

## 5. 隐私保护 | Privacy

AFL 将隐私保护作为项目设计的重要原则。

- 尽可能减少个人信息收集。
- 保护本地认证数据。
- 不收集用户的 Microsoft 账户密码。
- 不出售用户的认证凭据。
- 尽量采用本地化的数据存储方式。

Privacy is an important principle in AFL's design.

- Minimize personal data collection.
- Protect locally stored authentication data.
- Do not collect Microsoft account passwords.
- Do not sell users' authentication credentials.
- Prefer local data storage whenever practical.

## 6. 开发状态 | Development Status

AFL 目前处于持续开发和测试阶段。

部分功能仍在完善，实际可用性和兼容性可能随版本变化。

AFL is currently under active development and testing.

Some features are still being implemented or improved. Functionality and compatibility may change between releases.

## 7. 长期规划 | Roadmap

- [ ] 完善微软正版登录与认证流程
- [ ] 完善多账号管理
- [ ] Minecraft 玩家皮肤、披风及头像管理
- [ ] 游戏版本与实例管理
- [ ] Mod 与 Modpack 管理
- [ ] 多镜像下载与断点续传
- [ ] Java 自动检测与管理
- [ ] 游戏日志与崩溃诊断
- [ ] 主题与界面个性化
- [ ] 开源社区建设

- [ ] Complete Microsoft authentication integration.
- [ ] Improve multi-account management.
- [ ] Minecraft player skin, cape, and avatar management.
- [ ] Game version and instance management.
- [ ] Mod and modpack management.
- [ ] Multiple download mirrors and resumable downloads.
- [ ] Automatic Java detection and management.
- [ ] Game logs and crash diagnostics.
- [ ] Themes and interface customization.
- [ ] Build an open-source community.

## 8. 开发者 | Developer

**Developer:** FinolaYH

**Project:** AFL — A Friendly Launcher

**GitHub:** https://github.com/FinolaYH/AFL.Launcher

欢迎关注项目开发进度。

Feel free to follow the project's development.

## 9. 免责声明 | Disclaimer

AFL 是一个独立的第三方社区项目。

AFL 不是 Minecraft 官方产品，未经 Mojang Studios 或 Microsoft 批准，也不隶属于或得到其赞助与支持。

Minecraft 是 Mojang Studios 的商标。

AFL is an independent third-party community project.

AFL is NOT an official Minecraft product. It is NOT approved by, affiliated with, endorsed by, or sponsored by Mojang Studios or Microsoft.

Minecraft is a trademark of Mojang Studios. All related trademarks and intellectual property belong to their respective owners.
