# XIVLauncher [![Actions Status](https://img.shields.io/github/workflow/status/goatcorp/FFXIVQuickLauncher/Build%20XIVLauncher)](https://github.com/goaaats/FFXIVQuickLauncher/actions) [![Discord Shield](https://discordapp.com/api/guilds/581875019861328007/widget.png?style=shield)](https://discord.gg/3NMcUV5) [![Crowdin](https://badges.crowdin.net/ffxivquicklauncher/localized.svg)](https://crowdin.com/project/ffxivquicklauncher) [![GitHub all releases](https://img.shields.io/github/downloads/goatcorp/FFXIVQuickLauncher/total)](https://github.com/goatcorp/FFXIVQuickLauncher/releases/latest) [![GitHub release (latest by date)](https://img.shields.io/github/v/release/goatcorp/FFXIVQuickLauncher)](https://github.com/goatcorp/FFXIVQuickLauncher/releases/latest) <a href="https://github.com/goatcorp/FFXIVQuickLauncher/releases"><img src="https://github.com/goatcorp/FFXIVQuickLauncher/raw/master/src/XIVLauncher/Resources/logo.png" alt="XL logo" width="100" align="right"/></a>

Read in: [日本語](https://github.com/goatcorp/FFXIVQuickLauncher/wiki/Info-(Japanese)) | [Français](https://github.com/goatcorp/FFXIVQuickLauncher/wiki/Info-(French)) | [Deutsch](https://github.com/goatcorp/FFXIVQuickLauncher/wiki/Info-(German)) | [Español](https://github.com/goatcorp/FFXIVQuickLauncher/wiki/Info-(Spanish)) | [简体中文](https://github.com/goatcorp/FFXIVQuickLauncher/wiki/Info-(Chinese-Simplified)) | [繁體中文](https://github.com/goatcorp/FFXIVQuickLauncher/wiki/Info-(Chinese-Traditional)) | [한국어](https://github.com/goatcorp/FFXIVQuickLauncher/wiki/Info-(Korean)) | [Italiano](https://github.com/goatcorp/FFXIVQuickLauncher/wiki/Info-(Italian))<8>Português Brasileiro</8>

XIVLauncher (abreviado como XL) é um launcher mais rápido para o Fantasy XIV, com vários addons e aprimoramentos disponíveis para o jogo!

<p align="center">
  <a href="https://github.com/goatcorp/FFXIVQuickLauncher/releases">
    <img src="https://raw.githubusercontent.com/goatcorp/FFXIVQuickLauncher/master/misc/screenshot.png" alt="drawing" width="500"/>
  </a>
</p>

## Por quê?

O launcher original do FFXIV é lento e não pode salvar sua senha. Este projeto visa corrigir isso e adicionar alguns recursos de QoL (Qualidade de Vida) ao jogo, como:

* Login Automático
* Aplicação de atualizações rápida
* Rich Presence do Discord
* Verificações rápidas de preços no Market Board
* Filtragem de chat
* Ponte do chat para o Discord
* Notificações no Discord para duties, vendas pelo retainer, etc.

## Como instalar o launcher

[Baixe a última versão do "Setup.exe" da página de releases](https://github.com/goatcorp/FFXIVQuickLauncher/releases/latest) e execute-o. XIVLauncher iniciará e será instalado no seu menu Iniciar. Para desinstalar, você pode usar o menu Aplicativos & recursos do Windows ou clicar com o botão direito no XIVLauncher no menu Iniciar.

⚠ <b>Atenção!</b> Se ocorrerem erros durante a instalação ou se o launcher não funcionar corretamente, certifique-se de <b>verificar seu antivírus</b> e adicionar o XIVLauncher às exceções. Muitos antivirus comerciais detectam o XIVLauncher como falso-positivo. Você pode verificar o XIVLauncher por si mesmo no VirusTotal. Se você precisar de alguma ajuda para isso, favor [checar nossa FAQ](https://goatcorp.github.io/faq/xl_troubleshooting#q-how-do-i-whitelist-xivlauncher-and-dalamud-so-my-antivirus-leaves-them-alone) ou tornar-se membro nosso canal no Discord.

## Como instalar plugins
XIVLauncher suporta a instalação de __plugins/addons__ feitos por __desenvolvedores terceiros__ dentro do jogo.

Abra o menu de sistema in-game pressionando esc, e depois selecione "Dalamud Plugins" a partir de lá. Você também pode usar o comando `/xlplugins` no chat.<br>Se o comando não for encontrado ou as opções não aparecerem, certifique-se de que a extensão in-game esteja ativada nas configurações do launcher.

## Precisa de ajuda?
[Por favor, leia nossa página de FAQ](https://goatcorp.github.io/faq/). Você pode encontrar a solução que precisa lá.<br>Você também pode se juntar ao nosso Discord em [https://discord.gg/3NMcUV5](https://discord.gg/3NMcUV5) e perguntar à nossa comunidade incrívelmente acessível.

## O XIVLauncher é seguro para usar?
Nós nos esforçamos muito para garantir que o XIVLauncher seja seguro de uso para todos.<br>Por favor, leia nossa [Entrada de FAQ](https://goatcorp.github.io/faq/xl_troubleshooting#q-are-xivlauncher-dalamud-and-dalamud-plugins-safe-to-use) sobre este assunto se você quiser saber mais.

<br>
<br>

## API de Plugins

O XIVLauncher permite a utilização de muitos plugins criados pela comunidade que melhoram seu jogo. Por favor, verifique [este site](https://goatcorp.github.io/DalamudPlugins/plugins) para obter uma lista deles. <br>Para criar seus próprios plugins de jogo para XIVLauncher, confira a [documentação da API](https://goatcorp.github.io/Dalamud/api/index.html) e a [amostra de plugin](https://github.com/goatcorp/SamplePlugin).

Se você quer contribuir para a própria API de plugins, você pode acessar [aqui](https://github.com/goatcorp/Dalamud).<br>Agradecimentos especiais ao Mino pela sua base de hooking!

### Isto é trapacear?

Não pensamos assim - nossa diretriz oficial para plugins neste launcher é a seguinte:<br>

Certifique-se de que seu plugin não interage diretamente com os servidores do jogo de uma maneira que seja... <br>a) *fora das especificações*, como permitir que o jogador faça coisas ou envie dados para o servidor que não seriam possíveis por meios normais ou por um jogador normal no PC ou no PS4. <br>b) *automática,*, como na sondagem de dados ou na realização de requests sem interação direta do usuário, o que poderia criar carga indesejada no servidor ou fazê-lo notar que o XIVLauncher está sendo usado. <br>c) *contornar acesso a conteúdo pago*, tal como em quaisquer tentativas de contornar as restrições que exigem a compra de algum conteúdo para que tal recurso de jogo seja liberado, como permitir o acesso aos emotes à venda na mogstation.

Sentimos que isso oferece aos desenvolvedores a __liberdade para melhorar a funcionalidade do jogo__ de maneiras que a SE não consegue, ao mesmo tempo que oficialmente impede plugins que podem dar __vantagens injustas sobre jogadores em outras plataformas__.

<br>
<br>

## Aviso Legal
XIVLauncher não se alinha aos Termos de Uso da Square-Enix. Fazemos nosso melhor para tornar seguro o seu uso para todos, e para o nosso conhecimento, ninguém teve problemas ao usar o XIVLauncher, mas esteja ciente de que isso é uma possibilidade.<br>Você pode ler mais em nossa [FAQ](https://goatcorp.github.io/faq/xl_troubleshooting#q-are-xivlauncher-dalamud-and-dalamud-plugins-safe-to-use) sobre este assunto se quiser saber mais.

##### Final Fantasy XIV © 2010-2021 SQUARE ENIX CO., LTD. Todos os direitos reservados. Nós não somos afiliados à SQUARE ENIX CO., LTD. de forma alguma.
