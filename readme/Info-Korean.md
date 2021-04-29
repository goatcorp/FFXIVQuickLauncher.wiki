# XIVLauncher [![Actions Status](https://img.shields.io/github/workflow/status/goatcorp/FFXIVQuickLauncher/Build%20XIVLauncher)](https://github.com/goaaats/FFXIVQuickLauncher/actions) [![Discord Shield](https://discordapp.com/api/guilds/581875019861328007/widget.png?style=shield)](https://discord.gg/3NMcUV5) [![Crowdin](https://badges.crowdin.net/ffxivquicklauncher/localized.svg)](https://crowdin.com/project/ffxivquicklauncher) [![GitHub all releases](https://img.shields.io/github/downloads/goatcorp/FFXIVQuickLauncher/total)](https://github.com/goatcorp/FFXIVQuickLauncher/releases/latest) [![GitHub release (latest by date)](https://img.shields.io/github/v/release/goatcorp/FFXIVQuickLauncher)](https://github.com/goatcorp/FFXIVQuickLauncher/releases/latest) <a href="https://github.com/goatcorp/FFXIVQuickLauncher/releases"><img src="https://github.com/goatcorp/FFXIVQuickLauncher/raw/master/XIVLauncher/Resources/logo.png" alt="XL logo" width="100" align="right"/></a>

XIVLauncher(줄여서 XL)는 Final Fantasy XIV를 위한 다양한 애드온과 개선을 제공하는 보다 빠른 런처입니다!

<p align="center">
  <a href="https://github.com/goatcorp/FFXIVQuickLauncher/releases">
    <img src="https://i.imgur.com/jxqlaAY.png" alt="drawing" width="500"/>
  </a>
</p>

## 왜 XIVLauncher인가?

오리지널 FF14 런처는 느린데다 못생기고 심지어 비밀번호 저장도 안됩니다. 이 프로젝트는 그런 걸 개선하고 게임 플레이의 질을 높일 수 있는 전에 없던 다음과 같은 기능을 추가합니다.

* 자동 로그인
* 빠른 패치
* 디스코드 Rich Presence
* 신속한 장터 가격 체크
* 채팅 필터
* 디스코드와의 채팅 브릿지
* 매칭이나 집사의 아이템 판매에 대한 디스코드 알림 등등...

설정 페이지를 참고하고 인게임에서 /xlhelp 명령어를 통해 가능한 명령어를 확인하십시오.

## 설치 방법

[최신 "Setup.exe" 파일](https://github.com/goatcorp/FFXIVQuickLauncher/releases/latest)을 릴리즈 페이지에서 다운받고 실행하십시오. XIVLauncher가 실행되고 시작 메뉴에 추가될 것입니다. 제거하려면, 제어판의 프로그램 추가/제거에서 제거할 수도 있고 시작 메뉴에서 XIVLauncher를 우클릭 하여 제거할 수도 있습니다.

⚠ <b>주의!</b> 설치 중에 에러가 발생했거나 런처가 정상적으로 실행되지 않을 경우 반드시 먼저 <b>백신을 확인</b>하고 XIVLauncher의 설치를 위해 비활성화 하십시오. 많은 백신 프로그램들은 XIVLauncher를 바이러스로 오진합니다. VirusTotal에서 바이러스 유무를 확인할 수 있습니다. 만약 위와 관련해 도움이 필요할 경우 [FAQ를 확인](https://goatcorp.github.io/faq/xl_troubleshooting#q-how-do-i-whitelist-xivlauncher-and-dalamud-so-my-antivirus-leaves-them-alone)하거나 저희 디스코드 채널로 오십시오.

## 플러그인 API

XIVLauncher는 게임 플레이를 향상 시킬 수 있는 많은 유저 제작 플러그인을 사용할 수 있게 해줍니다. 플러그인 목록을 확인하려면 [여기](https://goatcorp.github.io/DalamudPlugins/plugins)를 확인하십시오. <br>당신만의 XIVLauncher 플러그인을 만들고 싶다면, [API Documentation](https://goatcorp.github.io/Dalamud/api/index.html)과 [샘플 플러그인](https://github.com/goatcorp/SamplePlugin)을 확인하십시오.

만약 플러그인 API에 기여하고 싶다면 [여기](https://github.com/goatcorp/Dalamud)를 확인하십시오.<br>Mino의 후킹 베이스에 정말 감사드립니다!

### 해킹같은건 아닌가요?

저흰 그렇게 생각하지 않습니다. 런처의 플러그인에 대한 저희의 가이드 라인은 다음과 같습니다.<br>

플러그인이 다음과 같은 방법으로 게임 서버와 직접 통신하지 않도록 해야 합니다. <br>a) *outside of specification*, PC 또는 PS4 상에서 일반 플레이어로서는 불가능한, 또는 비정상적인 방법으로 서버에 직접 데이터를 전송하는 것. <br>b) *automatic*, 유저로부터의 직접적인 상호작용 없이 데이터를 폴링하거나 요청을 생성하여 서버에 불필요한 부하를 주거나 XIVLauncher가 사용중이라는 것을 알리는 것.

우리는 개발자들에게 __다른 플랫폼의 플레이어에 대한 불공정한 이점__을 줄 수 있는 플러그인을 공식적으로 허용하지 않으면서 스퀘어 에닉스가 할 수 없는 방법으로 __게임의 기능을 개선할 자유__를 제공한다고 생각합니다.

## 질문이 있으신가요?

[FAQ를 확인하십시오](https://goatcorp.github.io/faq/), 괜찮은 답을 찾을 수 있을 겁니다.<br>다음 링크를 통해 저희 디스코드에 접속하여 저희의 관리팀에 질문하세요. [https://discord.gg/3NMcUV5](https://discord.gg/3NMcUV5)

<br>
<br>

## 고지 사항
제 프로그램이 대체로 그렇듯이, XIVLauncher는 스퀘어 에닉스의 약관에 부합하지 않습니다. 저는 런처를 최대한 감지가 불가능 하게 만들었고 제가 아는 한에서는 아무도 런처를 사용함으로써 문제에 휘말리지 않았습니다. 하지만 완전히 안전하다고는 할 수 없습니다.

##### Final Fantasy XIV © 2010-2021 SQUARE ENIX CO., LTD. All Rights Reserved. We are not affiliated with SQUARE ENIX CO., LTD. in any way.
