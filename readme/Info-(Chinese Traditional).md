# XIVLauncher [![Actions Status](https://img.shields.io/github/workflow/status/goatcorp/FFXIVQuickLauncher/Build%20XIVLauncher)](https://github.com/goaaats/FFXIVQuickLauncher/actions) [![Discord Shield](https://discordapp.com/api/guilds/581875019861328007/widget.png?style=shield)](https://discord.gg/3NMcUV5) [![Crowdin](https://badges.crowdin.net/ffxivquicklauncher/localized.svg)](https://crowdin.com/project/ffxivquicklauncher) [![GitHub all releases](https://img.shields.io/github/downloads/goatcorp/FFXIVQuickLauncher/total)](https://github.com/goatcorp/FFXIVQuickLauncher/releases/latest) [![GitHub release (latest by date)](https://img.shields.io/github/v/release/goatcorp/FFXIVQuickLauncher)](https://github.com/goatcorp/FFXIVQuickLauncher/releases/latest) <a href="https://github.com/goatcorp/FFXIVQuickLauncher/releases"><img src="https://github.com/goatcorp/FFXIVQuickLauncher/raw/master/src/XIVLauncher/Resources/logo.png" alt="XL logo" width="100" align="right"/></a>

Read in: [日本語](https://github.com/goatcorp/FFXIVQuickLauncher/wiki/Info-(Japanese)) | [Français](https://github.com/goatcorp/FFXIVQuickLauncher/wiki/Info-(French)) | [Deutsch](https://github.com/goatcorp/FFXIVQuickLauncher/wiki/Info-(German)) | [Español](https://github.com/goatcorp/FFXIVQuickLauncher/wiki/Info-(Spanish)) | [简体中文](https://github.com/goatcorp/FFXIVQuickLauncher/wiki/Info-(Chinese-Simplified)) | [繁體中文](https://github.com/goatcorp/FFXIVQuickLauncher/wiki/Info-(Chinese-Traditional)) | [한국어](https://github.com/goatcorp/FFXIVQuickLauncher/wiki/Info-(Korean)) | [Italiano](https://github.com/goatcorp/FFXIVQuickLauncher/wiki/Info-(Italian))

XIVLauncher（簡稱 XL）是一個用於 FINAL FANTASY XIV 的多功能啟動器，包含各種可用的附加元件和遊戲增強功能。

<p align="center">
  <a href="https://github.com/goatcorp/FFXIVQuickLauncher/releases">
    <img src="https://raw.githubusercontent.com/goatcorp/FFXIVQuickLauncher/master/misc/screenshot.png" alt="drawing" width="500"/>
  </a>
</p>

## 為甚麼要使用 XIVLauncher

FFXIV 原版啟動器已經很老了，這導致它執行緩慢且不支持保存密碼。 這個項目旨在解決上述問題，並在遊戲中增加一些能夠提高遊戲體驗的功能，例如：

* 自動登入
* 快速更新
* Discord Rich Presence
* 快捷市場價格查詢
* 聊天消息過濾
* Discord 消息轉發
* Discord 通知（副本匹配、僱員銷售等）

## 如何安裝

[在 GitHub Release 頁面下載最新的「Setup.exe」檔案](https://github.com/goatcorp/FFXIVQuickLauncher/releases/latest)並執行。 XIVLauncher 將會啟動並添加至您的開始菜單。 如果您想要解除安裝 XL，您可以使用 Windows 應用程式菜單或右鍵開始菜單中的 XIVLauncher。

⚠ <b>注意！</b>如果您在安裝過程中遇到錯誤或啟動器無法正常工作，請先確保您已在<b>抗病毒軟體</b>中排除了 XIVLauncher。 許多付費抗病毒軟體會降 XIVLauncher 誤認為病毒。 您可以自行在 VirusTotal 上查看病毒檢測報告。 如果您需要任何幫助，請[查閱常見問題](https://goatcorp.github.io/faq/xl_troubleshooting#q-how-do-i-whitelist-xivlauncher-and-dalamud-so-my-antivirus-leaves-them-alone)或加入我們的 Discord 伺服器。

## 如何安裝外掛程式
XIVLauncher 支持在遊戲內安裝由__第三方開發人員__製作的__外掛程式、附加元件__。

您可以通過點擊遊戲系統菜單的「Dalamud Plugins」按鈕來打開外掛程式管理員。 您也可以在聊天框輸入 `/xlplugins` 指令來做到同樣的效果。<br>如果顯示指令不存在，或者外掛程式管理員沒有出現，請檢查並確保您已經在啟動器設置里啟用了遊戲內功能。

## 尋求幫助
[請先查閱常見問題](https://goatcorp.github.io/faq/)，您通常可以在該處找到需要的答案。<br>您也可以加入我們的 Discord 伺服器（[https://discord.gg/3NMcUV5](https://discord.gg/3NMcUV5)）並在和諧友愛的社區中提問。

## 這安全嗎
我們作出了很大的努力來確保 XIVLauncher 對所有人都是安全無害的。<br>如果您想要了解更多的信息，請查閱[我們對此作出的回答](https://goatcorp.github.io/faq/xl_troubleshooting#q-are-xivlauncher-dalamud-and-dalamud-plugins-safe-to-use)。

<br>
<br>

## 外掛程式 API

您可以使用各種來自社區的外掛程式來改善您的遊戲體驗。 詳細的外掛程式清單可以在[這裡](https://goatcorp.github.io/DalamudPlugins/plugins)找到。 <br>如果您有意開發自己的外掛程式，請查閱我們的[API 說明文件](https://goatcorp.github.io/Dalamud/api/index.html)和[外掛程式範例](https://github.com/goatcorp/SamplePlugin)。

如果您希望為外掛程式 API 本身作出貢獻，請前往 [此頁](https://github.com/goatcorp/Dalamud)。<br>在此特別感謝 Mino 提供的注入基礎！

### 這屬於作弊嗎

我們不這麼認為 - 我們的官方開發指南中寫道：<br>

請確保您的外掛程式不會以下列的方式直接與遊戲伺服器進行交互： <br>第一、*規格外*，例如允許玩家做出某些不可能由普通玩家做出的操作。 <br>第二、*自動化*，例如在沒有玩家直接操作下向伺服器輪詢數據或發出請求，這可能造成不必要的伺服器負擔或暴露該玩家正在使用 XIVLauncher。 <br>第三、*繞過付費墻*，例如允許玩家使用尚未購買的付費表情動作。

我們認為這為開發人員提供了 SE 無法實現的__改進遊戲功能的自由__，同時禁止了會給其他平台玩家帶來__不公平優勢__的外掛程式。

<br>
<br>

## 免責聲明
XIVLauncher 並不符合 Square Enix 的服務條款。 我們已經盡力地確保使用 XIVLauncher 對所有人來說都是安全的，且目前還沒有玩家因此被封禁，但我們無法否認它發生的可能。<br>您可以在[此處](https://goatcorp.github.io/faq/xl_troubleshooting#q-are-xivlauncher-dalamud-and-dalamud-plugins-safe-to-use)查到有關的信息。

##### Final Fantasy XIV © 2010-2021 SQUARE ENIX CO., LTD. 保留所有權利。 我們不以任何形式附屬於 SQUARE ENIX CO。
