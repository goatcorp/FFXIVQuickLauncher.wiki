# XIVLauncher [![Actions Status](https://img.shields.io/github/workflow/status/goatcorp/FFXIVQuickLauncher/Build%20XIVLauncher)](https://github.com/goaaats/FFXIVQuickLauncher/actions) [![Discord Shield](https://discordapp.com/api/guilds/581875019861328007/widget.png?style=shield)](https://discord.gg/3NMcUV5) [![Crowdin](https://badges.crowdin.net/ffxivquicklauncher/localized.svg)](https://crowdin.com/project/ffxivquicklauncher) [![GitHub all releases](https://img.shields.io/github/downloads/goatcorp/FFXIVQuickLauncher/total)](https://github.com/goatcorp/FFXIVQuickLauncher/releases/latest) [![GitHub release (latest by date)](https://img.shields.io/github/v/release/goatcorp/FFXIVQuickLauncher)](https://github.com/goatcorp/FFXIVQuickLauncher/releases/latest) <a href="https://github.com/goatcorp/FFXIVQuickLauncher/releases"><img src="https://github.com/goatcorp/FFXIVQuickLauncher/raw/master/XIVLauncher/Resources/logo.png" alt="XL logo" width="100" align="right"/></a>

XIVLauncher（简写为 XL）是用于最终幻想14的一个多功能启动器，包含各种可用的附加组件和游戏增强功能。

<p align="center">
  <a href="https://github.com/goatcorp/FFXIVQuickLauncher/releases">
    <img src="https://i.imgur.com/jxqlaAY.png" alt="drawing" width="500"/>
  </a>
</p>

## 为什么要使用 XIVLauncher

FF14 原版启动器已经很老了，这导致它单调、丑陋、运行缓慢且无法保存您的密码。 这个项目旨在解决以上的问题，并在游戏中添加一些额外的特性，例如：

* 自动登录
* 快速更新
* Discord Rich Presence
* 快捷市场价格查询
* 聊天信息过滤
* Discord 消息桥接
* 有关副本匹配、雇员销售等信息的 Discord 通知

查看设置页面并在游戏中使用「/xlhelp」命令查看可用的命令。（译者注：这不适用于汉化客户端）

## 如何安装

[在 GitHub Release 页面下载最新的「Setup.exe」](https://github.com/goatcorp/FFXIVQuickLauncher/releases/latest)并运行 XIVLauncher 将会启动并添加至您的开始菜单。 如果您想要卸载 XL，您可以使用 Windows 应用程序菜单或者右键开始菜单中的 XIVLauncher。

⚠ <b>注意！</b> 如果您在安装过程中遇到错误或启动器无法正常工作，请先确保您已在<b>杀毒软件</b>中排除了 XIVLauncher。 许多付费杀毒软件会将 XIVLauncher 误认为病毒。 您可以自行在 VirusTotal 上查看病毒检测报告。 如果您需要任何帮助，请[查阅常见问题](https://goatcorp.github.io/faq/xl_troubleshooting#q-how-do-i-whitelist-xivlauncher-and-dalamud-so-my-antivirus-leaves-them-alone)或加入我们的 Discord 服务器。

## 插件 API

XIVLauncher 允许您使用各种来自社区的插件来改善您的游戏体验。 您可以访问 [此网站](https://goatcorp.github.io/DalamudPlugins/plugins) 以查看它们。 <br>如果您希望为 XIVLauncher 制作您自己的游戏插件，请参阅 [API 文档](https://goatcorp.github.io/Dalamud/api/index.html) 和 [示例插件](https://github.com/goatcorp/SamplePlugin)。

如果您希望为插件 API 本身作出贡献，请前往 [此页](https://github.com/goatcorp/Dalamud)。<br>在此特别感谢 Mino 提供的注入基础！

### 这不是作弊吗？

我们不认为是－我们的官方插件开发指南中写着：<br>

请确保您的插件不会以下列的方式直接与游戏服务器交互： <br>第一、*规格外*，比如允许玩家做出某些不可能由普通玩家做出的操作。 <br>第二、*自动化*，比如在没有玩家直接操作下向服务器轮询数据或发出请求，这可能会造成不必要的服务器负担或暴露该玩家正在使用 XIVLauncher。

我们认为这为开发者提供了 SE 无法实现的 __改进游戏功能的自由__，同时禁止了会给其他平台玩家带来__不公平优势__的插件。

## 仍有疑问？

[请参阅常见问题页面](https://goatcorp.github.io/faq/)，您通常能在该页找到您想要的答案。<br>您也可以加入我们 Discord 服务器（[https://discord.gg/3NMcUV5](https://discord.gg/3NMcUV5)）并直接向我们的管理团队提问。

<br>
<br>

## 免责声明
和我的所有作品一样，这在技术上并不符合 Square Enix 的服务条款。我已经尽可能让它无法被察觉，且据我所知没有任何人因此被封禁。但违反服务条款总是有风险的。

##### Final Fantasy XIV © 2010-2021 SQUARE ENIX CO., LTD. 保留所有权利。 我们不以任何形式附属于 SQUARE ENIX CO。
