# XIVLauncher [![Actions Status](https://img.shields.io/github/workflow/status/goatcorp/FFXIVQuickLauncher/Build%20XIVLauncher)](https://github.com/goaaats/FFXIVQuickLauncher/actions) [![Discord Shield](https://discordapp.com/api/guilds/581875019861328007/widget.png?style=shield)](https://discord.gg/3NMcUV5) [![Crowdin](https://badges.crowdin.net/ffxivquicklauncher/localized.svg)](https://crowdin.com/project/ffxivquicklauncher) [![GitHub all releases](https://img.shields.io/github/downloads/goatcorp/FFXIVQuickLauncher/total)](https://github.com/goatcorp/FFXIVQuickLauncher/releases/latest) [![GitHub release (latest by date)](https://img.shields.io/github/v/release/goatcorp/FFXIVQuickLauncher)](https://github.com/goatcorp/FFXIVQuickLauncher/releases/latest) <a href="https://github.com/goatcorp/FFXIVQuickLauncher/releases"><img src="https://github.com/goatcorp/FFXIVQuickLauncher/raw/master/XIVLauncher/Resources/logo.png" alt="Logo XL" width="100" align="right"/></a>

XIVLauncher (abrégé XL) est un lanceur plus rapide pour Final Fantasy XIV, avec divers ajouts et améliorations disponibles pour le jeu !

<p align="center">
  <a href="https://github.com/goatcorp/FFXIVQuickLauncher/releases">
    <img src="https://i.imgur.com/jxqlaAY.png" alt="Affichage" width="500"/>
  </a>
</p>

## Pourquoi ?

Le lanceur FFXIV original est lent, fastidieux, un peu moche et ne peut pas enregistrer votre mot de passe. Ce projet vise à résoudre ces problèmes et à ajouter quelques nouvelles fonctions QoL (qualité de vie), telles que :

* Connexion automatique
* Mise à jour rapide
* Discord Rich Presence
* Consultation rapide des prix du marché dans le jeu
* Filtrage du chat
* Connexion entre le chat et Discord
* Notifications Discord pour l'outil de mission, ventes de servants, etc.

Vérifiez les paramètres et utilisez la commande /xlhelp dans le jeu pour voir les commandes disponibles.

## Comment installer

[Téléchargez le dernier "Setup.exe" à partir de la page releases](https://github.com/goatcorp/FFXIVQuickLauncher/releases/latest) puis exécutez-le. XIVLauncher démarrera et sera installé dans votre menu de démarrage. Pour désinstaller, vous pouvez utiliser le menu de désinstallation de programmes de Windows ou faire un clic droit sur XIVLauncher dans votre menu de démarrage.

⚠ <b>Attention!</b> If you receive errors during the installation or if the launcher doesn't work correctly, make sure to <b>check your antivirus</b> first and disable it for XIVLauncher. Many commercial antivirus programs detect XIVLauncher as a false positive. You can check for yourself on VirusTotal. If you need any help with this, please [check our FAQ](https://goatcorp.github.io/faq/xl_troubleshooting#q-how-do-i-whitelist-xivlauncher-and-dalamud-so-my-antivirus-leaves-them-alone) or join our Discord channel.

## API du plugin

XIVLauncher lets you use many community-created plugins that improve your game. Please check [this site](https://goatcorp.github.io/DalamudPlugins/plugins) for a list of them. <br>To make your own in-game plugins for XIVLauncher, check out the [API documentation](https://goatcorp.github.io/Dalamud/api/index.html) and the [sample plugin](https://github.com/goatcorp/SamplePlugin).

If you want to contribute to the plugin API itself, you can check it out [here](https://github.com/goatcorp/Dalamud).<br>Special thanks to Mino for his hooking base!

### N'est-ce pas de la triche ?

We don't think so - our official guideline for plugins on this launcher is this:<br>

Make sure that your plugin does not directly interact with the game servers in a way that is... <br>a) *outside of specification*, as in allowing the player to do things or submit data to the server that would not be possible by normal means or by a normal player on PC or PS4. <br>b) *automatic*, as in polling data or making requests without direct interaction from the user which could create unwanted load on the server or give away that XIVLauncher is being used.

We feel like that this offers developers the __freedom to improve the game's functionality__ in ways that SE can't, while officially disallowing plugins that can give __unfair advantages over players on other platforms__.

## Des questions ?

[Please check out the FAQ](https://goatcorp.github.io/faq/), you may find what you need there.<br>You can also join our discord at [https://discord.gg/3NMcUV5](https://discord.gg/3NMcUV5) and ask our incredibly forthcoming moderator team.

<br>
<br>

## Avertissement
As with all of my stuff, this is technically not in line with Square Enix TOS - I've tried to make it as undetectable as possible and no one, as far as I know, has gotten into trouble for using this - but it always could be a possibility.

##### Final Fantasy XIV © 2010-2021 SQUARE ENIX CO., LTD. Tous droits réservés. Nous ne sommes pas affiliés à SQUARE ENIX CO., LTD. de quelque manière que ce soit.
