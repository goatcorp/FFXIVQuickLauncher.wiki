# XIVLauncher [![Actions Status](https://img.shields.io/github/workflow/status/goatcorp/FFXIVQuickLauncher/Build%20XIVLauncher)](https://github.com/goaaats/FFXIVQuickLauncher/actions) [![Discord](https://discordapp.com/api/guilds/581875019861328007/widget.png?style=shield)](https://discord.gg/3NMcUV5) [![Crowdin](https://badges.crowdin.net/ffxivquicklauncher/localized.svg)](https://crowdin.com/project/ffxivquicklauncher) [![GitHub toutes versions](https://img.shields.io/github/downloads/goatcorp/FFXIVQuickLauncher/total)](https://github.com/goatcorp/FFXIVQuickLauncher/releases/latest) [![GitHub release (dernière à date)](https://img.shields.io/github/v/release/goatcorp/FFXIVQuickLauncher)](https://github.com/goatcorp/FFXIVQuickLauncher/releases/latest) <a href="https://github.com/goatcorp/FFXIVQuickLauncher/releases"><img src="https://github.com/goatcorp/FFXIVQuickLauncher/raw/master/src/XIVLauncher/Resources/logo.png" alt="Logo XL" width="100" align="right"/></a>

Lire en : [日本語](https://github.com/goatcorp/FFXIVQuickLauncher/wiki/Info-(Japanese)) | [Français](https://github.com/goatcorp/FFXIVQuickLauncher/wiki/Info-(French)) | [Deutsch](https://github.com/goatcorp/FFXIVQuickLauncher/wiki/Info-(German)) | [Español](https://github.com/goatcorp/FFXIVQuickLauncher/wiki/Info-(Spanish)) | [简体中文](https://github.com/goatcorp/FFXIVQuickLauncher/wiki/Info-(Chinese-Simplified)) | [繁體中文](https://github.com/goatcorp/FFXIVQuickLauncher/wiki/Info-(Chinese-Traditional)) | [한국어](https://github.com/goatcorp/FFXIVQuickLauncher/wiki/Info-(Korean)) | [Italiano](https://github.com/goatcorp/FFXIVQuickLauncher/wiki/Info-(Italian))

XIVLauncher (abrégé XL) est un lanceur plus rapide pour Final Fantasy XIV, avec divers ajouts et améliorations disponibles pour le jeu !

<p align="center">
  <a href="https://github.com/goatcorp/FFXIVQuickLauncher/releases">
    <img src="https://raw.githubusercontent.com/goatcorp/FFXIVQuickLauncher/master/misc/screenshot.png" alt="drawing" width="500"/>
  </a>
</p>

## Pourquoi ?

Le lanceur FFXIV original est lent et ne peut pas enregistrer votre mot de passe. Ce projet vise à résoudre ces problèmes et à ajouter des nouvelles fonctions QoL (qualité de vie), telles que :

* Connexion automatique
* Mise à jour rapide
* Discord Rich Presence
* Consultation rapide des prix du marché dans le jeu
* Filtrage du chat
* Connexion entre le chat et Discord
* Notifications Discord pour l'outil de mission, ventes de servants, etc.

## Comment installer le launcher

[Téléchargez le dernier "Setup.exe" à partir de la page releases](https://github.com/goatcorp/FFXIVQuickLauncher/releases/latest) puis exécutez-le. XIVLauncher démarrera et sera installé dans votre menu de démarrage. Pour désinstaller, vous pouvez utiliser le menu de désinstallation de programmes de Windows ou faire un clic droit sur XIVLauncher dans votre menu de démarrage.

⚠ <b>Attention !</b> Si des problèmes surviennent durant l'installation ou si le lanceur ne fonctionne pas correctement, <b>vérifiez d'abord votre antivirus</b>, et créez une exception pour XIVLauncher. Beaucoup d'antivirus reconnaissent à tort XIVLauncher comme un virus. Vous pouvez vérifier la sûreté du fichier sur VirusTotal. Si vous avez besoin d'aide, veuillez [consulter la FAQ](https://goatcorp.github.io/faq/xl_troubleshooting#q-how-do-i-whitelist-xivlauncher-and-dalamud-so-my-antivirus-leaves-them-alone) ou nous rejoindre sur Discord.

## Comment installer des plugins
XIVLauncher prends en charge l'installation de __plugins/addons__ en jeu, créés par des __développeurs tiers__.

En jeu, ouvrez le menu système en appuyant sur Échap, puis sélectionnez "Dalamud Plugins" à partir de là. Vous pouvez également utiliser la commande `/xlplugins` dans le chat.<br>Si la commande n'est pas reconnue, ou si les options n'apparaissent pas, assurez-vous que l'addon en jeu est activée dans les paramètres du launcher.

## Besoin d'aide ?
[Veuillez consulter notre FAQ](https://goatcorp.github.io/faq/), vous pourriez y trouver ce que vous cherchez.<br>Vous pouvez aussi rejoindre notre discord [https://discord.gg/3NMcUV5](https://discord.gg/3NMcUV5) et demander à notre communauté incroyablement avenante.

## XIVLauncher est il sûr d'utilisation ?
Nous avons déployé beaucoup d'efforts pour garantir que XIVLauncher puisse être utilisé par quiconque sans danger.<br>Veuillez consulter notre [paragraphe de la FAQ](https://goatcorp.github.io/faq/xl_troubleshooting#q-are-xivlauncher-dalamud-and-dalamud-plugins-safe-to-use) sur le sujet, si vous voulez en savoir plus.

<br>
<br>

## API du plugin

XIVLauncher vous permet d'utiliser des plugins créés par la communauté pour améliorer votre expérience de jeu. Vous pouvez en consulter une liste sur [cette page](https://goatcorp.github.io/DalamudPlugins/plugins). <br>Pour créer vos propres plugins pour XIVLauncher, consultez la [documentation API](https://goatcorp.github.io/Dalamud/api/index.html) ainsi que le [plugin exemple](https://github.com/goatcorp/SamplePlugin).

Si vous souhaitez contribuer à l'API elle-même, vous pouvez y accéder [ici](https://github.com/goatcorp/Dalamud).<br> Remerciements spéciaux à Mino pour la base de l'API !

### N'est-ce pas de la triche ?

Nous ne le pensons pas - notre directive officielle pour les plugins est la suivante :<br>

Assurez-vous que votre plugin n’interagisse pas avec les serveurs de jeu d'une manière... <br>a) *hors de la spécification*, par exemple autoriser le joueur à interagir avec le jeu, ou soumettre des données au serveur d'une façon qui serait anormale ou impossible pour un joueur PC ou PS4. <br>b) *automatique*, par exemple de la prospection de données ou la réalisation de requêtes sans interaction directe du joueur, qui pourrait créer une charge non désirée sur le serveur, ou révéler que XIVLauncher est utilisé. <br>c) qui *contourne les options payantes*, comme toute tentative de lever la restriction sur les emotes payantes de la station mog.

Nous pensons que cela offre aux développeurs la __liberté d'améliorer les fonctionnalités du jeu__ (Impossible à faire pour SquareEnix), tout en interdisant les plugins qui donneraient des __avantages injustes par rapport aux joueurs d'autres plateformes__.

<br>
<br>

## Clause de non-responsabilité
XIVLauncher n'est pas en accord avec les Termes de Service de Square Enix. Nous faisons de notre mieux pour le rendre sûr d'utilisation, et à notre connaissance, personne n'a eu de problèmes pour avoir utilisé XIVLauncher, mais sachez que cela reste une possibilité.<br>Vous pouvez lire le [paragraphe de la FAQ](https://goatcorp.github.io/faq/xl_troubleshooting#q-are-xivlauncher-dalamud-and-dalamud-plugins-safe-to-use) sur le sujet si vous voulez en savoir plus.

##### Final Fantasy XIV © 2010-2021 SQUARE ENIX CO., LTD. Tous droits réservés. Nous ne sommes pas affiliés à SQUARE ENIX CO., LTD. de quelque manière que ce soit.
