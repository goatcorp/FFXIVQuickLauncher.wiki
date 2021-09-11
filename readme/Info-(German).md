# XIVLauncher [![Actions Status](https://img.shields.io/github/workflow/status/goatcorp/FFXIVQuickLauncher/Build%20XIVLauncher)](https://github.com/goaaats/FFXIVQuickLauncher/actions) [![Discord](https://discordapp.com/api/guilds/581875019861328007/widget.png?style=shield)](https://discord.gg/3NMcUV5) [![Crowdin](https://badges.crowdin.net/ffxivquicklauncher/localized.svg)](https://crowdin.com/project/ffxivquicklauncher) [![GitHub-Veröffentlichungen](https://img.shields.io/github/downloads/goatcorp/FFXIVQuickLauncher/total)](https://github.com/goatcorp/FFXIVQuickLauncher/releases/latest) [![GitHub Release (neueste nach Datum)](https://img.shields.io/github/v/release/goatcorp/FFXIVQuickLauncher)](https://github.com/goatcorp/FFXIVQuickLauncher/releases/latest) <a href="https://github.com/goatcorp/FFXIVQuickLauncher/releases"><img src="https://github.com/goatcorp/FFXIVQuickLauncher/raw/master/src/XIVLauncher/Resources/logo.png" alt="XL-Logo" width="100" align="right"/></a>

Read in: [日本語](https://github.com/goatcorp/FFXIVQuickLauncher/wiki/Info-(Japanese)) | [Français](https://github.com/goatcorp/FFXIVQuickLauncher/wiki/Info-(French)) | [Deutsch](https://github.com/goatcorp/FFXIVQuickLauncher/wiki/Info-(German)) | [Español](https://github.com/goatcorp/FFXIVQuickLauncher/wiki/Info-(Spanish)) | [简体中文](https://github.com/goatcorp/FFXIVQuickLauncher/wiki/Info-(Chinese-Simplified)) | [繁體中文](https://github.com/goatcorp/FFXIVQuickLauncher/wiki/Info-(Chinese-Traditional)) | [한국어](https://github.com/goatcorp/FFXIVQuickLauncher/wiki/Info-(Korean)) | [Italiano](https://github.com/goatcorp/FFXIVQuickLauncher/wiki/Info-(Italian))

XIVLauncher (abgekürzt als XL) ist ein schnellerer Launcher für Final Fantasy XIV, mit verschiedenen Addons und Verbesserungen!

<p align="center">
  <a href="https://github.com/goatcorp/FFXIVQuickLauncher/releases">
    <img src="https://raw.githubusercontent.com/goatcorp/FFXIVQuickLauncher/master/misc/screenshot.png" alt="drawing" width="500"/>
  </a>
</p>

## Warum?

Der normale FFXIV-Launcher ist langsam und kann dein Passwort nicht speichern. Dieses Projekt will diese Probleme beheben und einige QoL(quality-of-life)-Features hinzufügen, die es so noch nicht gibt. Einige davon sind:

* Auto-Login
* Schnelles Patchen
* Discord Rich Presence
* Schnelle Marktbrett-Preisabfragen im Spiel
* Chat-Filterung
* Chat in Discord
* Benachrichtigungen für Inhalte, Retainer, etc.

## Wie man den Launcher installiert

[Lade die neueste "Setup.exe" von der "Releases"](https://github.com/goatcorp/FFXIVQuickLauncher/releases/latest) seite runter und starte es. XIVLauncher wird gestartet und wird in Ihrem Startmenü installiert. Zum Deinstallieren können Sie das Windows & Apps-Menü verwenden oder mit klicken der rechten Maustaste auf den XIVLauncher in Ihrem Startmenü.

⚠ <b>Achtung!</b> Falls du Probleme während der Installation hast oder der Launcher nicht richtig funktioniert, <b>prüfe zuerst dein Antivirenprogramm</b> und schalte es aus für XIVLauncher. Viele kommerzielle Antivirenprogramme erkennen XIVLauncher fälschlicherweise als einen Virus. Du kannst dir selbst vergewissern, dass alles okay ist, indem du auf VirusTotal nachschaust. Wenn du dabei Hilfe brauchst, überprüfe bitte [unsere FAQ](https://goatcorp.github.io/faq/xl_troubleshooting#q-how-do-i-whitelist-xivlauncher-and-dalamud-so-my-antivirus-leaves-them-alone) oder besuche unseren Discord Channel.

## Wie man Plugins installiert
XIVLauncher unterstützt die Installation von __Plugins/Addons__ von __Drittanbieterentwicklern__ im Spiel.

Öffnen das Systemmenü im Spiel durch Drücken von Escape, und wählen dann "Dalamud Plugins" von dort aus. Du kannst auch den `/xlplugins`-Befehl im Chat verwenden.<br>Falls der Befehl nicht gefunden wird oder die Optionen nicht angezeigt werden, stelle sicher, dass das In-Game-Addon in den Launcher-Einstellungen aktiviert ist.

## Brauchst du Hilfe?
[Bitte schaue dir unsere ausführliche FAQ](https://goatcorp.github.io/faq/) an, vielleicht findest du dort, was du brauchst.<br>Du kannst auch unserem Discord unter [https://discord.gg/3NMcUV5](https://discord.gg/3NMcUV5) beitreten und unsere tolle Community fragen.

## Ist XIVLauncher sicher?
Wir tun unser Bestes, um die Verwendung von XIVLauncher für alle sicher zu machen. <br>Du kannst unseren [FAQ Eintrag](https://goatcorp.github.io/faq/xl_troubleshooting#q-are-xivlauncher-dalamud-and-dalamud-plugins-safe-to-use) zu diesem Thema lesen, falls du mehr wissen möchtest.

<br>
<br>

## Plugin API

XIVLauncher erlaubt es dir, viele von der Community erstellte Plugins zu nutzen, die deine Erfahrung im Spiel verbessern können. Du kannst dir sie auf [dieser Seite](https://goatcorp.github.io/DalamudPlugins/plugins) anschauen. <br>Um eigene In-Game-Plugins für XIVLauncher zu erstellen, schaue dir die [API-Dokumentation](https://goatcorp.github.io/Dalamud/api/index.html) und das [Beispiel-Plugin](https://github.com/goatcorp/SamplePlugin) an.

Falls du zur eigentlichen Plugin-API beitragen möchtest, kannst du sie dir [hier](https://github.com/goatcorp/Dalamud) anschauen.<br>Liebe Grüße an Mino für die Basis der API!

### Ist das cheaten?

Wir denken das nicht - unsere offizielle Richtlinie für Plugins auf diesem Launcher ist folgende:<br>

Achte darauf, dass dein Plugin nicht so mit den Spielservern interagiert, dass es... <br>a) *außerhalb der Spezifikation ist*, z. B. es den Spielern zu ermöglichen, Dinge zu tun oder Daten an den Server zu übermitteln, die auf normalen Wegen oder von einem normalen Spieler auf PC oder PS4 nicht möglich wären. <br>b) *automatisch ist*, wie beim Abfragen oder Anfragen von Daten ohne direkte Interaktion vom Benutzer, die unerwünschte Last auf dem Server erzeugen oder verraten könnten, dass XIVLauncher verwendet wird. <br>c) *Paywalls umgeht*, also Dinge kostenlos ermöglicht, die normalerweise nur durch eine Zahlung möglich wären.

Wir haben den Eindruck, dass dies Entwicklern die __Freiheit bietet, die Funktionalität des Spiels zu verbessern__ auf eine Weise, die SE nicht kann, während es Plugins offiziell verbietet, die __unfaire Vorteile im Gegensatz zu Spielern auf anderen Plattformen verschaffen könnten__.

<br>
<br>

## Haftungsausschluss
XIVLauncher ist gegen die Square Enix ToS. Wir tun unser Bestes, um die Verwendung von XIVLauncher für alle sicher zu machen. Niemand hatte, soweit wir es wissen, jemals Probleme mit Square Enix wegen der Verwendung von XIVLauncher, aber bitte beachte, dass es eine Möglichkeit ist.<br>Du kannst unseren [FAQ Eintrag](https://goatcorp.github.io/faq/xl_troubleshooting#q-are-xivlauncher-dalamud-and-dalamud-plugins-safe-to-use) zu diesem Thema lesen, falls du mehr wissen möchtest.

##### Final Fantasy XIV © 2010-2021 SQUARE ENIX CO., LTD.  Alle Rechte vorbehalten.  Wir sind nicht mit SQUARE ENIX CO., LTD. verbunden. In irgendeiner Weise.
