# XIVLauncher [![アクションステータス](https://img.shields.io/github/workflow/status/goatcorp/FFXIVQuickLauncher/Build%20XIVLauncher)](https://github.com/goaaats/FFXIVQuickLauncher/actions) [![Discordシールド](https://discordapp.com/api/guilds/581875019861328007/widget.png?style=shield)](https://discord.gg/3NMcUV5) [![Crowdin](https://badges.crowdin.net/ffxivquicklauncher/localized.svg)](https://crowdin.com/project/ffxivquicklauncher) [![GitHub のすべてのリリース](https://img.shields.io/github/downloads/goatcorp/FFXIVQuickLauncher/total)](https://github.com/goatcorp/FFXIVQuickLauncher/releases/latest) [![GitHubのリリース（日付で類聚）](https://img.shields.io/github/v/release/goatcorp/FFXIVQuickLauncher)](https://github.com/goatcorp/FFXIVQuickLauncher/releases/latest) <a href="https://github.com/goatcorp/FFXIVQuickLauncher/releases"><img src="https://github.com/goatcorp/FFXIVQuickLauncher/raw/master/src/XIVLauncher/Resources/logo.png" alt="XLロゴ" width="100" align="right"/></a>

Read in: [日本語](https://github.com/goatcorp/FFXIVQuickLauncher/wiki/Info-(Japanese)) | [Français](https://github.com/goatcorp/FFXIVQuickLauncher/wiki/Info-(French)) | [Deutsch](https://github.com/goatcorp/FFXIVQuickLauncher/wiki/Info-(German)) | [Español](https://github.com/goatcorp/FFXIVQuickLauncher/wiki/Info-(Spanish)) | [简体中文](https://github.com/goatcorp/FFXIVQuickLauncher/wiki/Info-(Chinese-Simplified)) | [繁體中文](https://github.com/goatcorp/FFXIVQuickLauncher/wiki/Info-(Chinese-Traditional)) | [한국어](https://github.com/goatcorp/FFXIVQuickLauncher/wiki/Info-(Korean)) | [Italiano](https://github.com/goatcorp/FFXIVQuickLauncher/wiki/Info-(Italian))

XIVLauncher (XL) はFINAL FANTASY XIVの多機能ランチャーで、様々なアドオンや拡張機能が利用できます！

<p align="center">
  <a href="https://github.com/goatcorp/FFXIVQuickLauncher/releases">
    <img src="https://raw.githubusercontent.com/goatcorp/FFXIVQuickLauncher/master/misc/screenshot.png" alt="スクリーンショット" width="500"/>
  </a>
</p>

## なぜ？

FF14の公式ランチャーは動作が遅かったり使いにくかったりする上、パスワードの保存もできません。 このプロジェクトではこれらの問題を解決し、以下のような機能を追加することを目的としています。

* 自動ログイン
* 高速なパッチ適用
* Discordのリッチプレゼンス対応
* 高速なマーケットボードの価格チェック
* チャットのフィルタリング
* チャットのDiscordへの転送
* Discordでのコンテンツやリテイナーの売り上げ等に関する通知

## ランチャーのインストール方法

[リリースページから最新の「Setup.exe」をダウンロード](https://github.com/goatcorp/FFXIVQuickLauncher/releases/latest)し、実行します。 XIVLauncherが起動し、スタートメニューにインストールされます。 アンインストールするには、Windowsのアプリと機能を利用するかスタートメニュー内のXIVLauncherを右クリックします。

⚠ <b>注意！</b> インストール中にエラーが発生したり、ランチャーが正常に動作しない場合はまず<b>セキュリティソフトを確認し</b>、XIVLauncherを例外に追加する等ウイルス対策を無効化してください。 多くのセキュリティソフトは、XIVLauncherを誤検知します。 XIVLauncherの安全性については (外部サイト) VirusTotalで確認することができます。 ヘルプが必要な場合は、 [FAQ](https://goatcorp.github.io/faq/xl_troubleshooting#q-how-do-i-whitelist-xivlauncher-and-dalamud-so-my-antivirus-leaves-them-alone) を確認するか、Discordチャンネルに入ってください。

## プラグインのインストール方法
XIVLauncherは __サードパーティ開発者__ がゲーム内で作った __プラグイン/アドオン__ のインストールをサポートしています。

Escを押してゲーム内のシステムメニューを開き、そこから「Dalamudプラグイン」を選択します。 また、チャットで `/xlplugins` コマンドを使用することもできます。<br>コマンドが見つからない場合や、オプションが表示されない場合は、ランチャーの設定でゲーム内アドオンが有効になっているかどうかを確認してください。

## お困りですか？
[FAQを確認してください。](https://goatcorp.github.io/faq/) 必要なものが見つかるかもしれません。<br>私たちのDiscord [https://discord.gg/3NMcUV5](https://discord.gg/3NMcUV5) に参加して、とても親切なモデレーターに質問することもできます。

## XIVLauncherは安全ですか？
私たちはXIVLauncherが誰でも安全に使用できるための努力をしました。<br>詳細については、 [FAQ](https://goatcorp.github.io/faq/xl_troubleshooting#q-are-xivlauncher-dalamud-and-dalamud-plugins-safe-to-use) をご覧ください。

<br>
<br>

## プラグイン API

XIVLauncherを利用することで、コミュニティによって作成された様々な機能改善プラグインを使用することができます。 [こちらのサイト](https://goatcorp.github.io/DalamudPlugins/plugins) の一覧を確認してください。 <br>XIVLancherのゲーム内プラグインを作成したい場合は[APIドキュメント](https://goatcorp.github.io/Dalamud/api/index.html)や[サンプルプラグイン](https://github.com/goatcorp/SamplePlugin)を確認してみてください。

もしプラグインAPIに貢献したい場合は、[ここ](https://github.com/goatcorp/Dalamud)を確認してください。<br>フックの基礎を作ってくれたMinoに心から感謝します。

### これは不正行為ですか？

私達はそうは考えていません。 このランチャー用プラグインに対するガイドラインは次のとおりです。<br>

プラグインがゲームサーバーと直接相互作用しないことを確認してください。 <br>a) *ゲームの仕様から外れること* 通常のプレイもしくはPCやPS4の通常のプレイヤーにはではできないことをさせたり、サーバーにデータを直接送信すること。 <br>b) *自動化* データのポーリングやユーザーの操作なしにリクエストを送ったりすること、サーバーに不要な負荷をかけたりXIVLancherの使用が運営側に発覚すること。 <br>c) *ペイウォールを回避する*, モグステーションのエモートへのアクセスを可能にするなど、購入を解除する、または必要のある制限を回避しようとする試み。

私達はこのガイドラインにより__ゲームの機能向上のための自由度__をプラグイン開発者に与える一方で、他のプラットフォームのプレイヤーに対して__不当な優位性__を与えるようなプラグインを禁止できていると考えます。

<br>
<br>

## 免責事項
XIVLauncherはSquare Enix 利用規約に一致していません。 私たちは誰もが安全に使用できるように最善を尽くしており、私たちの知る限りXIVLauncherを使用して問題になった人はいませんが、その可能性があることをご承知おきください。<br>詳細については、 [FAQ](https://goatcorp.github.io/faq/xl_troubleshooting#q-are-xivlauncher-dalamud-and-dalamud-plugins-safe-to-use) をご覧ください。

##### FINAL FANTASY is a registered trademark of Square Enix Holdings Co., Ltd. FINAL FANTASY XIV © 2010-2022 SQUARE ENIX CO., LTD. All Rights Reserved. We are not affiliated with SQUARE ENIX CO., LTD. in any way.
