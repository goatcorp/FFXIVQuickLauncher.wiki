# XIVLauncher [![Estado de acciones](https://img.shields.io/github/workflow/status/goatcorp/FFXIVQuickLauncher/Build%20XIVLauncher)](https://github.com/goaaats/FXIVQuickLauncher/actions) [![Escudo de Discord](https://discordapp.com/api/guilds/581875019861328007/widget.png?style=shield)](https://discord.gg/3NMcUV5) [![Crowdin](https://badges.crowdin.net/ffxivquicklauncher/localized.svg)](https://crowdin.com/project/ffxivquicklauncher) [![GitHub, todas las versiones](https://img.shields.io/github/downloads/goatcorp/FFXIVQuickLauncher/total)](https://github.com/goatcorp/FFXIVQuickLauncher/releases/latest) [![Versión de GitHub (última por fecha)](https://img.shields.io/github/v/release/goatcorp/FFXIVQuickLauncher)](https://github.com/goatcorp/FFXIVQuickLauncher/releases/latest) <a href="https://github.com/goatcorp/FFXIVQuickLauncher/releases"><img src="https://github.com/goatcorp/FFXIVQuickLauncher/raw/master/src/XIVLauncher/Resources/logo.png" alt="XL logo" width="100" align="right"/></a>

Leer en: [日本語](https://github.com/goatcorp/FFXIVQuickLauncher/wiki/Info-(Japanese)) | [Français](https://github.com/goatcorp/FFXIVQuickLauncher/wiki/Info-(French)) | [Deutsch](https://github.com/goatcorp/FFXIVQuickLauncher/wiki/Info-(German)) | [Español](https://github.com/goatcorp/FFXIVQuickLauncher/wiki/Info-(Spanish)) | [简体中文](https://github.com/goatcorp/FFXIVQuickLauncher/wiki/Info-(Chinese-Simplified)) | [繁體中文](https://github.com/goatcorp/FFXIVQuickLauncher/wiki/Info-(Chinese-Traditional)) | [한국어](https://github.com/goatcorp/FFXIVQuickLauncher/wiki/Info-(Korean)) | [Italiano](https://github.com/goatcorp/FFXIVQuickLauncher/wiki/Info-(Italian))

XIVLauncher (abreviado como XL) es un lanzador más rápido para Final Fantasy XIV, con varios complementos disponibles y mejoras en el juego!

<p align="center">
  <a href="https://github.com/goatcorp/FFXIVQuickLauncher/releases">
    <img src="https://raw.githubusercontent.com/goatcorp/FFXIVQuickLauncher/master/misc/screenshot.png" alt="dibujo" width="500"/>
  </a>
</p>

## ¿Por qué?

El lanzador original de FFXIV es lento y no puede guardar tu contraseña. Este proyecto pretende arreglar eso y añadir algunas características QoL al juego, como:

* Auto-inicio
* Parcheo rápido
* Discord Rich Presence
* Comprobaciones rápidas de los precios de los mercados del juego
* Filtrado de chat
* Conexión entre el chat y Discord
* Notificaciones de Discord para duties, ventas de retainer, etc.

## Cómo instalar el lanzador

[Descargar el último "Setup.exe" desde la página de lanzamiento](https://github.com/goatcorp/FFXIVQuickLauncher/releases/latest) y ejecutarlo. XIVLauncher se iniciará y se instalará en tu menú de inicio. Para desinstalar, puedes utilizar el menú Programas de Windows & menú de aplicaciones o hacer clic derecho en XIVLauncher en el menú de inicio.

<b>¡Atención!</b> Si recibes errores durante la instalación o si el lanzador no funciona correctamente, asegúrate de <b>comprobar tu antivirus</b> primero, y desactivarlo para XIVLauncher. Muchos programas de antivirus comerciales detectan XIVLauncher como falso positivo. Puedes comprobarlo por ti mismo en VirusTotal. Si necesitas ayuda con esto, por favor [revisa nuestras Preguntas Frecuentes](https://goatcorp.github.io/faq/xl_troubleshooting#q-how-do-i-whitelist-xivlauncher-and-dalamud-so-my-antivirus-leaves-them-alone) o únete a nuestro canal de Discord.

## Cómo instalar plugins
XIVLauncher soporta la instalación de __plugins/addons__ hechos por __desarrolladores de terceros__ en el juego.

Abre el menú del sistema pulsando escape, y luego selecciona "Dalamud Plugins" desde allí. También puedes usar el comando `/xlplugins` en el chat.<br>Si el comando no se encuentra, o las opciones no aparecen, asegúrate de que el complemento del juego está habilitado en la configuración del lanzador.

## ¿Necesitas ayuda?
[Por favor, revisa nuestras exhaustivas Preguntas Frecuentes](https://goatcorp.github.io/faq/), puedes encontrar lo que necesitas allí.<br>También puedes unirte a nuestro discord en [https://discord.gg/3NMcUV5](https://discord.gg/3NMcUV5) y preguntar a nuestra comunidad increíblemente cercana.

## ¿Es seguro usar XIVLauncher?
Nos esforzamos mucho por garantizar que XIVLauncher sea seguro para todos.<br>Por favor, lee nuestra [entrada de FAQ](https://goatcorp.github.io/faq/xl_troubleshooting#q-are-xivlauncher-dalamud-and-dalamud-plugins-safe-to-use) sobre este asunto si deseas saber más.

<br>
<br>

## API del plugin

XIVLauncher te permite usar muchos plugins creados por la comunidad que mejoran tu juego. Por favor revisa [este sitio](https://goatcorp.github.io/DalamudPlugins/plugins) para una lista de ellos. <br>Para crear tus propios plugins dentro del juego para XIVLauncher, revisa la documentación de [API](https://goatcorp.github.io/Dalamud/api/index.html) y el [plugin de ejemplo](https://github.com/goatcorp/SamplePlugin).

Si quieres contribuir a la API del plugin en sí, puedes echarle un vistazo [aquí](https://github.com/goatcorp/Dalamud).<br>¡Un agradecimiento especial a Mino por su base de enganche!

### ¿Es esto hacer trampa?

No lo creemos - nuestra guía oficial para plugins en este lanzador es esta:<br>

Asegúrate de que tu plugin no interactúa directamente con los servidores de juego... <br>a) *fuera de la especificación*, al permitir al jugador hacer cosas o enviar datos al servidor que no sean posibles por medios normales o por un jugador normal en PC o PS4. <br>b) *automático*, como en las encuestas de datos o peticiones sin interacción directa por parte del usuario que podría crear una carga no deseada en el servidor o dar a entender que XIVLauncher está siendo usado. <br>c) *evitar pagar*, como en cualquier intento de eludir las restricciones que requieren que se compre para ser levantadas, como permitir el acceso a los emotes de la mog station.

Creemos que esto ofrece a los desarrolladores __la libertad de mejorar la funcionalidad del juego__ de maneras que SE no puede, sin permitir oficialmente plugins que pueden dar __ventajas injustas sobre los jugadores de otras plataformas__.

<br>
<br>

## Disclaimer
XIVLauncher no está acorde los términos de servicio de Square Enix. Estamos haciendo todo lo posible para que sea seguro usar para todos, y según nuestros conocimientos, nadie tuvo problemas para usar XIVLauncher. Pero por favor ten en cuenta que es una posibilidad.<br>Puedes leer nuestra [FAQ](https://goatcorp.github.io/faq/xl_troubleshooting#q-are-xivlauncher-dalamud-and-dalamud-plugins-safe-to-use) sobre este asunto si quieres saber más.

##### Final Fantasy XIV © 2010-2021 SQUARE ENIX CO., LTD. Todos los Derechos Reservados. No estamos afiliados con SQUARE ENIX CO., LTD. de ninguna manera.
