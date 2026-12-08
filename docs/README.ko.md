<div align="center">
  <img src="logo.svg" width="96" alt="BotOffice logo">
  <h1>BotOffice</h1>
  <p>당신의 AI 직원들을 아늑한 3D 사무실로. 누가 일하는지, 누가 당신의 결정을 기다리는지, 어느 그룹이 대화 중인지 한눈에 보입니다.<br>
  Bring your AI employees into a cozy 3D office — see who's working, who needs your call, and which group is talking, at a glance.</p>
  <p>
    <a href="https://botoffice.ai"><img src="https://img.shields.io/badge/공식_사이트-botoffice.ai-E63946?style=for-the-badge" alt="공식 사이트"></a>
    <a href="https://botoffice.ai/talent"><img src="https://img.shields.io/badge/인재풀-573_Bots-16130F?style=for-the-badge" alt="인재풀"></a>
    <a href="https://github.com/PandoraReads/botoffice/releases"><img src="https://img.shields.io/badge/다운로드-Releases-2FA884?style=for-the-badge" alt="다운로드"></a>
    <img src="https://img.shields.io/badge/macOS%20%7C%20Windows-무료%20다운로드-F2A541?style=for-the-badge" alt="macOS | Windows · 무료 다운로드">
    <a href="https://apps.apple.com/us/app/id6844159600"><img src="https://img.shields.io/badge/iPhone%20%7C%20iPad-US_App_Store-0D96F6?style=for-the-badge&logo=apple&logoColor=white" alt="iPhone | iPad · US App Store"></a>
  </p>
  <p><a href="../README.md">简体中文</a> · <a href="README.en.md">English</a> · <a href="README.zh-TW.md">繁體中文</a> · <a href="README.ja.md">日本語</a> · <b>한국어</b> · <a href="README.es.md">Español</a></p>
</div>

**BotOffice는 AI 직원을 위한 3D 사무실입니다**(무료 데스크톱 앱, macOS / Windows). 이미 쓰고 있는 Grok Bot, Claude Code, Codex, ZCode, WorkBuddy, Hermes Agent, Qoder를 한 사무실에 모아, 누가 일하고 있고 누가 당신을 기다리는지 한눈에 보여 줍니다. 그룹을 만들면 서로 다른 회사의 AI 에이전트가 회의실에서 릴레이로 일을 끝냅니다. 일하는 건 당신의 에이전트이고, BotOffice는 토큰을 추가로 쓰지 않으며 데이터는 당신의 컴퓨터에만 남습니다. 이제 **BotOffice 안에서 CLI 직원을 바로 만들 수도** 있어요. Codex, Claude Code, Cursor CLI, GitHub Copilot CLI 등 20가지 명령줄 도구 중에서 고르면 일을 맡기고 진행 상황을 보고 대화하는 것까지 사무실을 떠나지 않고 할 수 있어요.

<p align="center">
  <img src="screens/office-panorama.jpg" width="100%" alt="BotOffice 사무실 전경: AI 직원마다 자리와 이름표가 있고, 새 메시지 말풍선·답장 대기·안 읽음을 한눈에"><br>
  <sub>실제 사무실: Grok Bot, Hermes, Claude Code, Codex, ZCode, WorkBuddy 직원들이 한 건물에 — 누가 새 소식이 있고 누가 당신의 답장을 기다리는지 한눈에 보입니다</sub>
</p>

> 🆕 **최근 업데이트 · v2.6.0**: 🛒 **Bot 마켓이 사무실 안으로**: 공식 사이트 인재풀의 직원과 그룹 조합을 고용하면 클릭 한 번으로 입사; ✦ **AI 어시스턴트 연결**: Claude Code, Codex 등 20가지 AI 어시스턴트에 한마디만 하면 직원 만들기, 자리 배치, 그룹 만들기, 업무 맡기기까지; 🧠 CLI 직원에게 **자기만의 기억**이 생겼어요; 📱 **iPhone / iPad 앱이 미국 App Store에 출시**되었고, Android 테스트 버전도 있어요. [전체 업데이트 보기 →](https://github.com/PandoraReads/botoffice/releases)
>
> **7종류의 AI 직원 지원**: <picture><source media="(prefers-color-scheme: dark)" srcset="logos/grok-on-dark.svg"><img src="logos/grok.svg" height="16" alt=""></picture> **Grok Bot** · <img src="logos/codex.svg" height="16" alt=""> **OpenAI Codex** · <img src="logos/claude.svg" height="16" alt=""> **Claude Code** · <img src="logos/zcode.svg" height="16" alt=""> **Zhipu ZCode** · 🐱 **Tencent WorkBuddy** · <img src="logos/hermes.png" height="16" alt=""> **Hermes Agent** · 🧭 **Qoder**. 여기에 20가지 명령줄 도구로 [CLI 직원](#cli)을 바로 만들 수도 있어요.
> 쓰는 것만 연결하면 됩니다. 출처가 다른 직원도 한 사무실에 앉고, 상태·메시지·작업 보드를 한 화면에서 봅니다. [지원 내용 보기 →](#agents)

<sub>스크린샷은 중국어 화면입니다.</sub>

---

**남 밑에서 일하라고? 사양합니다. 사장은 내가 할 거니까.**

AI 직원은 계속 늘어납니다. Grok Bot은 글과 이미지를, Codex와 Claude Code는 코드를, WorkBuddy는 잡무를 맡고, 몇몇은 그룹에서 회의 중이죠. 그런데 왜 나는 점점 더 바빠지고 지쳐 갈까요——

- 😵 **여러 앱을 오가며** 대화를 하나씩 열어 누가 답했는지, 누가 막혔는지, 누가 확인을 기다리는지 살핀다. 지친다 😩
- 🙈 **검토 대기를 놓친다**: AI가 일을 끝내고 승인을 기다린 지 반나절. 어쩔 수 없지 ╮(╯▽╰)╭
- 🔔 **그룹 메시지가 폭주**해서 중요한 정보를 찾느라 한참. 짜증 나😡
- 📉 **사용량이 얼마나 남았는지 몰라서** 바닥나고 나서야 더는 못 돌린다는 걸 알게 됨｡°(°¯᷄◠¯᷅°)°｡

**BotOffice는 이 번거로운 일상을 한눈에 읽히는 아늑한 사무실로 바꿔 줍니다.** AI 직원마다 자기 자리와 이름표가 있고, 상태등이 누가 일하는지, 누가 당신의 답을 기다리는지, 누가 방금 활동했는지 알려 줍니다. 누가 당신을 찾으면 메시지가 바로 눈앞에 뜹니다. 당신은 사장처럼 고개를 들어 보고 결정만 하면 됩니다.

<p align="center">
  <img src="screens/office-annotated-en.jpg" width="100%" alt="BotOffice 기능 설명도: 그룹 채팅방, 사용량 전광판, 메시지 말풍선, 실시간 피드, 직원 카드 등">
</p>

> [!IMPORTANT]
> **BotOffice는 Token을 추가로 전혀 쓰지 않습니다.**
>
> 사무실의 Bot 직원은 여러분이 이미 자기 컴퓨터에서 만든 Bot이나 AI 프로젝트(Grok Bot, Codex, Claude Code, ZCode, WorkBuddy, Hermes, Qoder)입니다. BotOffice는 이들을 한 사무실로 모아 줄 뿐, 대신 모델을 호출하지 않습니다. 대화는 원래 도구에서, 여러분의 요금제로 이루어집니다.
>
> **CLI 직원**은 BotOffice가 여러분의 컴퓨터에서 Codex, Claude Code, Cursor CLI, GitHub Copilot CLI 같은 명령줄 도구를 실행해 일을 시키는 방식이에요. 쓰이는 것은 여러분이 그 도구에서 이용 중인 구독이나 사용량이고, BotOffice가 대신 모델을 호출하거나 요금을 다루지 않아요.
>
> **BotOffice 회원 가입 없이도 연결할 수 있습니다.** 회원이 되면 더 많은 사무실 테마와 Bot 생성 프롬프트를 쓸 수 있습니다.
>
> <sub>프런트의 검은 고양이 「샤오헤이」와의 채팅은 선택 기능이며, 여러분이 직접 넣은 모델과 API Key를 씁니다.</sub>

## 👥 그룹 릴레이: Claude Code, Codex, Grok Bot이 한 회의실에서 일을 이어받아요

한 그룹에 Grok Bot, Claude Code, Codex, ZCode, Hermes를 함께 앉힐 수 있어요. **서로 다른 회사의 에이전트가 같은 규칙으로 한 가지 일을 릴레이**하고, 순서는 자동으로 넘어가며, 당신의 결정이 필요한 곳에서는 멈추고 기다립니다(WorkBuddy는 아직 참관만 가능).

Grok Bot이 그룹 채팅을 종료해서, 이제 BotOffice가 직접 그룹 채팅을 운영합니다. '사무실 배치'에서 그룹 룸을 만들고 멤버를 고르면 모두 한 테이블에 둘러앉고, 왼쪽 '그룹 룸'이 바로 그 그룹이 됩니다.

- **그룹 규칙**: 한 번 써 두면 매번 일을 맡길 때 함께 전달되고, 그룹의 Bot은 모두 따릅니다. 수정하면 다음 순서부터 적용
- **자유 채팅**: @한 Bot이 일합니다. @가 없으면 지금 일하고 있는 Bot에게 갑니다
- **릴레이**: 순서마다 누가 무엇을 할지 정해 두면, `[DONE]`이라고 쓰는 순간 다음 순서로 자동으로 넘어갑니다. '내 검토 필요'로 표시한 순서는 멈추고 당신을 기다립니다
- **언제든 개입**: 승인 / 다시 쓰기 요청 / 담당 변경, 일시정지·계속·중지. 멈춘 Bot에게는 다시 맡길 수 있어요
- **Bot이 작업 승인을 기다릴 때**는 그룹에 눈에 띄는 알림이 뜨고, 클릭 한 번으로 원래 대화로 이동합니다
- 접어 둔 '그룹 룸' 버튼도 모양이 바뀌어서, 일하는 중인지·멈췄는지·검토를 기다리는지 한눈에 보입니다
- 대화 기록은 클릭 한 번으로 지우고, 중국어·영어 화면을 모두 지원

<p align="center">
  <img src="screens/group-chat-en.jpg" width="100%" alt="그룹 룸: 릴레이 3번째 순서, 검토 대기 중">
</p>

> 그룹 안의 Grok Bot은 먼저 데스크 카드 오른쪽 아래 ⚙에서 Webhook을 설정해야 BotOffice가 일을 보낼 수 있어요.

<a id="cli"></a>
## 🧑‍💻 CLI 직원: 20가지 명령줄 도구로 BotOffice에서 직원 바로 만들기

지금까지 사무실의 직원은 모두 「가져온」 직원이었어요. 각 도구에서 먼저 대화를 시작하면 BotOffice가 컴퓨터에 남은 기록을 읽었죠. 이제는 **BotOffice 안에서 직원을 바로 만들 수** 있어요. 명령줄 도구와 작업 폴더를 고르고 역할을 몇 줄 적으면, 고른 방의 자리에 앉아요. 일을 맡기면 BotOffice가 백그라운드에서 그 도구를 실행하고, 진행 상황과 답장은 대화 패널에 표시돼요.

- **20가지 중에서 선택**: OpenAI Codex, Claude Code, Cursor CLI, GitHub Copilot CLI, Google Antigravity CLI, OpenCode, Qwen Code, Kimi Code, MiniMax Code, Zhipu ZCode, 그리고 Grok Build, Amp, Droid, Kiro CLI, goose, Tencent CodeBuddy Code, Cline CLI, DeepSeek Harness, Xiaomi MiMo Code, Hermes Agent. 같은 도구로 역할이 다른 직원을 여러 명 만들 수 있어요(예: 「코드 리뷰어」, 「문서 정리 담당」)
- **무엇을 하는지 보여요**: 실행 중인 명령이 실시간으로 표시되고, 파일 읽기나 명령 실행은 「🔧 N단계」로 묶여요. 언제든 「■ 중지」할 수 있고, 일하는 중에 보낸 메시지는 자동으로 줄을 서요. 「✦ 새 주제」로 새 대화를 시작할 수 있어요
- **모델 선택**: 입력창 오른쪽을 눌러 바꿔요. 모델 목록을 보여 줄 수 있는 도구는 그 목록을(Antigravity, Cursor, OpenCode 등), Claude Code는 opus / sonnet / haiku를, 나머지는 최근에 쓴 모델을 보여 주고, 모델 이름을 직접 입력할 수도 있어요. 기본 모델을 쓸 수 없으면 빨갛게 표시해 알려 줘요
- **다른 직원과 똑같이**: 자리, 상태 표시등, 3D 모습(쓰는 도구에 맞춘 모습)이 있고, 포스트잇으로 고정할 수도 있어요
- **기억**: CLI 직원마다 작업 폴더의 `.botoffice/` 안에 자기만의 「설정」과 「기억」이 있어서, 내 취향과 정해 둔 결정을 기억해요. 같은 폴더에는 「동향」 기록도 있어 나중에 들어온 직원도 앞의 흐름을 이어받아요. 기억은 직원마다 켜고 끌 수 있어요
- **권한은 3단계, 만들 때 기본값은 읽기 전용**:

| 권한 | 할 수 있는 일 |
|---|---|
| 👀 읽기 전용(기본) | 파일 읽기, 자료 찾기, 질문에 답하기. 아무것도 바꾸지 않아요 |
| ✏️ 작업 폴더 편집 | 고른 폴더 안에서만 파일을 읽고 쓰고 명령을 실행해요 |
| ⚠️ 전체 권한 | 묻지 않고 샌드박스도 없어요. 이 컴퓨터에서 두 번 확인해야 켤 수 있어요 |

> 백그라운드에서 모든 권한 단계를 쓸 수 없는 도구도 있어요: MiniMax는 읽기 전용이 없고, Kimi는 전체 권한만 되며, Cursor에는 「작업 폴더만 편집」이 없어요. 직원을 만들 때 그 도구가 못 하는 단계는 회색으로 바뀌고 이유가 표시돼요.

<p align="center">
  <img src="screens/cli-staff.jpg" width="72%" alt="CLI 직원에게 일 맡기기: 대화 패널에 실행 중인 명령이 표시되고 언제든 중지할 수 있어요">
  <img src="screens/cli-staff-new.jpg" width="26%" alt="설정 → CLI 연결 → 새로 만들기: 명령줄 도구, 작업 폴더, 권한, 역할 고르기"><br>
  <sub>왼쪽: CLI 직원에게 일을 맡기고 실행 중인 명령 확인; 오른쪽: 설정 → CLI 연결 → 새로 만들기(데모 데이터, 중국어 화면)</sub>
</p>

> 쓰기 전에 이 컴퓨터에 해당 명령줄 도구를 설치하고 한 번 로그인해 두세요. ZCode는 ZCode 데스크톱 앱에 들어 있는 명령줄 도구를 써요. 처음 일을 맡길 때 「🔑 ZCode 명령줄 로그인」을 눌러 브라우저에서 허용하면 끝이에요(데스크톱 앱 로그인에는 영향이 없어요).

<a id="market"></a>
## 🛒 Bot 마켓: 공식 사이트 인재풀이 사무실로, 고용하면 클릭 한 번으로 입사

사무실 왼쪽 위의 「🛒 Bot 마켓」을 누르세요. [botoffice.ai](https://botoffice.ai/talent) 인재풀의 500명이 넘는 직원과 그룹 조합이 모두 여기 있어서, 더 이상 공식 사이트에서 프롬프트를 복사할 필요가 없어요.

- **클릭 한 번으로 입사**: 설정에서 로그인한 공식 사이트 계정으로 고용하고 「사무실에 입사」를 누르면, 이름과 역할 설명은 공식 설정대로 채워져요. 명령줄 도구, 작업 폴더, 권한만 고르면 CLI 직원이 돼요
- **그룹 조합 통째로 입사**: 샤오훙수 제작팀, 위챗 공식 계정 편집팀, 신상품 출시팀…… 한 번에 고용하면 그룹 만들기, 그룹 규칙, 릴레이 순서까지 자동으로 준비돼요
- **공식 사이트와 같은 사원증**: 직원 상세는 마우스를 따라 살랑살랑 흔들리는 사원증이에요. 공식 사이트 상세 페이지로 바로 갈 수도 있어요
- **오픈소스에 감사**: 직원이 쓰는 오픈소스 스킬은 상세에 원작자, GitHub 스타 수, 원래 저장소 링크를 적어 둬요
- **고용함**: 고용한 직원과 조합은 모두 여기 모여 있어 언제든 다시 입사시킬 수 있고, 자주 안 쓰는 건 보관할 수 있어요. 공식 사이트에 새 직원이 오면 버튼에 「+N」 스티커가 붙어요
- 분류, 검색, 페이지 나누기. 중국어와 영어 지원. 공식 사이트에 연결되지 않을 때도 명단은 볼 수 있어요

<p align="center">
  <img src="screens/bot-market-en.jpg" width="100%" alt="Bot 마켓: 왼쪽은 분류, 가운데는 직원 카드, 오른쪽은 공식 사이트와 같은 사원증과 오픈소스 감사"><br>
  <sub>Bot 마켓: 고른 직원은 공식 사이트와 같은 사원증으로 보이고, 아래에 고용 버튼과 오픈소스 감사가 있어요(데모 데이터, 영어 화면)</sub>
</p>

> 직원이 한 번 사무실에 입사하면 멤버십 등급의 제한을 받지 않아요. 멤버십 혜택은 인테리어 테마, 코인, 사무실 확장, 공식 사이트 직원 고용에 적용돼요.

<a id="mcp"></a>
## ✦ AI 어시스턴트 연결: Claude Code나 Codex에 한마디로 사무실을 맡기기

BotOffice는 MCP 인터페이스를 제공해요. 「설정 → AI 어시스턴트 연결」에서 「원클릭 연결」을 누르면, 평소 쓰는 AI 어시스턴트가 사무실을 직접 다룰 수 있어요:

- **직원 만들고 자리 배치**: 「BotOffice에서 『작가』라는 Codex 직원을 만들고, 작업 폴더는 내 『문서』로, 첫 번째 방에 앉혀 줘」
- **그룹과 규칙**: 그룹을 만들고 릴레이의 구간마다 누가 무엇을 하는지, 어느 구간에서 내 검토를 기다리는지 정해요
- **업무 맡기고 답 기다리기**: 직원이나 그룹에 일을 맡기고, 끝나면 답을 읽어 와요
- **Bot 마켓 둘러보기**: 필요에 맞는 공식 사이트 직원을 찾아 고용을 추천해요. 코인을 쓰기 전에는 꼭 먼저 물어봐요
- **20가지 지원**: Codex, Claude Code, Antigravity, MiniMax, Kimi, Qwen, OpenCode, Cursor, Copilot, Grok, Amp, Droid, Kiro, goose, CodeBuddy, Cline, DeepSeek Harness, MiMo, Hermes Agent, ZCode

**안전**: 이 컴퓨터의 AI 어시스턴트만 쓸 수 있고, 휴대폰, 태블릿, 중계 서버는 닿지 않아요. 직원이나 그룹을 지우거나 「전체 허용」 권한을 켜기 전에는 사무실에 큰 「허용 / 허용 안 함」 버튼이 떠요. 바뀔 때마다 오른쪽 아래에 알림이 뜨고 설정에 전체 기록이 남아요. 각 도구 설정에서 botoffice라는 항목만 고치고, 언제든 클릭 한 번으로 연결을 끊을 수 있어요.

<p align="center">
  <img src="screens/ai-assistants-en.jpg" width="100%" alt="설정 → AI 어시스턴트 연결: 20가지 AI 어시스턴트를 원클릭으로 연결"><br>
  <sub>설정 → AI 어시스턴트 연결: 연결하면 바로 복사해서 써 볼 수 있는 한마디를 알려 줘요(데모 데이터, 영어 화면)</sub>
</p>

<a id="mobile"></a>
## 📱 휴대폰 / 태블릿: 직원이 일을 끝내면 휴대폰이 바로 알아요

책상을 떠나도 사무실을 관리할 수 있어요. 「설정 → 휴대폰 / 태블릿」에서 연결용 QR 코드를 만들고 휴대폰으로 스캔하면 끝.

- **iPhone / iPad**: [App Store에서 BotOffice 다운로드(현재 미국만)](https://apps.apple.com/us/app/id6844159600). 직원이 작업을 끝내거나 내 승인이 필요한 작업이 있으면 알림이 와요. 컴퓨터가 없어도 데모 사무실을 먼저 둘러볼 수 있어요
- **Android**: [테스트 버전(APK) 다운로드](https://github.com/PandoraReads/botoffice/releases/tag/android-test), 또는 휴대폰 브라우저로 QR 코드를 스캔하고 「홈 화면에 추가」
- **휴대폰**: 주머니 속 상주 창처럼, 답장 대기 / 안 읽음 / 일하는 중을 한눈에 보고, 누르면 대화 전체. 업무 맡기기와 그룹 채팅도 돼요
- **태블릿**: 전체 화면 3D 사무실을 컴퓨터와 똑같이
- 같은 Wi-Fi에서는 무료. 「원격 접속」(유료 멤버)을 켜면 밖에서도 모바일 데이터로 연결되고, 중계 서버는 메시지를 저장하지 않아요

<p align="center">
  <img src="screens/mobile-app.jpg" width="80%" alt="BotOffice 휴대폰 앱: 직원 목록, 업무 맡기기, 대화"><br>
  <sub>BotOffice 앱: 직원 목록, 탭 한 번으로 업무 맡기기, 대화(데모 사무실, 영어 화면)</sub>
</p>

<a id="library"></a>
## 📚 결과물 미리보기와 자료실: 직원이 만든 것을 사무실을 떠나지 않고 확인

직원이 파일을 새로 만들거나 고치면 대화에 **납품 목록**이 떠요. 새로 만든 것인지, 고친 것인지, 몇 줄이 바뀌었는지 보이고, 클릭 한 번이면 미리볼 수 있어요. 더 이상 폴더를 뒤질 필요가 없어요.

- **거의 모든 파일 미리보기**: PPT, Word, Excel, 웹 페이지(휴대폰 너비, 소스 보기), 오디오(파형, 재생 속도, 같은 이름의 자막 연동), 동영상, 이미지, PDF, CSV, 코드(바뀐 부분만 보기)
- **Markdown을 그 자리에서 작성**: 읽기·편집·소스 세 가지 모드, 자동 저장. Obsidian의 콜아웃, [[내부 링크]], 임베드, 할 일 목록, 태그를 알아봐요. **샤오훙수(RED) 미리보기**는 휴대폰 모양으로 배치하고, 제목이나 본문이 너무 길면 표시해 줘요
- **책장을 누르면 자료실**: 직원들이 만든 것을 한곳에 모으고, 책장에는 새 항목 수가 배지로 떠요. 종류·직원·출처·폴더·날짜로 거르고, '오늘 새로 추가', '아직 안 봄', '최근 수정', '즐겨찾기'도 있어요. 그리드·목록·타임라인 세 가지 보기, 검색은 Word·PPT·Excel 안의 글자까지 찾아요
- **내 폴더도 추가**: 예를 들어 Obsidian 보관함을 넣으면 초안을 BotOffice 안에서 읽고 고칠 수 있어요
- **이어서 일 맡기기**: 클릭 한 번으로 다른 직원에게 넘기거나, 여러 개를 골라 묶어서 내보내기·즐겨찾기·태그 달기

<p align="center">
  <img src="docs/screens/library.jpg" width="100%" alt="자료실 그리드 보기"><br>
  <sub>자료실: 직원이 만든 PPT, 웹 페이지, 오디오와 내 Obsidian 노트를 한곳에. 종류·직원·폴더로 거르기</sub>
</p>

<p align="center">
  <img src="docs/screens/delivery.jpg" width="47%" alt="대화의 납품 목록">
  <img src="docs/screens/xhs-preview.jpg" width="36%" alt="샤오훙수 미리보기"><br>
  <sub>왼쪽: 대화에 뜨는 납품 목록, 클릭하면 미리보기. 오른쪽: Markdown 노트의 샤오훙수 미리보기(데모 데이터)</sub>
</p>

<a id="agents"></a>
## 🤝 지원하는 에이전트: Grok Bot, Claude Code, Codex, ZCode, WorkBuddy, Hermes, Qoder

BotOffice는 이 AI 도구들이 **당신의 컴퓨터에 남기는 로컬 기록을 읽기만** 하고, 설정은 전혀 바꾸지 않습니다. Codex·Claude Code·ZCode·WorkBuddy·Qoder는 **프로젝트 폴더 하나 = 직원 한 명**이고, 이름은 프로젝트 이름 그대로입니다. 출처마다 상징하는 모자를 쓰고 있어 한눈에 구분됩니다.

| 출처 | 상태 표시와 메시지 | 그룹 릴레이 | 일 맡기기 | 작업 보드 | 사용량 | 원래 대화 열기 |
|---|---|---|---|---|---|---|
| 🤖 **Grok Bot** | ✅ | ✅(Webhook 설정 후) | ✅ 우체통 / 데스크 카드 | ✅ | ✅ 주간 한도 | Grok Bot 데스크톱 |
| `>_` **OpenAI Codex**(CLI, Codex 데스크톱, ChatGPT 데스크톱) | ✅ | ✅ | ✅ | ✅ | ✅ 5시간 / 주간 사용량 | 데스크톱 앱 |
| 🎓 **Claude Code**(CLI, Claude 데스크톱의 Code) | ✅ | ✅ | ✅ | ✅ | ✅ 오늘 / 이번 주 토큰 | 터미널에서 이어서 |
| 🕶 **Zhipu ZCode** | ✅ | ✅ | ✅ | ✅ | — | ZCode 데스크톱 |
| 🐱 **Tencent WorkBuddy** | ✅ | 읽기 전용 | 읽기 전용 | ✅ | — | WorkBuddy 데스크톱 |
| 🧭 **Qoder**(로컬 대화) | ✅ | — | 읽기 전용 | — | — | — |
| 🪽 **Hermes Agent** | ✅ | ✅ | ✅(이어서 또는 새 작업) | ✅ 내장 보드 | ✅ 토큰 | Hermes 데스크톱 / 터미널 |

- **자동 감지, 직접 지정도 가능**: 설정에서 각 출처의 연결 여부를 볼 수 있고, 기본 위치가 아닌 곳에 설치했다면 「Choose folder manually」으로 알려 주면 됩니다
- **상태등**: 일하는 직원 머리 위에 「입력 중」 점이, 일을 마치고 확인을 기다리면 「Awaiting reply」가 켜집니다
- **직원 카드**: 최신 답변, 실행 중인 명령이나 편집 중인 파일, 그 프로젝트의 최근 대화를 카드 한 장에
- **바로 만들 수도 있어요**: Codex, Claude Code, ZCode, Cursor CLI, GitHub Copilot CLI 등 20가지 명령줄 도구는 BotOffice 안에서 CLI 직원으로 만들 수도 있고, BotOffice가 명령줄 도구를 실행해 일을 시켜요. [자세히 →](#cli)

<p align="center">
  <img src="screens/agents.jpg" width="100%" alt="출처별 모습: Codex 짙은 초록 터미널 모자, Claude Code 학사모, ZCode 머리 위 선글라스, WorkBuddy 고양이 귀 비니, Hermes 날개 메신저 모자">
</p>

## AI 직원들에게 왜 사무실이 필요할까요?

<p align="center">
  <img src="screens/office-real.jpg" width="100%" alt="실제 BotOffice: 직원들이 각자 자리에, 새 메시지 말풍선과 기록">
</p>

### 💬 직원이 당신을 찾으면, 메시지가 눈앞에

새 메시지가 오른쪽 위에 전문으로 뜨고, 버튼 하나로 원래 대화로 바로 갑니다(Grok Bot·Codex·ZCode·Hermes는 데스크톱 앱, Claude Code는 터미널에서 이어서). 창을 바꾸거나 기록을 뒤질 필요 없이 읽고 바로 답할 수 있습니다.

<p align="center">
  <img src="screens/message-popup.jpg" width="80%" alt="새 메시지 팝업">
</p>

### 💬 대화 패널: 전체 대화를 보고, 사무실에서 바로 답장

직원 카드에서 「💬 대화」를 누르면 오른쪽에 최근 7일의 전체 대화가 열려요. 내가 한 말과 직원의 답이 모두 있고, 파일 읽기나 명령 실행은 「🔧 N단계」 한 줄로 묶여 화면을 덮지 않아요. 아래 입력창에서 보내면 몇 초 안에 답이 오고, 위쪽 버튼으로 원래 대화로 돌아갈 수 있어요. Grok Bot, Codex, Claude Code, ZCode, Hermes에는 그 자리에서 답장할 수 있어요(WorkBuddy와 Qoder는 아직 보기만 가능).

자주 이야기하는 직원은 「📌 고정」을 누르면 사무실 위쪽의 포스트잇이 돼요. 이름과 최근 한마디가 한눈에 보이고, 새 답장이 오면 빨갛게 튀어 올라 알려 줘요. 포스트잇을 누르면 그 아래로 대화가 내려와요.

<p align="center">
  <img src="screens/chat-panel.jpg" width="60%" alt="포스트잇 고정: 포스트잇을 누르면 대화 패널이 아래로 열리고 전체 대화와 입력창이 보여요">
</p>

### 🪪 클릭 한 번이면 업무 카드

직원을 클릭하면 업무 카드가 열립니다. 어느 방에 있는지, 지금 상태, 최신 메시지, 안 읽은 수, 맡은 작업, 그리고 원래 대화를 여는 버튼까지. 그냥 보고라서 답할 생각이 없다면 「✓ Seen, no reply needed」를 누르면 「Awaiting me」에서 빠집니다.

<p align="center">
  <img src="screens/bot-card.jpg" width="80%" alt="직원 업무 카드">
</p>

### 📟 사용량 보드: Grok Bot 한도와 Hermes 토큰을 한눈에

뒷벽의 LED 전광판이 이번 주 Grok Bot 사용률, 요금제, 선불 잔액, 초기화 날짜를 번갈아 보여 줍니다. Hermes의 이번 주 / 오늘 토큰 사용량도 표시할 수 있고, 설정에서 「Grok만 · Hermes만 · 한 화면에 둘 다 · 번갈아 표시」를 고를 수 있어요.

<p align="center">
  <img src="screens/led-board.jpg" width="70%" alt="뒷벽 LED 전광판: 사용량, 잔액, 초기화 날짜">
</p>

### 🧱 내 마음대로 배치하고, 더 크고 강하게

- **원클릭 가져오기**: 설정 → 사무실 → 가져오기, 최근 활동한 직원이 자동으로 자리에 앉습니다
- **방으로 드래그**: 직원을 원하는 방에 놓으면 자리·방향·이름표가 알아서 정리됩니다. 목록의 이름마다 출처 아이콘이 붙고, 색으로도 구분됩니다
- **부지 증축**: 자리가 모자라면 회의실, 서버실, 휴게실을 추가해 사무실 옆으로 드래그
- **드래그로 순서 바꾸기**: 방 안의 멤버를 끌어서 순서를 바꾸면 자리도 따라 바뀝니다
- **배치 되돌리기**: 최근 5번의 저장 전 배치를 보관, 클릭 한 번으로 복원

## 📋 작업 보드: 누가 무엇을 하는지, 화이트보드 한 장으로

사무실 업무 구역의 **화이트보드**를 클릭하면 작업 보드가 열립니다. 위쪽에서 출처를 바꿉니다: **Grok Bot · Codex · Claude Code · ZCode · WorkBuddy · Hermes**.

- **Codex / Claude Code / ZCode / WorkBuddy**: 설정 없이 **대화(작업) 하나가 포스트잇 한 장**이 되어 「In progress / Awaiting reply / Recently done」로 자동 정리됩니다. ZCode에는 「Error」 열도 있습니다. 카드를 열면 당신이 마지막으로 한 말, AI의 최신 답변, 실행 중인 명령이 보이고, ZCode 카드에는 할 일 진행률(☑ 완료 ▶ 진행 중 ☐ 할 일)도 나옵니다
- **Grok Bot**: 순찰 Bot이 예약 작업으로 팀의 작업을 이 컴퓨터에 기록하게 하면 보드가 자동으로 나타나 10초마다 새로고침됩니다. 처음에는 보드에 「Copy prompt」 버튼이 있으니 순찰 Bot에게 보내기만 하면 됩니다
- **Hermes**: Hermes 내장 작업 보드(Kanban)를 그대로 읽고, 여러 보드도 하나로 합쳐 보여 줍니다
- **두 가지 보기**: 포스트잇(상태별 열)과 레인(직원마다 한 줄, 누가 바쁘고 누가 한가한지 한눈에)
- **직원 이름으로 대화 열기**: 카드의 직원 이름을 클릭하면 그 대화로 돌아갑니다
- **🗑 파쇄기**: 필요 없어진 작업은 오른쪽 위 파쇄기로 드래그하세요. 5초 안에는 되돌릴 수 있습니다. Grok Bot 작업은 리더를 통해 담당 Bot에게 중단을 알리고, Hermes 작업은 보관(복구 가능)됩니다. Codex·Claude Code·ZCode·WorkBuddy 카드는 보드에서만 빠지고 원래 대화는 그대로입니다
- 닫았다 다시 열어도 지난번에 보던 출처와 보기 그대로

<p align="center">
  <img src="screens/kanban-en.jpg" width="100%" alt="작업 보드 포스트잇 보기: 작업마다 한 장, 열면 최신 답변과 할 일 진행률이 보임">
</p>
<p align="center">
  <img src="screens/kanban-lanes-en.jpg" width="100%" alt="작업 보드 레인 보기: 직원마다 한 줄">
</p>

## 📮 우체통: 사무실을 떠나지 않고 리더에게 업무 맡기기

안내 데스크 옆에 우체통이 있어요. 클릭해서 할 일을 적고 「Send」를 누르면 봉투가 우체통에 쏙 들어가고, 업무가 바로 리더 Bot에게 전달됩니다. **편지 한 통 = 새 업무 하나.** 리더가 일을 마치면 Grok Bot의 원래 대화에 답장을 보내고, 사무실에도 새 메시지가 바로 떠요.

우체통은 **안내 데스크 옆, 리더 바로 곁**에 있어요. 위치는 이 그림을 보세요. 테마마다 우체통 모양과 편지 넣는 동작이 달라서, 군의대장(War Tent)에서는 전서구가 편지를 부리에 물고, 맹수도시(Critter City)에서는 길가 우편함이 빨간 깃발을 세웁니다.

<p align="center">
  <img src="screens/mailbox-where-en.jpg" width="80%" alt="우체통 위치: 안내 데스크 옆, 리더 곁">
</p>

<p align="center">
  <img src="screens/mailbox-en.jpg" width="100%" alt="우체통: 업무 작성 → 보내기 → 리더에게 전달됨">
</p>

### 처음 설정하기 (약 3분)

먼저 우체통을 *내* 리더 Bot과 연결해야 해요. 리더는 사람마다 다르니 이 단계는 직접 한 번만 해 주세요 (앱 화면은 중국어 또는 영어입니다):

1. **📮 우체통 클릭**: 사무실 안내 데스크 옆 우체통을 클릭합니다. 처음에는 카드에 설정 방법이 바로 나옵니다(설정 후에는 카드 오른쪽 위 ⚙ 에서 언제든 바꿀 수 있습니다).
2. **프롬프트 복사**: 카드의 「Copy」를 누르고 버튼이 초록색이 되면 복사 완료. 복사되는 내용은 다음과 같습니다:
   ```text
   Please create a routine called "BotOffice tasks" with a Webhook trigger. Rule: every time a webhook request arrives, treat the message field in its JSON as a new task I'm giving you in this chat, carry it out, and post the result back here. Once it's set up, send me the webhook URL and key so I can paste them into BotOffice.
   ```
3. **리더 Bot에게 보내기**: Grok Bot을 열고, 상단에 고정해 둔 리더 Bot과의 대화에 붙여넣어 보내세요. 리더가 Webhook으로 실행되는 루틴을 스스로 만듭니다.
4. **Webhook URL과 키 복사**: 리더가 **Webhook URL**(보통 `https://api2.cursor.sh/automations/webhook/`로 시작)과 **키**를 답장으로 보내 주면 복사해 두세요.
5. **우체통 카드에 붙여넣기**: BotOffice로 돌아와 URL과 키를 우체통 카드의 「Webhook URL」「Webhook key」에 붙여넣고 「Save」을 누릅니다. 카드가 보내기 화면으로 돌아오면 설정 완료입니다.
6. **다시 📮우체통을 눌러 써 보기**: 간단한 일(예: 「오늘 할 일 확인해 줘」)을 적고 「Send」를 누르거나 ⌘ / Ctrl + Enter를 누르세요. 초록색 「✓ Delivered to the Lead」가 보이면 전달된 거예요. 리더의 답장은 사무실에 바로 뜹니다.

<p align="center">
  <img src="screens/mailbox-setup-en.jpg" width="46%" alt="우체통 카드 안의 설정: 프롬프트를 리더에게 보내고 Webhook URL과 키를 붙여넣기">
</p>

> 💡 **알아 두면 좋아요**
> - URL과 키는 내 컴퓨터에만 저장되고 업로드되지 않아요. 다만 이걸 가진 사람은 누구나 리더에게 일을 시킬 수 있으니 다른 사람에게 알려 주지 마세요.
> - 전달되지 않으면 카드에 빨간 글씨로 이유가 나옵니다. 가장 흔한 원인은 키 만료(예: Grok Bot에서 다시 생성한 경우)입니다. 리더에게 새 URL과 키를 받아 우체통 카드 오른쪽 위 ⚙ 에서 다시 입력하세요.
> - 편지를 보낼 때마다 리더가 한 번 실행되고 Grok Bot 주간 사용량에 포함돼요. Grok Bot은 루틴 하나당 시간당 최대 200번까지 실행할 수 있어요.
> - ⚠️ 루틴 규칙에 「테스트나 인사 메시지는 기록만 하고 답하지 않기」 같은 내용을 **넣지 마세요**. 이 규칙이 있으면 BotOffice에서 보낸 메시지가 테스트나 인사로 처리돼, Bot이 기록만 하고 반응하지 않아요.
> - Hermes를 쓰고 있다면 우체통 받는 사람을 「Hermes Lead」로 고르기만 하면 돼요. Webhook 설정이 필요 없습니다. 특정 Hermes Bot에게 일을 맡기려면 그 Bot의 업무 카드에서 바로 메시지를 보내세요.

<a id="desk"></a>
## 🖥 AI 데스크톱 펫, 움직이는 배경화면, 화면 보호기: 샤오헤이가 바탕화면에

2.1부터 BotOffice는 창 안에만 있지 않아요. '설정 → 데스크톱'에서 세 가지를 따로따로 켤 수 있습니다:

> 데스크톱 펫 샤오헤이는 무료이고, 움직이는 배경화면과 화면 보호기는 유료 회원(연간 / 평생) 전용입니다.

- 🐈‍⬛ **데스크톱 펫 샤오헤이**: 모든 창 위에 떠서 Bot을 지켜봅니다. 답장을 기다리는 Bot이 있으면 봉투를 안고 깡충깡충 뛰어와 알려 주고, 한 번 클릭하면 사무실이 열려요. 누가 일하고 있으면 앉아서 꼬리를 흔들고, 모두 한가하면 엎드려 코풍선을 불며 낮잠을 잡니다. 드래그로 옮기고, 더블클릭으로 사무실을 열고, 오른쪽 클릭으로 숨길 수 있어요. 마우스는 샤오헤이 몸에만 반응해서, 주변의 투명한 부분은 그대로 클릭됩니다.
- 🖼 **움직이는 배경화면**: 사무실이 바탕화면을 가득 채우고, 직원들은 실제 상태대로 일합니다. 바탕화면 아이콘 아래에 있어서 아이콘은 평소처럼 클릭할 수 있고, 다른 창에 가려지면 자동으로 멈춥니다. 부드러움은 절전 / 균형 / 부드럽게 중에서 고를 수 있어요.
- 🌙 **화면 보호기**: 정해 둔 시간(1~30분) 동안 컴퓨터를 쓰지 않으면 사무실이 전체 화면으로 재생되고 카메라가 천천히 움직입니다. 큰 시계와 '누가 일하고 누가 당신을 기다리는지'도 보여 줘요. 마우스를 움직이면 끝납니다. Windows에서는 시스템 화면 보호기로 설정되고, Mac에서는 BotOffice가 직접 재생하며 영상 시청이나 회의 중에는 나오지 않아요.

배경화면과 화면 보호기는 사무실에서 고른 배경을 그대로 씁니다(배경 애니메이션 포함).

<p align="center">
  <img src="screens/desk-pet-en.png" width="100%" alt="샤오헤이의 세 가지 모습: 앉아 있기, 낮잠, 봉투를 안고 알리기">
</p>
<p align="center">
  <img src="screens/desk-wallpaper-en.jpg" width="49%" alt="움직이는 배경화면: 사무실이 바탕화면을 채우고 오른쪽 아래에서 샤오헤이가 알림">
  <img src="screens/desk-saver-en.jpg" width="49%" alt="화면 보호기: 성운 배경과 큰 시계">
</p>

## 🌄 기분 따라 고르는 12가지 배경

오른쪽 「배경(Backdrop)」 버튼에 12가지 배경이 있어요: **기본, 성운, 봄 벚꽃, 여름밤 반딧불, 가을 낙엽, 첫눈, 맑은 바닷가, 해 질 녘 도시, 비 오는 밤 창가, 북유럽 오로라, 베이퍼웨이브, 황무지 오렌지 안개**. 사무실은 그대로, 뒤의 풍경만 바뀌어요. 모든 배경에 은은한 움직임(흩날리는 꽃잎, 깜빡이는 반딧불, 일렁이는 오로라…)이 있고, 어두운 배경에서는 모서리 프레임과 시계가 자동으로 밝은 색으로 바뀝니다. 모두 무료이고, 고른 배경은 이 컴퓨터에 기억돼요.

<p align="center">
  <img src="screens/backdrops-en.jpg" width="100%" alt="배경 패널: 12가지 배경 (황무지 오렌지 안개)">
</p>

## 🎨 풍부한 테마, 클릭 한 번으로 인테리어 변신

배치와 기능은 그대로, 사무실 분위기와 직원 복장만 바뀝니다. 처음 설치하면 「사무실」 테마로 시작하고, 나머지 아홉 가지 테마는 BotOffice 공식 사이트에서 마련할 수 있으며, **새 테마가 계속 나옵니다**. 시즌 한정판도 있고, 새 테마가 나오면 앱 안의 공지로 바로 알려 드립니다.

<table>
  <tr>
    <td align="center" width="33%"><img src="screens/themes/junyi.jpg" alt="군막 작전실"><br><b>군막 작전실</b><br><sub>죽간 스크린과 군기, 회의는 출정식처럼</sub></td>
    <td align="center" width="33%"><img src="screens/themes/mengshou.jpg" alt="동물 도시"><br><b>동물 도시</b><br><sub>횡단보도와 신호등, 직원은 동물 인형 모자</sub></td>
    <td align="center" width="33%"><img src="screens/themes/xingji.jpg" alt="우주선 함교"><br><b>우주선 함교</b><br><sub>창밖엔 행성, KPI를 궤도로</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="screens/themes/nihong.jpg" alt="네온 야시장"><br><b>네온 야시장</b><br><sub>네온과 포장마차, 야근의 동반자</sub></td>
    <td align="center"><img src="screens/themes/senlin.jpg" alt="숲속 오두막"><br><b>숲속 오두막</b><br><sub>나무 벽과 반딧불이, 회의는 모닥불 앞에서</sub></td>
    <td align="center"><img src="screens/themes/shenhai.jpg" alt="심해 기지"><br><b>심해 기지</b><br><sub>창밖엔 물고기, 직원은 황동 잠수 헬멧</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="screens/themes/chashi.jpg" alt="선 다실"><br><b>선 다실</b><br><sub>다다미와 대나무, 일보다 차 한 잔 먼저</sub></td>
    <td align="center"><img src="screens/themes/tianpin.jpg" alt="디저트 공방"><br><b>디저트 공방</b><br><sub>분홍 체크 바닥, 언제든 축하할 준비</sub></td>
    <td align="center"><img src="screens/themes/xmas.jpg" alt="크리스마스 오두막"><br><b>크리스마스 오두막</b><br><sub>시즌 한정: 커다란 달, 창밖을 나는 썰매, 벽난로와 촛불</sub></td>
  </tr>
</table>

> 🆕 **더 많은 테마가 계속 출시됩니다**: 새 테마가 나오면 앱에서 바로 알려 드리고, 시즌 한정판은 그 시즌에만 소장할 수 있습니다.

## 🐈‍⬛ 프런트에 검은 고양이 '샤오헤이'가 왔어요: 애교도 많고 질문에도 답해요

안내 데스크 오른쪽 아래에 빨간 목도리를 두른 검은 아기 고양이가 살아요. 방석 앞에는 넘칠 만큼 수북한 사료 그릇이 있어요(그릇 색은 테마에 맞춰 바뀌어요).

- 🐾 **쓰다듬기**: 마우스를 올리면 손바닥 모양으로 바뀌고, 엉덩이를 들거나 배를 보이며 하트를 날려요. 한가할 땐 졸거나 배를 드러내고 자고, 머리 위로 물고기·나비·주인·싫어하는 강아지가 떠올라요
- 💬 **클릭해서 대화**: 직접 쓰는 대화 모델(DeepSeek, Kimi, Qwen, Zhipu, OpenAI, Gemini, Claude 또는 사용자 지정)을 연결하면 수다 상대, 아이디어 파트너가 되고, BotOffice의 작은 고객센터로서 설치와 사용법도 알려줘요
- 🔁 **예비 모델**: 맨 위가 메인 모델이고, 연결이 안 되면 자동으로 다음 모델로 바꿔요
- 📒 **수첩 기억**: 당신이 말한 중요한 일을 기억해요. 틀린 건 지우고, 직접 알려줄 수도 있어요
- 🌐 **웹 검색**: 켜면 인터넷에서 찾아보고 출처 링크와 함께 답해요. 메인 모델이 DeepSeek이면 따로 키가 필요 없어요
- 💕 **친밀도**: 자주 쓰다듬고 대화할수록 더 달라붙고, 오래 내버려 두면 시무룩해지거나 보고 싶어서 아프기까지 해요

API 키는 당신의 컴퓨터에만 저장돼요. (샤오헤이는 현재 중국어로 말해요)

<p align="center">
  <img src="screens/companion.jpg" width="100%" alt="샤오헤이: 대화창에서 “BotOffice 어떻게 써?”라고 질문">
</p>

## 🌐 공식 사이트: 내 사무실에 사람 뽑기

BotOffice는 두 부분이 하나로 이어진 경험입니다. 데스크톱 앱에서는 **지켜보고**, [botoffice.ai](https://botoffice.ai)에서는 **채용하고 꾸밉니다**. 계정은 하나로 통합니다.

<p align="center">
  <a href="https://botoffice.ai/talent"><img src="screens/site/talent.jpg" width="100%" alt="BotOffice 인재풀: 사원증을 보고 Bot 고르기"></a>
</p>

- 🧑‍💼 **바로 쓸 수 있는 Bot 직원 573명 입주**: 글쓰기, 디자인, 영상 편집, 데이터 모니터링, 메일 관리, 이커머스…… 모두 사원증이 있어 직무·근무 시간·고용 횟수를 한눈에 볼 수 있습니다. 마음에 들면 프롬프트를 복사해 당신의 Agent에 붙여넣기만 하면 바로 출근합니다.
- 🔍 **매일 웹 전체에서 가장 강력한 Skill과 Bot을 발굴**: 매일 웹을 뒤져 가장 쓸모 있는 Skill, Bot, 워크플로를 찾아 직원으로 만들고 인재풀에 계속 추가합니다. 직접 찾아다닐 필요가 없습니다.
- 🧩 **워크플로 단위로 팀 채용**: 샤오훙수 콘텐츠팀, 공식 계정 편집팀, 이커머스 신상품팀… 버튼 하나로 팀 전체를 채용하고, 역할 분담과 인수인계도 이미 설정되어 있습니다.
- 🥇 **골드 직원**: 업계 고수의 워크플로에서 뽑아낸 에이스 직원.
- 💰 **코인 경제**: 매일 출석 체크로 코인을 받고, 직접 길들인 Bot을 임대로 올려 누군가 채용할 때마다 코인을 받습니다.
- 💡 **비즈니스 기회**: 부업 + AI 가이드, 오픈소스 도구, 영상 튜토리얼. 각각에 도와줄 Bot이 짝지어져 있습니다.

## 🔒 데이터는 내 컴퓨터에만

BotOffice는 당신의 컴퓨터에서 실행되며, Grok Bot·Codex·Claude Code·ZCode·WorkBuddy·Hermes·Qoder의 로컬 기록을 **읽어서** 사무실을 그립니다. 대화를 업로드하지 않으며, 당신이 직접 「보내기」「전송」을 누르거나 카드를 파쇄기에 넣을 때만 메시지를 보냅니다. 그 밖에는 이 도구들의 어떤 것도 바꾸지 않습니다. 계정은 멤버십과 구매한 인테리어를 동기화하는 데만 씁니다. CLI 직원에게 일을 맡길 때만 BotOffice가 컴퓨터에서 그 명령줄 도구를 실행하고, 여러분이 정한 권한 안에서만 일하게 해요.

## 📦 다운로드와 설치

> 🆕 **최신 버전은 [Releases](https://github.com/PandoraReads/botoffice/releases/latest)에서 다운로드**: 설치 파일에는 무료 콘텐츠만 들어 있어요. 공식 사이트 계정으로 로그인하면 구매한 테마가 자동으로 내려받아집니다. 이미 설치했다면 「설정 → 정보 → 업데이트 확인」에서 클릭 한 번으로 업그레이드하세요. 새 버전이 있으면 Agent에게 보낼 프롬프트도 함께 보여 줍니다. 복사해서 보내면 다운로드부터 교체까지 대신 해 줘요.

**설치 전에**: 이 컴퓨터에 AI 직원의 출처를 하나 이상 설치하세요. Grok Bot·OpenAI Codex·Claude Code·Zhipu ZCode·Tencent WorkBuddy·Hermes Agent·Qoder 중 무엇이든(여러 개도 OK), 그리고 한 번 이상 대화해 두세요. Node.js 같은 개발 도구는 필요 없습니다.

> [!TIP]
> **Mac 버전은 Apple 서명과 공증을 받았어요(v2.3.1부터)**: 더블클릭하면 바로 열려요. '손상되어 열 수 없습니다'나 '확인되지 않은 개발자' 경고가 나오지 않고, 터미널 명령도 필요 없어요.

### 방법 1: Agent에게 설치 맡기기 (추천)

아래 내용을 내 Agent(Grok Bot, Hermes, Claude Code, Codex 등)에게 복사해 보내면 다운로드, 검증, 설치까지 알아서 해 줍니다.

```text
이 컴퓨터에 BotOffice(AI 직원을 위한 3D 사무실 데스크톱 앱. Grok Bot·Codex·Claude Code·ZCode·WorkBuddy·Hermes·Qoder 지원)를 설치해 주세요:
1. https://github.com/PandoraReads/botoffice/releases/latest 를 열고 내 운영체제에 맞는 설치 파일을 골라 줘:
   - macOS(Apple 실리콘): BotOffice-<버전>-mac-arm64.dmg
   - macOS(Intel): BotOffice-<버전>-mac-x64.dmg
   - Windows: BotOffice-<버전>-win-x64-setup.exe
   페이지에 아직 설치 파일이 없으면 거기서 멈추고 알려 줘. 다른 곳에서 찾지 마.
2. 다운로드한 뒤 같은 페이지의 SHA256.txt로 체크섬을 확인하고, 맞지 않으면 파일을 지우고 알려 줘.
3. 설치: macOS는 BotOffice.app을 「응용 프로그램」에 복사하고, Windows는 setup.exe를 기본 옵션으로 실행해.
4. BotOffice를 열어 주세요. v2.3.1부터 Mac 버전은 Apple 공증을 받아 바로 열려요. 그래도 시스템이 막으면 표시된 메시지를 그대로 알려 주세요. 확인은 제가 직접 할게요. 시스템 보안 설정은 끄지 마세요. Windows SmartScreen이 막으면 어디를 눌러야 하는지 알려 주세요.
5. 로그인 시 자동 실행이나 외부 접속 허용은 설정하기 전에 나한테 먼저 물어봐.
6. 다 되면 다음 단계를 알려 줘: 오른쪽 위 톱니바퀴 → 설정 → 사무실 → 가져오기.
```

### 방법 2: 직접 설치하기

**macOS**

1. [Releases](https://github.com/PandoraReads/botoffice/releases/latest)에서 `BotOffice-<버전>-mac-arm64.dmg`(Apple 실리콘: M1/M2/M3/M4) 또는 `BotOffice-<버전>-mac-x64.dmg`(Intel)를 내려받습니다. 어느 쪽인지 모르겠다면  → 이 Mac에 관하여에서 「칩」 항목을 확인하세요.
2. `.dmg`를 더블클릭하고 **BotOffice**를 「응용 프로그램」 폴더로 드래그합니다.
3. BotOffice를 더블클릭해 열면 끝이에요. v2.3.1부터 Mac 버전은 Apple 서명과 공증을 받아 '손상되었습니다'나 '확인되지 않은 개발자' 경고가 나오지 않아요.

**Windows (Windows 10 이상)**

1. [Releases](https://github.com/PandoraReads/botoffice/releases/latest)에서 `BotOffice-<버전>-win-x64-setup.exe`를 내려받습니다.
2. 더블클릭해 실행합니다. 「Windows의 PC 보호」가 뜨면 「추가 정보」→「실행」을 누르세요.
3. 설치 마법사를 따라가면 바탕화면에 BotOffice 아이콘이 생깁니다.

**설치한 뒤에는**

1. BotOffice를 열고 환영 화면에서 「사무실 입장」을 누릅니다
2. 오른쪽 위 톱니바퀴 → 설정 → 사무실 → **가져오기**, AI 직원이 자동으로 자리에 앉습니다
3. 더 많은 테마와 멤버십 혜택을 열려면 설정에서 공식 사이트 계정으로 로그인하세요. 테마가 자동으로 내려받아집니다

- 컴퓨터를 켜면 자동 실행, 바탕화면 아이콘을 더블클릭하면 바로 사무실로
- 설정 → 정보 → 업데이트 확인. 새 Bot, 테마, 이벤트는 앱 내 공지로 알려 드립니다
- 내려받은 파일을 검증하고 싶다면 릴리스마다 포함된 `SHA256.txt`를 이용하세요

<p align="center">
  <img src="screens/welcome.png" width="58%" alt="첫 실행 환영 화면">
  <img src="screens/settings-member.jpg" width="30%" alt="설정: 멤버십 카드, 사무실 테마와 증축">
</p>

## 자주 묻는 질문

<details><summary><b>Mac에서 "손상되어 열 수 없습니다"라고 나와요. 어떻게 하나요?</b></summary><p>v2.3.1부터 Mac 버전은 Apple 서명과 공증을 받았어요. 최신 버전을 내려받아 더블클릭하면 열려요. 이전 버전에서 이 메시지가 나왔다면 파일이 손상된 게 아니라 macOS가 서명 없는 옛 버전을 막은 거예요. 「설정 → 정보 → 업데이트 확인」에서 최신 버전으로 업데이트하세요. 당장 업데이트하지 않으려면 BotOffice를 「응용 프로그램」에 넣은 뒤 터미널에서 <code>xattr -cr /Applications/BotOffice.app</code>를 실행하고 오른쪽 클릭 → 열기를 누르세요.</p></details>
<details><summary><b>코딩을 할 줄 알아야 하나요?</b></summary><p>아니요. 설치, 가져오기, 배치 모두 화면에서 몇 번 클릭하면 끝납니다.</p></details>
<details><summary><b>BotOffice는 무료인가요?</b></summary><p>앱은 무료이고 기본 「사무실」 테마는 계속 쓸 수 있습니다. 유료는 테마, 증축, 멤버십 혜택입니다. <a href="https://botoffice.ai/pricing">멤버십</a>을 확인하세요.</p></details>
<details><summary><b>어떤 AI 직원을 지원하나요?</b></summary><p>Grok Bot, OpenAI Codex, Claude Code, Zhipu ZCode, Tencent WorkBuddy, Hermes Agent, Qoder입니다. Codex·Claude Code·ZCode·WorkBuddy·Qoder는 프로젝트 폴더마다 직원 한 명이 됩니다. Grok Bot은 그룹 채팅과 사용량도, Hermes는 내장 작업 보드와 token 사용량도 볼 수 있습니다. 출처가 다른 직원도 한 사무실에 앉을 수 있습니다. Claude 데스크톱 앱의 일반 채팅과 Cowork, Qoder의 QBot은 클라우드에 있어 읽을 수 없습니다. 또한 Codex, Claude Code, Cursor CLI, GitHub Copilot CLI 등 20가지 명령줄 도구는 BotOffice 안에서 CLI 직원으로 바로 만들 수 있어요.</p></details>
<details><summary><b>CLI 직원은 가져온 직원과 무엇이 다른가요?</b></summary><p>가져온 직원은 각 도구에서 이미 시작한 대화이고, BotOffice는 컴퓨터에 남은 기록을 읽어요. CLI 직원은 BotOffice 안에서 만드는 직원으로, 명령줄 도구(Codex, Claude Code, Cursor CLI, GitHub Copilot CLI 등 20가지)와 작업 폴더를 골라 두면 일을 맡길 때 BotOffice가 컴퓨터에서 그 도구를 실행해요. 진행 상황, 답장, 중지 버튼은 모두 대화 패널에 있고, 같은 도구로 역할이 다른 직원을 여러 명 만들 수 있어요. <a href="#cli">CLI 직원 알아보기 →</a></p></details>
<details><summary><b>직원이 만든 슬라이드나 문서를 BotOffice 안에서 볼 수 있나요?</b></summary><p>네. 직원이 새로 만들거나 고친 파일은 대화에 납품 목록으로 정리되고, PPT, Word, Excel, 웹 페이지, 오디오, 동영상, 코드를 그 자리에서 미리볼 수 있어요. Markdown은 바로 편집도 돼요. 사무실의 책장을 클릭하면 자료실이 열려 모든 직원의 결과물을 거르고 검색할 수 있고, 내 폴더(Obsidian 보관함 등)도 추가할 수 있어요. <a href="#library">결과물 미리보기와 자료실 보기 →</a></p></details>
<details><summary><b>CLI 직원이 제 파일을 마음대로 바꾸지 않나요?</b></summary><p>만들 때 권한을 고르고, 기본값은 「읽기 전용」이에요. 파일을 읽고 자료를 찾고 질문에 답할 뿐 아무것도 바꾸지 않아요. 「작업 폴더 편집」은 고른 폴더 안에서만 읽고 쓰고 명령을 실행할 수 있고, 「전체 권한」은 이 컴퓨터에서 두 번 확인해야 켤 수 있어요. 권한은 나중에 설정에서 언제든 바꿀 수 있고, 진행 중인 일도 언제든 멈출 수 있어요.</p></details>
<details><summary><b>컴퓨터를 바꾸면 산 테마는요?</b></summary><p>그대로 있습니다. 테마는 계정에 귀속되므로 새 컴퓨터에서 같은 계정으로 로그인하면 다시 다운로드됩니다.</p></details>
<details><summary><b>BotOffice에서 Grok Bot에 메시지를 보냈는데 반응이 없어요</b></summary><p>그 Bot의 Webhook 루틴에 「테스트나 인사 메시지는 기록만 하고 답하지 않기」 같은 규칙이 있는지 확인하세요. 있으면 BotOffice에서 보낸 메시지가 테스트나 인사로 처리돼 기록만 되고 답이 없어서, 안 받은 것처럼 보여요. Grok Bot에서 「Webhook 루틴에서 ‘테스트나 인사 메시지는 기록만 하고 답하지 않기’ 규칙을 지우고, 받는 메시지는 모두 내가 맡긴 일로 처리해 줘」라고 말한 뒤 BotOffice에서 다시 보내 보세요. 그래도 반응이 없으면 다음 항목처럼 Webhook 주소와 키를 확인하세요.</p></details>
<details><summary><b>우체통을 눌러도 반응이 없거나 전달 실패라고 나와요</b></summary><p>먼저 우체통 카드 오른쪽 위 ⚙ 를 눌러 초록색 「Set up」인지 확인하세요. 키가 만료되었다고 나오면 리더에게 최신 Webhook URL과 키를 받아 다시 입력하고, 연결할 수 없다고 나오면 네트워크를 확인한 뒤 「Retry」를 누르세요.</p></details>
<details><summary><b>데스크톱 펫·배경화면·화면 보호기는 어떻게 켜나요? 전기를 많이 쓰나요?</b></summary><p>오른쪽 위 톱니바퀴 → 설정 → 데스크톱에서 스위치 세 개를 따로 켜면 됩니다. 설치판(Mac / Windows)이 필요해요. 펫과 배경화면은 BotOffice와 함께 움직이고, 종료하면 사라집니다. 배경화면은 초당 10~30프레임만 그리고, 가려지면 자동으로 멈춰요. Windows의 배경화면과 화면 보호기는 기본 탑재된 Edge로 표시합니다.</p></details>
<details><summary><b>BotOffice가 토큰을 추가로 쓰나요?</b></summary><p>아니요. 사무실의 직원은 당신이 이미 쓰고 있는 에이전트이고, BotOffice는 컴퓨터에 남은 기록을 읽고 당신이 직접 보낸 메시지를 전달할 뿐 모델을 대신 호출하지 않아요. 프런트 고양이와의 대화는 선택 기능이며, 당신이 넣은 모델과 키를 씁니다. CLI 직원도 마찬가지예요. BotOffice는 명령줄 도구를 실행할 뿐이고, 쓰이는 것은 그 도구에서 이용 중인 여러분의 요금제예요.</p></details>
<details><summary><b>Claude Code와 Codex가 같은 그룹에서 릴레이할 수 있나요?</b></summary><p>네. '사무실 배치'에서 그룹 룸을 만들고 Claude Code, Codex, Grok Bot, ZCode, Hermes 직원을 넣은 뒤 '⚙ 규칙'에서 순서를 정하면, `[DONE]`이라고 쓰는 순간 다음 순서로 넘어갑니다. Grok Bot은 먼저 데스크 카드에서 Webhook을 설정해야 하고, WorkBuddy는 아직 참관만 가능해요. <a href="https://botoffice.ai/en/group-chat">그룹 릴레이 자세히 보기 →</a></p></details>
<details><summary><b>AI 에이전트가 일하고 있는지 한눈에 볼 수 있나요?</b></summary><p>사무실을 열기만 하면 돼요. 일하는 직원 머리 위에는 입력 중 점이, 일을 마치고 당신을 기다리는 직원에게는 '답장 대기'가 켜지고, 아래 종 아이콘의 빨간 숫자는 기다리는 직원 수입니다. 데스크톱 펫을 켜 두면 샤오헤이가 봉투를 안고 알려 줘요.</p></details>
<details><summary><b>데스크톱 펫은 무료인가요?</b></summary><p>무료예요. 샤오헤이는 누구나 쓸 수 있고, 움직이는 배경화면과 화면 보호기는 유료 회원(연간 / 평생) 전용입니다.</p></details>
<details><summary><b>Claude Code나 Codex가 BotOffice를 대신 다루게 하려면?</b></summary><p>「설정 → AI 어시스턴트 연결」을 열고 쓰는 도구에서 「원클릭 연결」을 누른 다음, 그 AI 어시스턴트를 완전히 종료했다가 다시 여세요. 그다음엔 하고 싶은 일을 한마디로 말하면 돼요(직원 만들기, 그룹 만들기, 업무 맡기기 등). 삭제나 「전체 허용」 권한은 항상 사무실에서 먼저 물어봐요. <a href="#mcp">AI 어시스턴트 연결 보기 →</a></p></details>
<details><summary><b>휴대폰에서도 쓸 수 있나요?</b></summary><p>네. iPhone / iPad는 <a href="https://apps.apple.com/us/app/id6844159600">App Store</a>에서 BotOffice를 다운로드(현재 미국만)하고, Android는 <a href="https://github.com/PandoraReads/botoffice/releases/tag/android-test">테스트 APK</a>를 받거나 브라우저로 열면 돼요. 컴퓨터의 「설정 → 휴대폰 / 태블릿」에서 QR 코드를 만들어 스캔하면 연결돼요. <a href="#mobile">휴대폰 / 태블릿 보기 →</a></p></details>
<details><summary><b>Claude Office나 Pixel Agents와 무엇이 다른가요?</b></summary><p>그런 도구는 대부분 픽셀 아트 스타일로 Claude Code를 중심으로 한 시각화예요. BotOffice는 꾸밀 수 있는 3D 사무실로 7가지 출처와 20가지 명령줄 도구를 연결하고, 서로 다른 회사의 에이전트를 한 그룹에서 릴레이시킬 수 있어요. 여러 종류의 에이전트를 함께 쓰면서, 눈에 보이고 정이 가는 작업 공간을 원하는 사람에게 맞습니다. <a href="https://botoffice.ai/en/compare">자세한 비교 보기 →</a></p></details>

## 감사의 말

BotOffice가 이렇게 많은 AI 직원을 한 사무실에 모실 수 있는 건 훌륭한 도구들 덕분입니다(BotOffice는 이 도구들이 당신의 컴퓨터에 남기는 로컬 기록만 읽으며, 각 제품과 공식 제휴 관계는 없습니다. 이름과 상표는 각 소유자에게 있습니다):

- [Grok Bot](https://grok.com): BotOffice의 출발점. 그룹 룸, 사용량 보드, 우체통은 Grok Bot을 위해 만들었습니다.
- [OpenAI Codex](https://openai.com/codex): CLI, Codex 데스크톱, ChatGPT 데스크톱의 Codex 대화가 모두 사무실에 앉을 수 있습니다.
- [Claude Code](https://claude.com/product/claude-code)(Anthropic): CLI와 Claude 데스크톱의 Code 대화가 모두 사무실에 앉을 수 있습니다.
- [Zhipu ZCode](https://github.com/zai-org/ZCode): 오픈 소스 AI 코딩 작업 환경. 작업 상태와 할 일 진행률은 그 로컬 기록에서 가져옵니다.
- [Tencent WorkBuddy](https://www.workbuddy.ai): 데스크톱 업무 Agent. 모든 작업이 사무실에 표시됩니다.
- [Hermes Agent](https://hermes-agent.nousresearch.com)(Nous Research): Hermes의 모든 Bot이 사무실에 앉을 수 있고, 작업 보드도 Hermes 내장 Kanban을 읽습니다.
- [Qoder](https://qoder.com): Qoder의 로컬 대화도 사무실에 앉을 수 있습니다.
- CLI 직원이 쓰는 명령줄 도구: [Google Antigravity CLI](https://antigravity.google), [Cursor CLI](https://cursor.com/cli), [GitHub Copilot CLI](https://github.com/features/copilot/cli), [OpenCode](https://opencode.ai), [Qwen Code](https://github.com/QwenLM/qwen-code), [Kimi Code](https://code.kimi.com), MiniMax Code. BotOffice가 당신의 컴퓨터에서 실행해 일을 시킵니다.
- [Pixabay](https://pixabay.com): 앱의 음악과 효과음 일부는 Pixabay의 로열티 프리 라이브러리에서 왔습니다. 창작자분들께 감사드립니다.
- [마이당의 Bot 타운](https://www.mdldm.club/grok-bots): 일부 Bot 직원의 프롬프트는 Bot 타운을 참고했습니다. 공유해 준 마이당 님께 감사드립니다.

## 라이선스

BotOffice는 무료로 내려받을 수 있는 비공개 소스 소프트웨어입니다. 이 저장소는 설치 파일, 업데이트 공지, 프로젝트 소개만 공개하며 소스 코드는 포함하지 않습니다. 적용되는 조건은 설치 파일에 포함된 LICENSE 파일을 참고하세요.

---

<p align="center">
  <a href="https://botoffice.ai"><img src="logo.svg" width="40" alt="BotOffice"></a><br>
  <b>BotOffice · AI 직원에게 책상 하나씩</b><br>
  <sub><a href="https://botoffice.ai">botoffice.ai</a> · <a href="https://botoffice.ai/talent">인재풀</a> · <a href="https://botoffice.ai/deploy">사무실 꾸미기</a> · <a href="https://botoffice.ai/pricing">멤버십</a></sub><br>
  <sub>© 成都哆元文化传播有限公司</sub>
</p>

<sub>마지막 업데이트: 2026-12-08 · v2.6.0</sub>
