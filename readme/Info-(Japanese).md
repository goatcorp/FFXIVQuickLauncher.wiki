# XIVLauncher [![アクションステータス](https://img.shields.io/github/workflow/status/goatcorp/FFXIVQuickLauncher/Build%20XIVLauncher)](https://github.com/goaaats/FFXIVQuickLauncher/actions) [![Discordシールド](https://discordapp.com/api/guilds/581875019861328007/widget.png?style=shield)](https://discord.gg/3NMcUV5) [![Crowdin](https://badges.crowdin.net/ffxivquicklauncher/localized.svg)](https://crowdin.com/project/ffxivquicklauncher) [![GitHub のすべてのリリース](https://img.shields.io/github/downloads/goatcorp/FFXIVQuickLauncher/total)](https://github.com/goatcorp/FFXIVQuickLauncher/releases/latest) [![GitHubのリリース（日付で類聚）](https://img.shields.io/github/v/release/goatcorp/FFXIVQuickLauncher)](https://github.com/goatcorp/FFXIVQuickLauncher/releases/latest) <a href="https://github.com/goatcorp/FFXIVQuickLauncher/releases"><img src="https://github.com/goatcorp/FFXIVQuickLauncher/raw/master/XIVLauncher/Resources/logo.png" alt="XLロゴ" width="100" align="right"/></a>

XIVLauncher (XL) はFINAL FANTASY XIVの多機能ランチャーで、様々なアドオンや拡張機能が利用できます。

<p align="center">
  <a href="https://github.com/goatcorp/FFXIVQuickLauncher/releases">
    <img src="https://i.imgur.com/jxqlaAY.png" alt="スクリーンショット" width="500"/>
  </a>
</p>

## なぜ？

FF14の公式ランチャーは動作が遅かったり使いにくかったりする上、パスワードの保存もできません。 このプロジェクトでは上記の問題を解決し、以下のような機能を追加することを目的としています。

* 自動ログイン
* 高速なパッチ適用
* Discordのリッチプレゼンス対応
* 高速なマーケットボードの価格チェック
* チャットのフィルタリング
* チャットのDiscordへの転送
* Discordでのコンテンツやリテイナーの売り上げ等に関する通知

設定ページを確認し、ゲーム内で /xlhelp コマンドを使用して利用可能なコマンドを確認してください。

## インストール方法

[リリースページから最新の"Setup.exe"をダウンロード](https://github.com/goatcorp/FFXIVQuickLauncher/releases/latest)し、実行します。 XIVLauncherが起動し、スタートメニューにインストールされます。 アンインストールするには、Windowsのアプリと機能を利用するかスタートメニュー内のXIVLauncherを右クリックします。

⚠ <b>注意！</b> インストール中にエラーが発生したり、ランチャーが正常に動作しない場合はまず<b>セキュリティソフトを確認し</b>、XIVLauncherを例外に追加する等ウイルス対策を無効化してください。 多くのセキュリティソフトは、XIVLauncherを誤検知します。 XIVLauncherの安全性については (外部サイト) VirusTotalで確認することができます。 ヘルプが必要な場合は、 [FAQ](https://goatcorp.github.io/faq/xl_troubleshooting#q-how-do-i-whitelist-xivlauncher-and-dalamud-so-my-antivirus-leaves-them-alone) を確認するか、Discordチャンネルに参加してください。

## プラグイン API

XIVLauncherを利用することで、コミュニティによって作成された様々な機能改善プラグインを利用することができます。 [このサイト](https://goatcorp.github.io/DalamudPlugins/plugins) のリストを確認してください。 <br>XIVLancherのゲーム内プラグインを作成したい場合は[APIドキュメント](https://goatcorp.github.io/Dalamud/api/index.html)や[サンプルプラグイン](https://github.com/goatcorp/SamplePlugin)を確認してみてください。

もしプラグインAPIそのものに貢献したい場合は、[ここ](https://github.com/goatcorp/Dalamud)を確認してください。<br>フックの基礎を作ってくれたMinoに心から感謝します。

### チートではありませんか？

私達はそうは考えていません。このランチャー用プラグインに対するガイドラインは次のとおりです。<br>

以下の例のように、プラグインがゲームサーバーと直接やり取りしないようにしてください。 <br>a) *ゲームの仕様から外れること* 通常のプレイもしくはPCやPS4の通常のプレイヤーにはではできないことをさせたり、サーバーにデータを直接送信すること <br>b) *自動化* データをポーリングしたりユーザーの操作なしにリクエストを送ったりすることで、サーバーに不要な負荷をかけたりXIVLancherの使用が運営側に発覚すること。

私達はこのガイドラインにより、ゲームの利便性を向上させるための__自由__をプラグイン開発者に与える一方で、他のプラットフォームのプレイヤーに対して__不当な優位性__を与えるようなプラグインを禁止していると考えています。

## 質問があれば

[FAQを確認してください。](https://goatcorp.github.io/faq/) 必要なものが見つかるかもしれません。<br>私たちのDiscord [https://discord.gg/3NMcUV5](https://discord.gg/3NMcUV5) に参加して、信じられないほど親切なモデレーターに質問することもできます。

<br>
<br>

## 免責事項
私の作品全てと同じように、このソフトウェアはスクウェア・エニックスの利用規約に抵触します。私は可能な限り検出できないようにしていますし、私が知る限りこのソフトウェアを使用してトラブルになった人はいませんが、トラブルになる可能性は常にあります。

##### Final Fantasy XIV © 2010-2021 SQUARE ENIX CO., LTD. All Rights Reserved. We are not affiliated with SQUARE ENIX CO., LTD. in any way.
