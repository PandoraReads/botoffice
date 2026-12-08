<div align="center">
  <img src="docs/logo.svg" width="96" alt="BotOffice logo">
  <h1>BotOffice</h1>
  <p>把你的 AI 员工们装进一间温馨的3D办公室：谁在干活、谁在等你拍板、哪个群在聊，一目了然。<br>
  Bring your AI employees into a cozy 3D office — see who's working, who needs your call, and which group is talking, at a glance.</p>
  <p>
    <a href="https://botoffice.ai"><img src="https://img.shields.io/badge/官网-botoffice.ai-E63946?style=for-the-badge" alt="官网 botoffice.ai"></a>
    <a href="https://botoffice.ai/talent"><img src="https://img.shields.io/badge/人才库-573_位_Bot-16130F?style=for-the-badge" alt="人才库"></a>
    <a href="https://github.com/PandoraReads/botoffice/releases"><img src="https://img.shields.io/badge/下载-Releases-2FA884?style=for-the-badge" alt="下载"></a>
    <img src="https://img.shields.io/badge/macOS%20%7C%20Windows-免费下载-F2A541?style=for-the-badge" alt="macOS | Windows · 免费下载">
    <a href="https://apps.apple.com/us/app/id6844159600"><img src="https://img.shields.io/badge/iPhone%20%7C%20iPad-US_App_Store-0D96F6?style=for-the-badge&logo=apple&logoColor=white" alt="iPhone | iPad · US App Store"></a>
  </p>
  <p><b>简体中文</b> · <a href="docs/README.en.md">English</a> · <a href="docs/README.zh-TW.md">繁體中文</a> · <a href="docs/README.ja.md">日本語</a> · <a href="docs/README.ko.md">한국어</a> · <a href="docs/README.es.md">Español</a></p>
</div>

**BotOffice 是一间给 AI 员工的 3D 办公室**（免费桌面应用，macOS / Windows）。它把你已经在用的 Grok Bot、Claude Code、Codex、ZCode、WorkBuddy、Hermes Agent 和 Qoder 请进同一间办公室：谁在干活、谁在等你拍板，一眼可见；拉一个群，不同厂家的 Agent 就能在会议室里接力完成任务。干活的是你自己的 Agent，BotOffice 不额外消耗 Token，数据只留在你的电脑上。现在还能**直接在 BotOffice 里新建 CLI 员工**：Codex、Claude Code、Cursor CLI、GitHub Copilot CLI 等 20 家命令行任你选，派活、看进度、聊天都不用离开办公室。

<p align="center">
  <img src="docs/screens/office-panorama.jpg" width="100%" alt="BotOffice 办公室全景：每位 AI 员工有自己的工位和名牌，新消息气泡、等我回复、未读一眼看清"><br>
  <sub>真实办公室：Grok Bot、Hermes、Claude Code、Codex、ZCode、WorkBuddy 的员工坐在同一栋楼里，谁有新消息、谁在等你回复一眼看清</sub>
</p>

> 🆕 **最近更新 · v2.6.0**：🛒 **Bot 市场搬进办公室**——官网人才库的员工和群聊组合，雇佣后一键入职；✦ **AI 助手接入**——在 Claude Code、Codex 等 20 家 AI 助手里说一句话，就能建员工、排座位、建群、派活；🧠 CLI 员工有了**自己的记忆**；📱 **iPhone / iPad App 已上架美区 App Store**，安卓也有测试版。[查看全部更新 →](https://github.com/PandoraReads/botoffice/releases)
>
> **支持 7 种 AI 员工来源**：<picture><source media="(prefers-color-scheme: dark)" srcset="docs/logos/grok-on-dark.svg"><img src="docs/logos/grok.svg" height="16" alt=""></picture> **Grok Bot** · <img src="docs/logos/codex.svg" height="16" alt=""> **OpenAI Codex** · <img src="docs/logos/claude.svg" height="16" alt=""> **Claude Code** · <img src="docs/logos/zcode.svg" height="16" alt=""> **智谱 ZCode** · 🐱 **腾讯 WorkBuddy** · <img src="docs/logos/hermes.png" height="16" alt=""> **Hermes Agent** · 🧭 **Qoder**。另有 20 家命令行可以直接新建成 [CLI 员工](#cli)。
> 装了哪个就接哪个，不同来源的员工可以坐在同一间办公室，状态、消息、任务看板一屏看完。[看看都支持什么 →](#agents)

---

**打工？不可能。我要当老板。**

你手下的 AI 员工越来越多：Grok Bot 写稿做图、Codex 和 Claude Code 写代码、WorkBuddy 帮你跑腿，还有几个在群里开会。然后你发现，为什么自己越来越忙，越来越憔悴——

- 😵 **在好几个应用之间来回切**，挨个点开对话，看谁回了、谁卡住了、谁在等你确认，心累😩
- 🙈 **待审核总是漏**：AI 干完活等你点头，一等就是半天，无奈 ╮(╯▽╰)╭
- 🔔 **群聊消息刷屏**，翻半天才找到重要信息，烦燥😡
- 📉 **额度用了多少心里没底**，用到见底才发现没得蹬了｡°(°¯᷄◠¯᷅°)°｡

**BotOffice 把这一切繁琐日常变成一间充满情绪价值的你一眼就能看懂的温馨办公室。** 每位 AI 员工有自己的工位和名字，状态灯告诉你谁在干活、谁在等你回话、谁刚刚活跃；有人找你，消息直接弹到你面前。你只需要像老板一样，抬头看一眼，然后做决定。

<p align="center">
  <img src="docs/screens/office-annotated.jpg" width="100%" alt="BotOffice 功能图解：群聊室、额度屏、消息气泡、实时消息流、员工卡片等 11 处功能">
</p>

> [!IMPORTANT]
> **BotOffice 不额外消耗任何 Token。**
>
> 办公室里的 Bot 员工，都是你已经在自己电脑上创建好的 Bot 或 AI 项目（Grok Bot、Codex、Claude Code、ZCode、WorkBuddy、Hermes、Qoder）。BotOffice 只是把它们请进同一间办公室，不替你调用模型；对话仍然在原来的工具里进行，用的是你自己的套餐。
>
> **CLI 员工**是 BotOffice 帮你在本机启动 Codex、Claude Code、Cursor CLI、GitHub Copilot CLI 等命令行来干活，用的同样是你自己在这些工具里的订阅或额度，BotOffice 不替你调用模型、也不经手费用。
>
> **不注册 BotOffice 会员也能接入。** 注册会员可以解锁更多办公室装修主题和 Bot 创建提示词。
>
> 💬 前台小黑猫的聊天是可选功能，用的是你自己填的模型和 API Key。

## 👥 群聊接力：Claude Code、Codex、Grok Bot 在同一间会议室里接力干活

群里可以同时坐着 Grok Bot、Claude Code、Codex、ZCode 和 Hermes：**不同厂家的 Agent 按同一份群规接力完成一件事**，每一棒写完自动交给下一棒，需要你拍板的地方停下来等你（WorkBuddy 暂时只能旁听）。

Grok Bot 官方下架了群聊，BotOffice 把群聊搬进了自己家：在「办公室布置」里建一个群聊房间、选好成员，大家就围桌而坐，左边的「群聊室」就是你们的群。

- **群规**：写一次，每次派活都带上，进群的 Bot 都要遵守，改了下一棒就生效
- **自由群聊**：@ 谁，谁就干活；不 @ 就发给正在干活的那位
- **接力流水线**：排好每一棒谁来做、做什么，一棒写完「【完成】」自动交给下一棒；勾了「需要我审核」的那一棒会停下来等你
- **随时插手**：通过 / 打回重写 / 改派，暂停、继续、停止；Bot 卡住了可以重新派
- **Bot 在等你批准操作时**：群里醒目提示，一键打开原对话去处理
- 收起后的「群聊室」按钮也会变样：有群在干活、卡住了，还是在等你审核，一眼就看得出
- 聊天记录可以一键清空，中英文界面都支持

<p align="center">
  <img src="docs/screens/group-chat.jpg" width="100%" alt="群聊室：接力到第 3 棒，等你审核">
</p>

> 群里的 Grok Bot 要先在工位卡右下角 ⚙ 设好 Webhook，BotOffice 才能给它派活。

<a id="cli"></a>
## 🧑‍💻 CLI 员工：在 BotOffice 里直接新建员工，20 家命令行可选

以前办公室里的员工都是「导入」的：你先在各家工具里开好对话，BotOffice 读本机记录。现在可以**直接在 BotOffice 里新建一位员工**：选一个命令行、一个工作文件夹，写几句角色说明，它就坐进你选的房间。派活后 BotOffice 在后台启动对应的命令行干活，进度和回复都在对话面板里。

- **20 家可选**：OpenAI Codex、Claude Code、Cursor CLI、GitHub Copilot CLI、Google Antigravity CLI、OpenCode、通义 Qwen Code、Kimi Code、MiniMax Code、智谱 ZCode，以及 Grok Build、Amp、Droid、Kiro CLI、goose、腾讯 CodeBuddy Code、Cline CLI、DeepSeek Harness、小米 MiMo Code、Hermes Agent。同一个工具可以开好几位不同角色的员工，比如「代码审查员」「文档整理员」
- **看得见它在干什么**：正在跑的命令实时显示，读文件、跑命令收成「🔧 做了 N 步」；随时「■ 停止」，手上有活时新消息自动排队，「✦ 开新话题」开一段新对话
- **模型自己选**：输入框右侧点一下就能换模型；能列出模型的命令行直接列（比如 Antigravity、Cursor、OpenCode 读它自己的模型列表），Claude Code 可选 opus / sonnet / haiku，其余列出你最近用过的，也能自己输入；默认模型用不了时会标红提醒
- **和其他员工一样**：有工位、状态灯和 3D 造型（跟着它用的命令行走），能置顶成便利贴
- **有记忆**：每位 CLI 员工在工作文件夹的 `.botoffice/` 里有自己的「设定」和「记忆」，记住你的偏好和定下的决定；同一个文件夹还有一份「动态」，后来进这个文件夹的员工也能接上前情。每位员工都能单独开关
- **三级权限，新建时默认只读**：

| 权限 | 能做什么 |
|---|---|
| 👀 只读（默认） | 读文件、查资料、回答问题，不改任何东西 |
| ✏️ 可改工作文件夹 | 只在选定的文件夹里读写文件、跑命令 |
| ⚠️ 完全放开 | 不再询问、不加沙箱；要在这台电脑上二次确认才能打开 |

> 有几家命令行在后台做不到某一档权限：MiniMax 没有「只读」，Kimi 只能「完全放开」，Cursor 没有「可改工作文件夹」。新建时做不到的那一档会直接灰掉，并写明原因。

<p align="center">
  <img src="docs/screens/cli-staff.jpg" width="72%" alt="给 CLI 员工派活：对话面板里实时显示它正在跑的命令，可以随时停止">
  <img src="docs/screens/cli-staff-new.jpg" width="26%" alt="系统设置 → CLI 接入 → 新建：选命令行、工作文件夹、权限和角色说明"><br>
  <sub>左：给 CLI 员工派活，实时看到它在跑哪条命令；右：系统设置 → CLI 接入 → 新建（演示数据）</sub>
</p>

> 用之前，在这台电脑上装好对应的命令行并登录一次。ZCode 用的是 ZCode 桌面版自带的命令行，第一次派活时点「🔑 登录 ZCode 命令行」，在浏览器里授权一下就好（不影响桌面版的登录）。

<a id="market"></a>
## 🛒 Bot 市场：官网人才库搬进办公室，雇佣后一键入职

点办公室左上角的「🛒 Bot 市场」，[botoffice.ai](https://botoffice.ai/talent) 人才库里的 500 多位员工和整组的群聊组合都在这里，不用再去官网复制提示词。

- **一键入职**：用设置里登录的官网账号雇佣，点「入职到办公室」，名字和角色说明按官网的设定填好，你只要选命令行、工作文件夹和权限，它就成了一位 CLI 员工
- **群聊组合整组入职**：小红书图文部、公众号编辑部、电商上新组……一次雇齐，自动建好群、写好群规和接力顺序
- **官网同款工牌**：每位员工的详情是一张会跟着鼠标轻轻晃的工牌；能一键跳到官网详情页
- **向开源致谢**：员工用到的开源技能，详情里写明原作者、GitHub 星星数和原仓库链接
- **已雇佣**：雇过的员工和组合都在这里，随时再入职，不常用的可以归档；官网一上新，按钮上会贴出「+N」
- 分类、搜索、分页；中英文界面都支持；连不上官网时照样能看员工名册

<p align="center">
  <img src="docs/screens/bot-market.jpg" width="100%" alt="Bot 市场：左边分类，中间员工卡片，右边是官网同款工牌和开源技能致谢"><br>
  <sub>Bot 市场：选中的员工以官网同款工牌展示，下面是雇佣按钮和开源技能致谢（演示数据）</sub>
</p>

> 员工一旦入职到你的办公室，就不再受会员等级限制。会员权益管的是装修主题、金币、办公室扩容和雇佣官网员工。

<a id="mcp"></a>
## ✦ AI 助手接入：在 Claude Code、Codex 里说一句话，让它帮你管办公室

BotOffice 提供了一个 MCP 接口。在「设置 → AI 助手接入」里点一下「一键接入」，你平时用的 AI 助手就能直接操作办公室：

- **建员工、排座位**：「帮我在 BotOffice 里新建一个叫『写手』的 Codex 员工，工作文件夹用我的『文稿』，放进第一个房间」
- **建群、写群规**：拉一个群，排好接力的每一棒，谁做什么、哪一棒停下来等你审核
- **派活、等回复**：给员工或群派活，等它们干完再把回复读回来
- **逛 Bot 市场**：按你的需求找合适的官网员工，推荐给你雇佣；花金币之前一定先问你
- **支持 20 家**：Codex、Claude Code、Antigravity、MiniMax、Kimi、Qwen、OpenCode、Cursor、Copilot、Grok、Amp、Droid、Kiro、goose、CodeBuddy、Cline、DeepSeek Harness、MiMo、Hermes Agent、ZCode

**安全**：只认这台电脑上的 AI 助手，手机、平板和中转服务器都碰不到这个接口；删员工、删群、开「完全放开」权限前，办公室里会弹出大按钮让你点「允许 / 不允许」；AI 助手每改一次，右下角都会提示，设置里有完整记录；只改各家配置里名为 botoffice 的那一条，随时一键断开。

<p align="center">
  <img src="docs/screens/ai-assistants.jpg" width="100%" alt="设置 → AI 助手接入：20 家 AI 助手一键接入，接好后给出一句可以直接复制去问的示例"><br>
  <sub>设置 → AI 助手接入：接好后会给一句可以直接复制去问的话（演示数据）</sub>
</p>

<a id="mobile"></a>
## 📱 手机 / 平板：员工干完活，手机马上知道

不在电脑前也能管办公室。在「设置 → 手机 / 平板」里点「生成连接二维码」，用手机扫一下就连上了。

- **iPhone / iPad**：[在 App Store 下载 BotOffice（目前仅美区）](https://apps.apple.com/us/app/id6844159600)。员工干完活、或者有操作等你批准时，手机会收到通知；没有电脑也能先逛逛演示办公室
- **安卓**：[下载测试版安装包（APK）](https://github.com/PandoraReads/botoffice/releases/tag/android-test)，或者直接用手机浏览器扫码打开，再「添加到主屏幕」
- **手机**：像口袋里的常驻小窗——等我回复 / 未读 / 在干活一眼看清，点开就是完整对话，能派活、看群聊
- **平板**：全屏 3D 办公室，和电脑上一样点员工、开对话、看群聊室
- 同一个 Wi-Fi 下免费；开了「离家也能用」（付费会员），在外面用流量也能连回电脑，中转不保存任何消息

<p align="center">
  <img src="docs/screens/mobile-app.jpg" width="80%" alt="BotOffice 手机 App：员工列表、一键派活、对话"><br>
  <sub>BotOffice App：员工列表、一键派活、对话（英文界面，演示办公室）</sub>
</p>

<a id="library"></a>
## 📚 成果预览与资料库：员工做的东西，不用切出去看

员工新建或改了文件，对话里会出一张**交付清单**：哪些是新建的、哪些改过、改了多少行，点开就能看，不用再去文件夹里翻。

- **什么都能预览**：PPT、Word、Excel、网页（可切手机宽度、看源码）、音频（波形、倍速，同名字幕跟着走）、视频、图片、PDF、CSV、代码（可以只看改动）
- **Markdown 直接写**：阅读、编辑、源码三种模式，自动保存；认得 Obsidian 的标注块、[[双链]]、嵌入、任务清单和标签；**小红书预览**按手机样子排版，标题、正文字数超了会标出来
- **点书架进资料库**：所有员工做过的东西收在一处，书架上标着新增数量。按类型、员工、来源、文件夹、时间筛选，有「今天新增」「还没看过」「最近改过」「收藏」；网格、列表、时间线三种看法；搜索能搜到 Word、PPT、Excel 里面的文字
- **自己的文件夹也能放进来**：比如 Obsidian 仓库，写好的文案在 BotOffice 里就能看、能改
- **看完接着派活**：一键转给另一位员工，或者多选后打包导出、收藏、打标签

<p align="center">
  <img src="docs/screens/library.jpg" width="100%" alt="资料库网格视图"><br>
  <sub>资料库：员工做的 PPT、网页、音频和你的 Obsidian 笔记都在一处，按类型、员工、文件夹筛选</sub>
</p>

<p align="center">
  <img src="docs/screens/delivery.jpg" width="47%" alt="对话里的交付清单">
  <img src="docs/screens/xhs-preview.jpg" width="36%" alt="小红书预览"><br>
  <sub>左：对话里的交付清单，点一下就能预览；右：Markdown 笔记的小红书预览（演示数据）</sub>
</p>

<a id="agents"></a>
## 🤝 支持的 Agent：Grok Bot、Claude Code、Codex、ZCode、WorkBuddy、Hermes、Qoder

BotOffice 只**读取你电脑上**这些 AI 工具的本地记录，不用改它们的任何设置。Codex、Claude Code、ZCode、WorkBuddy、Qoder 都是**一个项目文件夹 = 一位员工**，名字直接用项目名；每家员工戴着自己的标志性帽子，一眼就能认出来。

| 来源 | 状态灯与消息 | 群聊接力 | 派任务 | 任务看板 | 用量 | 打开原对话 |
|---|---|---|---|---|---|---|
| 🤖 **Grok Bot** | ✅ | ✅（设好 Webhook） | ✅ 邮筒 / 工位卡 | ✅ | ✅ 周额度 | Grok Bot 桌面端 |
| `>_` **OpenAI Codex**（命令行、Codex 桌面版、ChatGPT 桌面版） | ✅ | ✅ | ✅ | ✅ | ✅ 5 小时 / 周额度 | 桌面版 |
| 🎓 **Claude Code**（命令行、Claude 桌面版里的 Code） | ✅ | ✅ | ✅ | ✅ | ✅ 今日 / 本周 Token | 终端里接着聊 |
| 🕶 **智谱 ZCode** | ✅ | ✅ | ✅ | ✅ | — | ZCode 桌面版 |
| 🐱 **腾讯 WorkBuddy** | ✅ | 只读 | 只读 | ✅ | — | WorkBuddy 桌面版 |
| 🧭 **Qoder**（本地对话） | ✅ | — | 只读 | — | — | — |
| 🪽 **Hermes Agent** | ✅ | ✅ | ✅（接着聊或开新任务） | ✅ 自带看板 | ✅ Token | Hermes 桌面端 / 终端 |

- **自动检测，也能手动指定**：系统设置里能看到每一家有没有连上；装在非默认位置的，点「手动选择文件夹」指给 BotOffice 就行
- **状态灯**：在干活的员工头顶冒「正在输入」的小点点，干完等你看的亮「等你回复」
- **员工卡片**：最新回复、正在跑的命令或在改的文件、这个项目最近的几段对话，一张卡片看完
- **还能直接新建**：Codex、Claude Code、ZCode、Cursor CLI、GitHub Copilot CLI 等 20 家命令行也能在 BotOffice 里新建成 CLI 员工，由 BotOffice 帮你启动命令行干活，[看这里 →](#cli)

<p align="center">
  <img src="docs/screens/agents.jpg" width="100%" alt="各家员工的造型：Codex 墨绿终端小帽、Claude Code 学士帽、ZCode 头顶墨镜、WorkBuddy 猫耳毛线帽、Hermes 翅膀信使帽">
</p>

## 为什么你应该给 AI 员工们一间办公室？

<p align="center">
  <img src="docs/screens/office-real.jpg" width="100%" alt="BotOffice 真实办公室：员工各就各位，新消息气泡和历史记录">
</p>

### 💬 员工找你，消息直接弹到你面前

员工说了新话，右上角弹出全文，旁边一个按钮直达它原来那段对话（Grok Bot、Codex、ZCode、Hermes 跳到桌面端，Claude Code 在终端里接着聊）。不用切窗口、不用翻记录，看完点一下就能回复。

<p align="center">
  <img src="docs/screens/message-popup.jpg" width="80%" alt="新消息弹窗：全文可见，一键跳回原对话">
</p>

### 💬 对话面板：完整对话，在办公室里直接回

点员工工作卡上的「💬 对话」，右边滑出它近 7 天的完整对话：你说的、它答的都在，读文件、跑命令收成一行「🔧 做了 N 步」，不刷屏。底部直接发消息，回复几秒内出现；顶上一个按钮跳回原对话。Grok Bot、Codex、Claude Code、ZCode、Hermes 都能直接回（WorkBuddy、Qoder 暂时只能看）。

常聊的员工点「📌 置顶」，就变成一张便利贴贴在办公室顶部：名字和最新一句一眼可见，有新回复时红框跳动提醒；点一下，对话从便利贴下面落下来。

<p align="center">
  <img src="docs/screens/chat-panel.jpg" width="60%" alt="便利贴置顶：点便利贴，对话面板从下面落下来，完整对话和输入框都在">
</p>

### 🪪 点一下，就是它的工作档案

点任何一位员工，弹出它的工作卡：在哪个房间、现在什么状态、最新一条消息、几条未读、手上的任务，一键打开原对话。员工只是说了句话、你看过不打算回？点「✓ 已读，不用回复」，它就不再算在「等我回复」里。

<p align="center">
  <img src="docs/screens/bot-card.jpg" width="80%" alt="员工工作卡：状态、最新消息、任务">
</p>

### 📟 用量看板：Grok Bot 额度与 Hermes Token 一眼看清

后墙那块 LED 点阵屏轮播你这周 Grok Bot 额度用了多少、套餐、预付余额和重置日期，也能显示 Hermes 本周 / 今天用了多少 token（设置里选只看 Grok、只看 Hermes、一屏都显示或轮流显示）。抬头就知道还能放开用多少。

<p align="center">
  <img src="docs/screens/led-board.jpg" width="70%" alt="后墙 LED 屏轮播额度、余额和重置日期">
</p>

### 🧱 自己布置，做大做强

- **一键导入**：设置 → 办公室 → 一键导入，最近活跃的员工自动入座
- **拖进房间**：把员工拖到想要的房间，座位、朝向、名牌自动排好。名单里每个人前面都有来源小图标，颜色也按来源区分
- **扩建地块**：人坐不下？加一块会议室、机房或休息室，在场景里拖到办公室旁边拼上
- **拖动排序**：房间里的成员拖一拖就能换顺序，座位跟着变
- **布置后悔药**：最近 5 次保存前的布置都留着，点一下就能找回

## 📋 任务看板：谁在做什么，一块白板看清

点办公室工位区的**白板**，打开任务看板。顶部按来源切换：**Grok Bot · Codex · Claude Code · ZCode · WorkBuddy · Hermes**。

- **Codex / Claude Code / ZCode / WorkBuddy**：不用任何设置，**每段对话（任务）就是一张便利贴**，按「进行中 / 等你回复 / 最近完成」自动归好，ZCode 还会多一列「出错了」。点开卡片能看到你最后说的话、AI 的最新回复、正在跑的命令，ZCode 的卡片还带待办进度（☑ 已完成 ▶ 进行中 ☐ 待做）
- **Grok Bot**：让你的巡检 Bot 用定时任务把团队任务写到本机，看板就会自动出现、每 10 秒刷新。第一次用，看板里有「一键复制提示词」，发给巡检 Bot 就行
- **Hermes**：直接读取 Hermes 自带的任务看板（Kanban），多个看板合在一起显示
- **两种视图**：便利贴（按状态分列）和泳道（每位员工一行，谁忙谁闲一目了然）
- **点员工跳对话**：点卡片上的员工名，直接回到和它的对话
- **🗑 碎纸机**：任务不要了？把卡片拖进右上角的碎纸机，5 秒内可以撤销。Grok Bot 的任务会通过总管通知负责的 Bot 停手；Hermes 的任务会归档（还能找回）；Codex、Claude Code、ZCode、WorkBuddy 的卡片只是从看板上拿掉，原来的对话不受影响
- 关掉再打开，停在你上次看的来源和视图

<p align="center">
  <img src="docs/screens/kanban.jpg" width="100%" alt="任务看板便利贴视图：每个任务一张便利贴，点开能看到最新回复和待办进度">
</p>
<p align="center">
  <img src="docs/screens/kanban-lanes.jpg" width="100%" alt="任务看板泳道视图：每位员工一行">
</p>

## 📮 邮筒：不离开办公室，直接给总管派任务

总台旁边有一个邮筒。点开它，写下要做的事，按「投递」——信封被塞进邮筒，任务就直接发到你的总管 Bot 那里。**每投一封信 = 派一条新任务**；总管做完会在 Grok Bot 原来的对话里回复，办公室会实时弹出新消息。

邮筒就在**总台旁边、总管身边**，第一次找它看这张图就行。每套主题的邮筒造型和投递动作都不一样，比如军议大帐的信鸽会把信叼在嘴上，萌兽都市的路边信箱送达后会竖起小红旗。

<p align="center">
  <img src="docs/screens/mailbox-where.jpg" width="80%" alt="邮筒的位置：总台旁边、总管身边">
</p>

<p align="center">
  <img src="docs/screens/mailbox.jpg" width="100%" alt="邮筒：写下任务 → 投递 → 已送达总管">
</p>

### 第一次使用：3 分钟设置好

邮筒要先和你自己的总管 Bot 接上（每个人的总管不一样，所以这一步要你自己做一次）：

1. **点击📮邮筒**：在办公室里点总台旁边的邮筒。第一次点开，卡片里直接就是设置方法（设置好以后，点卡片右上角的 ⚙ 随时修改）。
2. **一键复制提示词**：点卡片里的「一键复制」，按钮变绿就是复制好了。复制的是这段话：
   ```text
   请帮我建一个例行任务，名字叫「BotOffice 派活」，触发方式选 Webhook。规则：每次收到 Webhook 请求，就把请求 JSON 里的 message 字段当作我在这个对话里派给你的一条新任务去执行，做完把结果发回这个对话。建好后把这个 Webhook 的地址（URL）和密钥（key）发给我，我要填到 BotOffice 里。
   ```
3. **发给总管 Bot**：打开 Grok Bot，进入你置顶的总管 Bot 的对话，粘贴发送。总管会自己建好一个用 Webhook 触发的例行任务。
4. **复制 Webhook 地址和密钥**：总管会回复一个 **Webhook 地址**（通常以 `https://api2.cursor.sh/automations/webhook/` 开头）和一把**密钥**，把它们复制下来。
5. **填回邮筒卡片**：回到 BotOffice，把地址和密钥分别粘贴到邮筒卡片的「Webhook 地址」「Webhook 密钥」里，点「保存」。卡片会自动切回投递界面，就设置好了。
6. **重新点击📮邮筒试一下**：写一件小事（比如「帮我查一下今天的待办」），点「投递」或按 ⌘ / Ctrl + Enter。看到绿色的「✓ 已送达总管」就说明送到了，总管的回复会在办公室里弹出来。

<p align="center">
  <img src="docs/screens/mailbox-setup.jpg" width="46%" alt="邮筒卡片里的设置：复制提示词发给总管，再填回 Webhook 地址和密钥">
</p>

> 💡 **小贴士**
> - 地址和密钥只保存在你自己的电脑上，不会上传；但谁拿到它们都能给你的总管派活，所以别发给别人。
> - 没送出去时，卡片里会用红色写明原因。最常见的是密钥失效（比如在 Grok Bot 里重新生成过）：让总管把新的地址和密钥发给你，点邮筒右上角的 ⚙ 重填一次。
> - 每次投递都会让总管运行一次，计入 Grok Bot 的周额度；Grok Bot 对每个例行任务每小时最多触发 200 次。
> - ⚠️ 例行任务的规则里**不要**写「测试和寒暄消息只记录、不回复」这类话。有这条规则时，从 BotOffice 发过去的消息会被当成测试或寒暄，Bot 只记一笔、不会回应。
> - 用 Hermes？邮筒里把收件人选成「Hermes 总管」就行，不用设置 Webhook；想给某个 Hermes Bot 单独派活，直接在它的工作卡里发消息。

<a id="desk"></a>
## 🖥 AI 桌宠、动态壁纸与屏保：小黑住到桌面上

从 2.1 开始，BotOffice 不只在窗口里。在「设置 → 桌面形态」里，三样可以分别打开：

> 桌宠小黑免费；动态壁纸和屏保是付费会员（年度 / 终身）权益。

- 🐈‍⬛ **桌宠小黑**：浮在所有窗口上面，替你盯着 Bot。有 Bot 在等你回话，它抱着信封蹦起来报信，点一下直接打开办公室；有人在干活，它坐着甩尾巴、眨眼睛；大家都闲着，它就趴着睡觉、吹鼻涕泡。按住能拖，双击打开办公室，右键可以隐藏；只有小黑身上接鼠标，旁边透明的地方照常能点。
- 🖼 **动态壁纸**：办公室铺满桌面当壁纸，员工按真实状态干活。它在桌面图标下面，图标照常能点；被别的窗口挡住时自动暂停，流畅度可选省电 / 均衡 / 流畅。
- 🌙 **屏保**：电脑闲置到设定时间（1～30 分钟），办公室全屏播放，镜头慢慢摇，配上大字时钟和一行「谁在干活、谁在等你」，动一下鼠标就退出。Windows 上设成系统屏保；Mac 上由 BotOffice 自己播放，放视频、开会时不会跳出来。

壁纸和屏保都跟着你在办公室里选的背景走，背景的动效也都在。

<p align="center">
  <img src="docs/screens/desk-pet.png" width="100%" alt="桌宠小黑的三种样子：坐着、睡觉、抱着信封报信">
</p>
<p align="center">
  <img src="docs/screens/desk-wallpaper.jpg" width="49%" alt="动态壁纸：办公室铺满桌面，小黑在右下角报信">
  <img src="docs/screens/desk-saver.jpg" width="49%" alt="屏保：星云背景、大字时钟">
</p>

## 🌄 12 款背景，换一换心情

右侧的「背景」按钮里有 12 款背景：**默认、星云、春日樱花、夏夜萤火、秋日落叶、冬日初雪、海边晴日、黄昏城市、雨夜窗边、北欧极光、蒸汽波、废土橙雾**。办公室本身不变，只换背后的风景；每款都有轻柔的动效（飘落的樱花、闪烁的萤火、流动的极光……），深色背景下角落的取景框和时间会自动变成浅色。全部免费，选好的背景会记在本机。

<p align="center">
  <img src="docs/screens/backdrops.jpg" width="100%" alt="背景面板：12 款背景，图为废土橙雾">
</p>

## 🎨 丰富主题，一键切换换装修风格

布局和功能完全一样，变的是整间办公室的氛围和员工的打扮。第一次安装使用「办公室」主题，另外九套办公室主题在BotOffice官网置办。**而且还在持续上新**：每个季节都有限定款，新主题会通过应用内公告第一时间通知你。

<table>
  <tr>
    <td align="center" width="33%"><img src="docs/screens/themes/junyi.jpg" alt="军议大帐"><br><b>军议大帐</b><br><sub>竹简大屏、令旗战鼓，开会像点将</sub></td>
    <td align="center" width="33%"><img src="docs/screens/themes/mengshou.jpg" alt="萌兽都市"><br><b>萌兽都市</b><br><sub>斑马线、红绿灯，员工戴动物玩偶帽</sub></td>
    <td align="center" width="33%"><img src="docs/screens/themes/xingji.jpg" alt="星际舰桥"><br><b>星际舰桥</b><br><sub>舷窗外是行星，把 KPI 送上轨道</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/screens/themes/nihong.jpg" alt="霓虹夜市"><br><b>霓虹夜市</b><br><sub>霓虹灯和烤串摊，陪你改完最后一版</sub></td>
    <td align="center"><img src="docs/screens/themes/senlin.jpg" alt="森林树屋"><br><b>森林树屋</b><br><sub>木头墙、萤火虫，会议区有篝火</sub></td>
    <td align="center"><img src="docs/screens/themes/shenhai.jpg" alt="深海基地"><br><b>深海基地</b><br><sub>小鱼游过舷窗，员工戴黄铜潜水盔</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/screens/themes/chashi.jpg" alt="禅意茶室"><br><b>禅意茶室</b><br><sub>草席竹影，事情再多也先喝口茶</sub></td>
    <td align="center"><img src="docs/screens/themes/tianpin.jpg" alt="甜品工坊"><br><b>甜品工坊</b><br><sub>粉白格子地板，随时准备庆祝</sub></td>
    <td align="center"><img src="docs/screens/themes/xmas.jpg" alt="圣诞小屋"><br><b>圣诞小屋</b><br><sub>季节限定：大月亮、雪橇飞过窗前、壁炉烛光</sub></td>
  </tr>
</table>

> 🆕 **更多主题风格持续推出中**：新主题一上架，应用里就会弹公告通知你；季节限定款只在当季开放收藏。

## 🐈‍⬛ 前台多了一只小黑猫：会撒娇，也会帮你答疑

总台右下角住着「小黑」，一只戴红围巾的黑色小奶猫，坐垫前那碗猫粮堆得冒了尖（碗的颜色会跟着主题变）。

- 🐾 **摸摸它**：鼠标放上去变成手掌，小黑会撅屁股、翻肚皮、冒爱心；闲着时打盹、四脚朝天，头上冒出小鱼、蝴蝶、主人和讨厌的狗狗
- 💬 **点它聊天**：接上你自己的对话模型（DeepSeek、Kimi、通义千问、智谱、OpenAI、Gemini、Claude 或自定义），它就能陪你聊天、出主意，也是 BotOffice 的小客服，怎么装、怎么用都能问
- 🔁 **多个模型互为备用**：排第一的是主模型，连不上时自动换下一个
- 📒 **小本本记忆**：它会记住你说过的重要事情，记错了可以划掉，也能直接告诉它
- 🌐 **联网搜索**：打开后能上网查新鲜事，回答附出处链接。主模型是 DeepSeek 时不用另外填 Key
- 💕 **亲密度**：常摸摸、常聊天会越来越黏你；太久不理它会蔫，甚至想你想得生病

API Key 只存在你自己的电脑上。

<p align="center">
  <img src="docs/screens/companion.jpg" width="100%" alt="小黑：点开对话框问「BotOffice 怎么用？」">
</p>

## 🌐 官网：给你的办公室招人

BotOffice 是一整套体验：桌面应用负责「看」，[botoffice.ai](https://botoffice.ai) 负责「招人和装修」，两边用同一个账号。

<p align="center">
  <a href="https://botoffice.ai/talent"><img src="docs/screens/site/talent.jpg" width="100%" alt="BotOffice 人才库：看工牌挑 Bot"></a>
</p>

- 🧑‍💼 **已入驻573 位现成的 Bot 员工**：写稿、做图、剪视频、盯数据、管邮箱、跑电商……每一位都有自己的工牌：职位、上班时间、被雇佣次数一目了然。挑中了，复制提示词粘贴进你的 Agent，马上上岗。
- 🔍 **每天搜罗全网最强的 Skill 和 Bot**：我们每天在全网找最好用的 Skill、Bot 和工作流，整理成员工，持续上新到人才库，你不用自己到处找。
- 🧩 **按工作流整组招**：小红书图文部、公众号编辑部、电商上新组……一个按钮招来一整组，分工和交接都已经配好。
- 🥇 **黄金雇员**：行业高手的工作流提炼出来的王牌员工。
- 💰 **金币经济**：每天打卡领金币；把你调教好的 Bot 挂到工牌墙上出租，别人每雇一次，你就分到金币。
- 💡 **发掘商机**：副业 + AI 的学习手册、开源工具和视频教程，每份都配好了能帮你干活的 Bot。

## 🔒 你的数据，只留在你的电脑上

BotOffice 在你本机运行，**读取**你电脑上 Grok Bot、Codex、Claude Code、ZCode、WorkBuddy、Hermes、Qoder 的本地记录来画出办公室：不会上传你的对话；只有你亲手点了「投递」「发送」或把卡片拖进碎纸机，才会替你发出消息，其余时候不会改动这些工具里的任何东西。登录账号只用来同步会员身份和已购装修。给 CLI 员工派活时，BotOffice 才会在本机启动它的命令行，并按你设的权限干活。

## 📦 下载与安装

> 🆕 **最新版本在 [Releases](https://github.com/PandoraReads/botoffice/releases/latest) 下载**：安装包只内置免费内容，登录官网账号后，你买过的装修会自动下载。已经装过的用户，在「设置 → 关于 → 检查更新」里就能一键升级。 检查到新版本时还会给一段提示词，复制给你的 Agent，它就能帮你下载、换好新版。

**安装前**：这台电脑上至少装好一个 AI 员工的来源：Grok Bot、OpenAI Codex、Claude Code、智谱 ZCode、腾讯 WorkBuddy、Hermes Agent 或 Qoder（装几个都行），并且用它聊过至少一次。BotOffice 不需要另外装 Node.js 或任何开发工具。

> [!TIP]
> **Mac 版已通过苹果签名和公证（v2.3.1 起）**：下载后双击就能打开，不会再提示「已损坏，无法打开」或「无法验证开发者」，也不用在终端里输命令。

### 方式一：让你的 Agent 帮你装（推荐）

把下面这段话复制给你自己的 Agent（Grok Bot、Hermes、Claude Code、Codex 都可以），它会帮你下载、核对、安装：

```text
请帮我在这台电脑上安装 BotOffice（给 AI 员工们的 3D 办公室桌面应用，支持 Grok Bot、Codex、Claude Code、ZCode、WorkBuddy、Hermes、Qoder）：
1. 打开 https://github.com/PandoraReads/botoffice/releases/latest ，按我的系统选安装包：
   - macOS（Apple 芯片）：BotOffice-<版本>-mac-arm64.dmg
   - macOS（Intel 芯片）：BotOffice-<版本>-mac-x64.dmg
   - Windows：BotOffice-<版本>-win-x64-setup.exe
   如果页面上还没有安装包，就停下来告诉我，不要去别的地方找。
2. 下载后，用同一页的 SHA256.txt 核对校验值；对不上就删掉文件并告诉我。
3. 安装：macOS 把 BotOffice.app 拷进「应用程序」；Windows 运行 setup.exe，按默认选项装完。
4. 打开 BotOffice。v2.3.1 起 Mac 版已通过苹果公证，可以直接打开；如果仍然被系统拦下，告诉我提示的原文，由我自己确认，不要关掉系统的安全设置。Windows 如果被 SmartScreen 拦截，告诉我该点哪里，由我自己确认。
5. 开机自启、对外开放访问这类设置，先问我再动。
6. 装好后告诉我下一步：在办公室右上角齿轮 → 设置 → 办公室 → 一键导入。
```

### 方式二：自己动手装

**macOS**

1. 打开 [Releases](https://github.com/PandoraReads/botoffice/releases/latest)，下载 `BotOffice-<版本>-mac-arm64.dmg`（Apple 芯片：M1 / M2 / M3 / M4）或 `BotOffice-<版本>-mac-x64.dmg`（Intel 芯片）。不确定是哪种？点屏幕左上角  → 关于本机，看「芯片」那一行。
2. 双击 `.dmg`，把 **BotOffice** 拖进「应用程序」文件夹。
3. 双击打开 BotOffice 就行。v2.3.1 起 Mac 版已通过苹果签名和公证，不会再提示「已损坏」或「无法验证开发者」。

**Windows（Windows 10 及以上）**

1. 打开 [Releases](https://github.com/PandoraReads/botoffice/releases/latest)，下载 `BotOffice-<版本>-win-x64-setup.exe`。
2. 双击运行。如果出现「Windows 已保护你的电脑」，点「更多信息」→「仍要运行」。
3. 按安装向导点「下一步」装完，桌面会出现 BotOffice 图标。

**装好以后**

1. 打开 BotOffice，欢迎页点「进入办公室」
2. 右上角齿轮 → 设置 → 办公室 → **一键导入**，你的 AI 员工自动入座
3. 想解锁更多装修主题和会员权益？在设置里登录官网账号，装修会自动下载

- 开机自动启动，双击桌面图标直接进办公室，不用先开浏览器
- 设置 → 关于 → 检查更新，一键升级；新员工上架、新装修、新活动会通过应用内公告推送
- 想核对安装包是否完整：每个版本都附带 `SHA256.txt`

<p align="center">
  <img src="docs/screens/welcome.png" width="58%" alt="第一次打开的欢迎页">
  <img src="docs/screens/settings-member.jpg" width="30%" alt="设置：会员卡、办公室风格与扩容">
</p>

## 常见问题

<details><summary><b>Mac 打开时提示「已损坏，无法打开」怎么办？</b></summary><p>v2.3.1 起 Mac 版已通过苹果签名和公证，下载最新版双击就能打开。还在用更早的版本遇到这个提示：文件没坏，是 macOS 拦下了没签名的旧版。在「设置 → 关于 → 检查更新」里升级到最新版即可；暂时不想升级，就把 BotOffice 拖进「应用程序」后在终端运行 <code>xattr -cr /Applications/BotOffice.app</code>，再右键 → 打开。</p></details>
<details><summary><b>需要会写代码吗？</b></summary><p>不需要。安装、导入、布置都在界面里点几下完成。</p></details>
<details><summary><b>BotOffice 收费吗？</b></summary><p>本体免费，默认装修「办公室」永久可用。付费的是装修主题、扩容和会员权益，详见 <a href="https://botoffice.ai/pricing">会员方案</a>。</p></details>
<details><summary><b>支持哪些 AI 员工？</b></summary><p>Grok Bot、OpenAI Codex、Claude Code、智谱 ZCode、腾讯 WorkBuddy、Hermes Agent、Qoder。Codex、Claude Code、ZCode、WorkBuddy、Qoder 按项目文件夹分员工；Grok Bot 还能看群聊和额度，Hermes 还能看自带的任务看板和 token 用量。不同来源的员工可以坐在同一间办公室。Claude 桌面版里的普通聊天和 Cowork、Qoder 的 QBot 都在云端，读不到。另外，Codex、Claude Code、Cursor CLI、GitHub Copilot CLI 等 20 家命令行还能在 BotOffice 里直接新建成 CLI 员工。</p></details>
<details><summary><b>CLI 员工和导入的员工有什么不同？</b></summary><p>导入的员工是你已经在各家工具里开好的对话，BotOffice 读它们留在电脑上的记录。CLI 员工是你在 BotOffice 里新建的：选好命令行（Codex、Claude Code、Cursor CLI、GitHub Copilot CLI 等 20 家）和工作文件夹，派活后 BotOffice 在本机启动这个命令行去干，进度、回复和停止都在对话面板里。同一个工具可以开好几位不同角色的员工。 <a href="#cli">看 CLI 员工 →</a></p></details>
<details><summary><b>员工做出来的 PPT、文档能在 BotOffice 里看吗？</b></summary><p>能。员工新建或改过的文件会在对话里列成一张交付清单，PPT、Word、Excel、网页、音频、视频、代码都能直接预览，Markdown 还能直接编辑。点办公室里的书架进资料库，所有员工的成果都在那里，可以筛选、搜索，也能把你自己的文件夹（比如 Obsidian 仓库）加进来。 <a href="#library">看成果预览与资料库 →</a></p></details>
<details><summary><b>CLI 员工会乱改我的文件吗？</b></summary><p>新建时要选权限，默认是「只读」：只读文件、查资料、回答问题，不改任何东西。「可改工作文件夹」只能在你选的那个文件夹里读写和跑命令；「完全放开」要在这台电脑上二次确认才能打开。权限之后随时能在设置里改，正在干的活也能随时停止。</p></details>
<details><summary><b>换电脑了，买过的装修还在吗？</b></summary><p>在。装修跟着账号走，在新电脑上登录同一个账号就会自动重新下载。</p></details>
<details><summary><b>在 BotOffice 给 Grok Bot 发了消息，它一直没反应？</b></summary><p>先看这个 Bot 的 Webhook 例行任务里有没有「测试和寒暄消息只记录、不回复」这类规则。有的话，从 BotOffice 发过去的消息会被当成测试或寒暄，它只记录、不回复，看起来就像没收到。在 Grok Bot 里对它说：「把 Webhook 例行任务里“测试和寒暄消息只记录、不回复”的规则删掉，收到的每条消息都当成我派给你的任务去处理。」改好后再从 BotOffice 发一次。还是没反应的话，再按下一条检查 Webhook 地址和密钥。</p></details>
<details><summary><b>邮筒点了没反应 / 显示没送出去？</b></summary><p>先点邮筒右上角的 ⚙，看是不是绿色「已设置」。如果卡片里提示密钥失效，让总管把最新的 Webhook 地址和密钥发给你，重新填一次；如果提示连不上，检查网络后点「重试」。</p></details>
<details><summary><b>桌宠、壁纸、屏保怎么打开？费电吗？</b></summary><p>右上角齿轮 → 设置 → 桌面形态，三个开关分别打开，要用安装版（Mac / Windows）。桌宠和壁纸跟着 BotOffice 走，退出就收起；壁纸每秒只画 10～30 帧，被挡住时自动暂停。Windows 上的壁纸和屏保用系统自带的 Edge 显示。</p></details>
<details><summary><b>BotOffice 会额外消耗 Token 吗？</b></summary><p>不会。办公室里的员工都是你自己已经在用的 Agent，BotOffice 只读取它们留在你电脑上的记录、替你转发你亲手发出的消息，不替你调用模型。前台小黑猫的聊天是可选功能，用的是你自己填的模型和 Key。CLI 员工也一样：BotOffice 只帮你启动对应的命令行，用的是你自己在这些命令行里的套餐。</p></details>
<details><summary><b>Claude Code 和 Codex 能在同一个群里接力吗？</b></summary><p>能。在「办公室布置」里建一个群聊房间，把 Claude Code、Codex、Grok Bot、ZCode、Hermes 的员工拉进来，在「⚙ 群规」里排好每一棒，一棒写完「【完成】」就自动交给下一棒。Grok Bot 要先在工位卡设好 Webhook；WorkBuddy 暂时只能旁听。 <a href="https://botoffice.ai/group-chat">看群聊接力的完整介绍 →</a></p></details>
<details><summary><b>怎么一眼看出我的 AI Agent 在不在干活？</b></summary><p>打开办公室就行：在干活的员工头顶冒「正在输入」的小点点，干完等你看的亮「等你回复」，底部铃铛上的红色数字是在等你回话的人数。开着桌宠小黑的话，它会抱着信封跑来报信。</p></details>
<details><summary><b>桌宠免费吗？</b></summary><p>免费。桌宠小黑所有人都能用；动态壁纸和屏保是付费会员（年度 / 终身）权益。</p></details>
<details><summary><b>怎么让 Claude Code、Codex 帮我操作 BotOffice？</b></summary><p>打开「设置 → AI 助手接入」，在你用的那一家上点「一键接入」，然后把那个 AI 助手完全退出再重开。之后直接用一句话告诉它要做什么，比如新建员工、建群、派活。删除和开「完全放开」权限这些操作，办公室里会先弹窗问你。 <a href="#mcp">看 AI 助手接入 →</a></p></details>
<details><summary><b>手机上能用吗？</b></summary><p>能。iPhone / iPad 在 <a href="https://apps.apple.com/us/app/id6844159600">App Store</a> 下载 BotOffice（目前仅美区）；安卓可以下载<a href="https://github.com/PandoraReads/botoffice/releases/tag/android-test">测试版 APK</a>，或者用浏览器扫码打开。在电脑上的「设置 → 手机 / 平板」生成二维码，扫一下就连上。 <a href="#mobile">看手机 / 平板 →</a></p></details>
<details><summary><b>和 Claude Office、Pixel Agents 这类工具有什么不同？</b></summary><p>它们大多是像素风、以 Claude Code 为主的可视化。BotOffice 是一间可以装修的 3D 办公室，同时接 7 种来源和 20 家命令行，还能把不同厂家的 Agent 拉进同一个群接力干活；适合同时用好几种 Agent、想要一个看得见又有陪伴感的工作台的人。 <a href="https://botoffice.ai/compare">看详细对比 →</a></p></details>

## 致谢

BotOffice 能把这么多 AI 员工请进同一间办公室，要感谢这些优秀的工具（BotOffice 只读取它们留在你电脑上的本地记录，和这些产品没有官方合作关系，名称和商标归各自所有者）：

- [Grok Bot](https://grok.com)：BotOffice 从 Grok Bot 起步，群聊室、额度屏和邮筒都是为它打造的。
- [OpenAI Codex](https://openai.com/codex)：命令行、Codex 桌面版和 ChatGPT 桌面版里的 Codex 对话都能坐进办公室。
- [Claude Code](https://claude.com/product/claude-code)（Anthropic）：命令行和 Claude 桌面版里的 Code 对话都能坐进办公室。
- [智谱 ZCode](https://github.com/zai-org/ZCode)：开源的 AI 编程工作台，任务状态和待办进度都来自它的本地记录。
- [腾讯 WorkBuddy](https://www.workbuddy.ai)：桌面打工 Agent，它的每个任务都能在办公室里看到。
- [Hermes Agent](https://hermes-agent.nousresearch.com)（Nous Research）：Hermes 的每个 Bot 都能坐进办公室，任务看板也来自 Hermes 自带的 Kanban。
- [Qoder](https://qoder.com)：Qoder 里的本地对话也能坐进办公室。
- CLI 员工用到的命令行：[Google Antigravity CLI](https://antigravity.google)、[Cursor CLI](https://cursor.com/cli)、[GitHub Copilot CLI](https://github.com/features/copilot/cli)、[OpenCode](https://opencode.ai)、[Qwen Code](https://github.com/QwenLM/qwen-code)、[Kimi Code](https://code.kimi.com)、MiniMax Code。BotOffice 在你电脑上启动它们替你干活。
- [Pixabay](https://pixabay.com)：应用里的部分音乐和音效来自 Pixabay 的免版税素材库，感谢创作者们。
- [麦当的 Bot 小镇](https://www.mdldm.club/grok-bots)：部分 Bot 员工的提示词参考了 Bot 小镇，感谢麦当的分享。

## 许可

BotOffice 是免费下载的闭源软件。本仓库只发布安装包、更新公告和项目介绍，不包含源代码；安装包内附带的 LICENSE 文件包含适用的许可声明。

---

<p align="center">
  <a href="https://botoffice.ai"><img src="docs/logo.svg" width="40" alt="BotOffice"></a><br>
  <b>BotOffice · 给你的 AI 员工一个工位</b><br>
  <sub><a href="https://botoffice.ai">botoffice.ai</a> · <a href="https://botoffice.ai/talent">人才库</a> · <a href="https://botoffice.ai/deploy">装修办公室</a> · <a href="https://botoffice.ai/pricing">会员方案</a></sub><br>
  <sub>© 成都哆元文化传播有限公司</sub>
</p>

<sub>最后更新：2026-12-08 · v2.6.0</sub>
