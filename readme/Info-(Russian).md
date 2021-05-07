# XIVLauncher [![Статус действий](https://img.shields.io/github/workflow/status/goatcorp/FFXIVQuickLauncher/Build%20XIVLauncher)](https://github.com/goaaats/FFXIVQuickLauncher/actions) [![Щит Discord](https://discordapp.com/api/guilds/581875019861328007/widget.png?style=shield)](https://discord.gg/3NMcUV5) [![Crowdin](https://badges.crowdin.net/ffxivquicklauncher/localized.svg)](https://crowdin.com/project/ffxivquicklauncher) [![GitHub все релизы](https://img.shields.io/github/downloads/goatcorp/FFXIVQuickLauncher/total)](https://github.com/goatcorp/FFXIVQuickLauncher/releases/latest) [![GitHub релиз (последний по дате)](https://img.shields.io/github/v/release/goatcorp/FFXIVQuickLauncher)](https://github.com/goatcorp/FFXIVQuickLauncher/releases/latest) <a href="https://github.com/goatcorp/FFXIVQuickLauncher/releases"><img src="https://github.com/goatcorp/FFXIVQuickLauncher/raw/master/XIVLauncher/Resources/logo.png" alt="Логотип XL" width="100" align="right"/></a>

XIV Launcher (сокращенно XL) - это более быстрый лаунчер для Final Fantasy XIV с различными доступными дополнениями и улучшениями для игры!

<p align="center">
  <a href="https://github.com/goatcorp/FFXIVQuickLauncher/releases">
    <img src="https://i.imgur.com/jxqlaAY.png" alt="рисование" width="500"/>
  </a>
</p>

## Почему?

Оригинальный лаунчер FFXIV медленный, скучный, довольно некрасивый и не может сохранять Ваш пароль. Этот проект направлен на то, чтобы исправить это и добавить в игру некоторые функции QoL, которых раньше не было, такие как:

* Автоматическая авторизация
* Быстрое исправление
* Большой онлайн в Discord
* Быстрая проверка цен на игровом рынке
* Фильтрация чата
* Связь с чатом Discord
* Уведомления в Discord об обязанностях, гонорарах и т.д.

Проверьте страницу настроек и используйте внутриигровую команду /xlhelp, чтобы просмотреть доступные команды.

## Инструкция по установке

[Скачайте последнюю версию "Setup.exe" со страницы релизов](https://github.com/goatcorp/FFXIVQuickLauncher/releases/latest) и запустите его. XIVLauncher запустится и будет установлен в меню "Пуск". Для удаления Вы можете воспользоваться меню "Программы и компоненты Windows" или щелкнуть правой кнопкой мыши по XIVLauncher в меню "Пуск".

⚠ <b>Внимание!</b> Если вы получаете ошибки во время установки или если программа запуска работает неправильно, сначала <b>проверьте свой антивирус</b> и отключите его для XIVLauncher. Многие коммерческие антивирусные программы обнаруживают XIVLauncher, вызывая ложное срабатывание. Вы можете проверить это сами на VirusTotal. Если Вам нужна помощь с этим, пожалуйста, [ознакомьтесь с нашим FAQ](https://goatcorp.github.io/faq/xl_troubleshooting#q-how-do-i-whitelist-xivlauncher-and-dalamud-so-my-antivirus-leaves-them-alone) или присоединитесь к нашему Discord-каналу.

## Плагин API

XIVLauncher позволяет использовать множество плагинов, созданных сообществом, которые улучшают вашу игру. Пожалуйста, перейдите на [этот сайт](https://goatcorp.github.io/DalamudPlugins/plugins) для получения списка этих плагинов. <br>Чтобы создать свои собственные внутриигровые плагины для XIVLauncher, ознакомьтесь с [документацией по API](https://goatcorp.github.io/Dalamud/api/index.html) и [образцом плагина](https://github.com/goatcorp/SamplePlugin).

Если вы хотите внести свой вклад в сам плагин API, вы можете проверить его [здесь](https://github.com/goatcorp/Dalamud).<br>Особая благодарность Mino за его базу подключений!

### Разве это не мошенничество?

Мы так не думаем - наше официальное руководство по плагинам в этом лаунчере таково:<br>

Убедитесь, что ваш плагин не взаимодействует напрямую с игровыми серверами таким образом, чтобы... <br>а) *вне спецификации*, например, позволяя игроку делать что-то или отправлять данные на сервер, что это было бы невозможно обычными средствами или обычным игроком на ПК или PS4. <br>б) *автоматически*, например, при опросе данных или выполнении запросов без прямого взаимодействия с пользователем, что может создать нежелательную нагрузку на сервер или выдать информацию об использовании XIVLauncher.

Мы считаем, что это дает разработчикам __свободу в улучшении функциональности игры__ способами, непозволительными для SE, в то же время, официально запрещая плагины, которые могут дать __несправедливые преимущества перед игроками на других платформах__.

## Есть вопросы?

[Пожалуйста, ознакомьтесь с FAQ](https://goatcorp.github.io/faq/), Вы можете найти там то, что Вам нужно.<br>Вы также можете присоединиться к нашему Discord: [https://discord.gg/3NMcUV5](https://discord.gg/3NMcUV5) и спросить нашу невероятно приветливую команду модераторов.

<br>
<br>

## Оговорка
Как и все мои материалы, технически это не соответствует требованиям Square Enix TOS - я старался сделать его как можно более незаметным, и, насколько мне известно, никто не попадал в неприятности из-за его использования, но это всегда может быть возможно.

##### Final Fantasy XIV © 2010-2021 SQUARE ENIX CO., LTD. Все права защищены. Мы не связаны со SQUARE ENIX CO., LTD. никоим образом.
