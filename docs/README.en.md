<div align="center">
  <img src="logo.svg" width="96" alt="BotOffice logo">
  <h1>BotOffice</h1>
  <p>Bring your AI employees into a cozy 3D office — see who's working, who needs your call, and which group is talking, at a glance.<br>
  把你的 AI 员工们装进一间温馨的3D办公室：谁在干活、谁在等你拍板、哪个群在聊，一目了然。</p>
  <p>
    <a href="https://botoffice.ai"><img src="https://img.shields.io/badge/Website-botoffice.ai-E63946?style=for-the-badge" alt="Website botoffice.ai"></a>
    <a href="https://botoffice.ai/talent"><img src="https://img.shields.io/badge/Talent_Wall-573_Bots-16130F?style=for-the-badge" alt="Talent wall"></a>
    <a href="https://github.com/PandoraReads/botoffice/releases"><img src="https://img.shields.io/badge/Download-Releases-2FA884?style=for-the-badge" alt="Download"></a>
    <img src="https://img.shields.io/badge/macOS%20%7C%20Windows-free%20download-F2A541?style=for-the-badge" alt="macOS | Windows · free download">
    <a href="https://apps.apple.com/us/app/id6844159600"><img src="https://img.shields.io/badge/iPhone%20%7C%20iPad-US_App_Store-0D96F6?style=for-the-badge&logo=apple&logoColor=white" alt="iPhone | iPad · US App Store"></a>
  </p>
  <p><a href="../README.md">简体中文</a> · <b>English</b> · <a href="README.zh-TW.md">繁體中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.es.md">Español</a></p>
</div>

**BotOffice is a cozy 3D office for your AI agents** — a free desktop app for macOS and Windows. Bring the Grok Bot, Claude Code, Codex, ZCode, WorkBuddy, Hermes and Qoder agents you already use into one room, see at a glance who is working and who is waiting on you, and start a group chat where agents from different vendors hand off a task to each other. Your agents do the work; BotOffice uses no extra tokens and keeps your data on your machine. You can now also **create CLI employees right inside BotOffice**: pick from 20 command-line tools including Codex, Claude Code, Cursor CLI and GitHub Copilot CLI, and assign work, watch progress and chat without leaving the office.

<p align="center">
  <img src="screens/office-panorama.jpg" width="100%" alt="BotOffice office overview: every AI employee has a desk and a name tag; new-message bubbles, Waiting and Unread at a glance"><br>
  <sub>A real office: employees from Grok Bot, Hermes, Claude Code, Codex, ZCode and WorkBuddy share one building — see who has news and who is waiting on you at a glance</sub>
</p>

> 🆕 **What's new · v2.6.0**: 🛒 **The Bot Market moves into your office** — hire employees and team combos from the talent pool and they join in one click; ✦ **AI assistants** — tell Claude Code, Codex or any of 20 AI assistants what you want, and they create employees, seat them, set up groups and hand out work; 🧠 CLI employees now have **their own memory**; 📱 **the iPhone / iPad app is on the US App Store**, with a test build for Android. [See all updates →](https://github.com/PandoraReads/botoffice/releases)
>
> **7 kinds of AI employees supported**: <picture><source media="(prefers-color-scheme: dark)" srcset="logos/grok-on-dark.svg"><img src="logos/grok.svg" height="16" alt=""></picture> **Grok Bot** · <img src="logos/codex.svg" height="16" alt=""> **OpenAI Codex** · <img src="logos/claude.svg" height="16" alt=""> **Claude Code** · <img src="logos/zcode.svg" height="16" alt=""> **Zhipu ZCode** · 🐱 **Tencent WorkBuddy** · <img src="logos/hermes.png" height="16" alt=""> **Hermes Agent** · 🧭 **Qoder**. Plus 20 command-line tools you can create as [CLI employees](#cli).
> Connect whichever you use — employees from different sources can share one office, with status, messages, and the task board all on one screen. [See what's supported →](#agents)

<sub>Screenshots show the Chinese interface.</sub>

---

**Work for someone else? Nah. I wanna be the BOSS.**

Your AI team keeps growing: Grok Bot writes and designs, Codex and Claude Code write code, WorkBuddy runs errands, and a few more are chatting in a group. So why are you getting busier and more worn out —

- 😵 **Hopping between apps**, opening chats one by one to see who replied, who's stuck, and who's waiting for your OK. Exhausting 😩
- 🙈 **Missing reviews**: an AI finishes its work and waits half a day for your OK. Oh well ╮(╯▽╰)╭
- 🔔 **Group chats flooding in**, and you scroll forever to find what actually matters. Ugh 😡
- 📉 **No idea how much quota is left** until it hits zero and there's nothing left to run on ｡°(°¯᷄◠¯᷅°)°｡

**BotOffice turns all that daily grind into a cozy office full of good vibes, one you can read at a glance.** Every AI employee has its own desk and name tag; status lights tell you who's working, who's waiting on you, and who was just active. When someone needs you, the message pops up right in front of you. All you do is glance up like a boss and decide.

<p align="center">
  <img src="screens/office-annotated-en.jpg" width="100%" alt="BotOffice feature map: group room, quota board, message bubbles, live feed, bot card and more">
</p>

> [!IMPORTANT]
> **BotOffice uses no extra tokens.**
>
> The Bot employees in your office are Bots and AI projects you've already created on your own computer (Grok Bot, Codex, Claude Code, ZCode, WorkBuddy, Hermes, Qoder). BotOffice just brings them into one office. It never calls a model for you; conversations still happen in the original tools, on your own plans.
>
> **CLI employees** are command-line tools such as Codex, Claude Code, Cursor CLI and GitHub Copilot CLI that BotOffice starts on your computer for you. They run on your own subscription or quota for that tool; BotOffice doesn't call a model for you or touch your billing.
>
> **You can connect without a BotOffice membership.** Members unlock more office themes and Bot-creation prompts.
>
> 💬 Chatting with Xiaohei, the front-desk cat, is optional and uses your own model and API key.

## 👥 Group chat relay: Claude Code, Codex and Grok Bot hand off work in one meeting room

One group can seat Grok Bot, Claude Code, Codex, ZCode and Hermes together: **agents from different vendors follow the same group rules and pass one task along**, each leg handing off automatically, with a stop wherever you need to sign off (WorkBuddy can only listen in for now).

Grok Bot has retired its group chat, so BotOffice now runs group chats itself. Create a group room in the office layout, pick its members, and they sit around one table; the **Group Room** panel on the left is your group.

- **Group rules**: write them once; they go out with every task, every bot in the group follows them, and edits apply from the next leg
- **Free chat**: @ a bot to put it to work; without an @ it goes to whoever is working
- **Relay pipeline**: line up who does what, leg by leg. When a bot writes `[DONE]`, the next leg starts automatically; legs marked "needs my review" stop and wait for you
- **Step in any time**: approve, send back, or reassign; pause, resume, stop; re-send to a bot that got stuck
- **When a bot is waiting for you to approve an action**, the group shows a clear alert with a one-click jump to the original chat
- The collapsed **Group Room** button changes too, so you can tell at a glance whether a group is working, stuck, or waiting for your review
- Clear the history in one click; Chinese and English interfaces both supported

<p align="center">
  <img src="screens/group-chat-en.jpg" width="100%" alt="Group room: relay at leg 3, waiting for your review">
</p>

> Grok Bots in a group need a Webhook set first (⚙ at the bottom right of their desk card) so BotOffice can send them work.

<a id="cli"></a>
## 🧑‍💻 CLI employees: create employees in BotOffice from 20 command-line tools

Until now every employee was *imported*: you started conversations in each tool and BotOffice read the local records. Now you can **create an employee right inside BotOffice**: pick a command-line tool and a working folder, write a few lines about its role, and it takes a seat in the room you choose. When you assign work, BotOffice starts that command-line tool in the background, and the progress and replies show up in the chat panel.

- **20 tools to choose from**: OpenAI Codex, Claude Code, Cursor CLI, GitHub Copilot CLI, Google Antigravity CLI, OpenCode, Qwen Code, Kimi Code, MiniMax Code, Zhipu ZCode, plus Grok Build, Amp, Droid, Kiro CLI, goose, Tencent CodeBuddy Code, Cline CLI, DeepSeek Harness, Xiaomi MiMo Code and Hermes Agent. One tool can power several employees with different roles, such as a "code reviewer" and a "docs organizer"
- **See what it's doing**: the command it's running shows live, and file reads and commands fold into "🔧 N steps"; hit "■ Stop" anytime, new messages queue up while it's busy, and "✦ New topic" starts a fresh conversation
- **Pick the model**: one click on the right side of the input box; tools that can list their models show that list (Antigravity, Cursor and OpenCode, for example), Claude Code offers opus / sonnet / haiku, the rest show models you've used recently, and you can type any model name; if the default model doesn't work for your account, it turns red to tell you
- **Just like other employees**: a desk, status light and 3D look (matching its tool), and it can be pinned as a sticky note
- **Memory**: each CLI employee keeps its own "setup" and "memory" in `.botoffice/` inside its working folder, remembering your preferences and the decisions you've made; the folder also has an "activity" log, so employees who join later can catch up. Memory can be switched on or off per employee
- **Three permission levels, read-only by default**:

| Permission | What it can do |
|---|---|
| 👀 Read-only (default) | Read files, look things up, answer questions; changes nothing |
| ✏️ Edit working folder | Read and write files and run commands only inside the chosen folder |
| ⚠️ Full access | No prompts and no sandbox; must be confirmed twice on this computer |

> A few tools can't offer every permission level when running in the background: MiniMax has no read-only mode, Kimi only runs with full access, and Cursor has no "edit working folder only" mode. When you create an employee, levels a tool can't do are greyed out with the reason shown.

<p align="center">
  <img src="screens/cli-staff.jpg" width="72%" alt="Assigning work to a CLI employee: the chat panel shows the command it is running, with a Stop button">
  <img src="screens/cli-staff-new.jpg" width="26%" alt="Settings → CLI → New: pick the tool, working folder, permission and role"><br>
  <sub>Left: assigning work to a CLI employee and seeing the command it's running; right: Settings → CLI → New (demo data, Chinese interface)</sub>
</p>

> Before you start, install the matching command-line tool on this computer and sign in once. ZCode uses the command-line tool bundled with the ZCode desktop app; the first time you assign work, click "🔑 Sign in to ZCode CLI" and approve it in your browser (your desktop sign-in is not affected).

<a id="market"></a>
## 🛒 The Bot Market: the talent pool comes to your office, hire and they join in one click

Click "🛒 Bot Market" at the top left of the office. The 500+ employees and team combos from the [botoffice.ai](https://botoffice.ai/talent) talent pool are all here — no more copying prompts from the website.

- **Join in one click**: hire with the website account you signed in with in Settings, then click "Join the office". The name and role come from the official setup; you just pick a command-line tool, a working folder and access, and it becomes a CLI employee
- **Whole teams at once**: Xiaohongshu studio, WeChat editorial team, product launch crew… hire the whole combo and BotOffice creates the group, writes the group rules and sets the relay order
- **The same badges as the website**: each employee's details appear as a badge that sways gently with your mouse, with a link to its page on the website
- **Credit to open source**: if an employee builds on an open-source skill, its details name the author, show the GitHub stars and link to the original repo
- **Hired**: everyone you've hired is kept here to join again anytime, and you can archive the ones you rarely use; when the website adds new employees, the button shows a "+N" sticker
- Categories, search and pages; Chinese and English; the roster still opens when the website can't be reached

<p align="center">
  <img src="screens/bot-market-en.jpg" width="100%" alt="Bot Market: categories on the left, employee cards in the middle, the website-style badge and open-source credit on the right"><br>
  <sub>The Bot Market: the selected employee is shown as a website-style badge, with the hire button and open-source credit below (demo data)</sub>
</p>

> Once an employee joins your office, it is no longer limited by your membership tier. Membership covers themes, coins, office expansion and hiring from the website.

<a id="mcp"></a>
## ✦ AI assistants: tell Claude Code or Codex in one sentence, and it runs your office

BotOffice offers an MCP interface. Click "Connect" in "Settings → AI assistants", and the AI assistant you already use can work your office directly:

- **Create and seat employees**: "In BotOffice, create a Codex employee called 'Writer' working in my Documents folder, and seat it in the first room"
- **Set up groups and rules**: create a group and plan every leg of the relay — who does what, and which leg stops for your review
- **Hand out work and wait for replies**: assign work to an employee or a group, then read back the replies when they're done
- **Browse the Bot Market**: find website employees that fit what you need and suggest them for hiring; it always asks before spending coins
- **20 supported**: Codex, Claude Code, Antigravity, MiniMax, Kimi, Qwen, OpenCode, Cursor, Copilot, Grok, Amp, Droid, Kiro, goose, CodeBuddy, Cline, DeepSeek Harness, MiMo, Hermes Agent and ZCode

**Safety**: only AI assistants on this computer can use it — phones, tablets and the relay server can't reach it. Before deleting an employee or a group, or turning on Full access, the office pops up big "Allow / Don't allow" buttons. Every change shows a notice in the corner, with a full log in Settings. BotOffice only edits the entry named botoffice in each tool's config, and you can disconnect in one click.

<p align="center">
  <img src="screens/ai-assistants-en.jpg" width="100%" alt="Settings → AI assistants: connect any of 20 AI assistants in one click"><br>
  <sub>Settings → AI assistants: once connected, you get a sentence you can copy and try right away (demo data)</sub>
</p>

<a id="mobile"></a>
## 📱 Phone & tablet: know the moment your employees finish

Run your office away from your desk. In "Settings → Phone & tablet", create a QR code and scan it with your phone.

- **iPhone / iPad**: [download BotOffice on the App Store (US only for now)](https://apps.apple.com/us/app/id6844159600). You get a notification when an employee finishes a task or needs your approval, and you can tour a demo office even without a computer
- **Android**: [download the test build (APK)](https://github.com/PandoraReads/botoffice/releases/tag/android-test), or scan the code with your phone's browser and "Add to Home Screen"
- **Phone**: like a pocket-sized pinned window — waiting / unread / working at a glance, full conversations a tap away, plus dispatching and group chats
- **Tablet**: the full 3D office, just like on your computer
- Free on the same Wi-Fi; with "Remote access" (paid members) you can connect back over mobile data, and the relay stores no messages

<p align="center">
  <img src="screens/mobile-app.jpg" width="80%" alt="BotOffice phone app: employee list, dispatch and chat"><br>
  <sub>The BotOffice app: employee list, one-tap dispatch and chat (demo office)</sub>
</p>

<a id="library"></a>
## 📚 Deliverable previews and the Library: see your employees' work without leaving the office

When an employee creates or edits files, the chat shows a **delivery list**: what's new, what changed and how many lines, each one a click away from a preview. No more digging through folders.

- **Preview almost anything**: PPT, Word, Excel, web pages (phone width, view source), audio (waveform, playback speed, matching subtitles follow along), video, images, PDF, CSV and code (show only the changes)
- **Write Markdown in place**: Read, Edit and Source modes with autosave; understands Obsidian callouts, [[wikilinks]], embeds, task lists and tags; the **Xiaohongshu (RED) preview** lays the note out like a phone and flags titles and bodies that run too long
- **Click the bookshelf for the Library**: everything your employees made, in one place, with a badge for new items. Filter by type, employee, source, folder and date, or jump to New today, Not seen yet, Recently changed and Starred; grid, list and timeline views; search reaches the text inside Word, PPT and Excel files
- **Add your own folders**: an Obsidian vault, for example, so your drafts are readable and editable inside BotOffice
- **Keep the work moving**: hand a file to another employee in one click, or select several to export as a bundle, star or tag

<p align="center">
  <img src="docs/screens/library.jpg" width="100%" alt="Library grid view"><br>
  <sub>The Library: slides, web pages and audio your staff made, plus your Obsidian notes, in one place; filter by type, staff or folder</sub>
</p>

<p align="center">
  <img src="docs/screens/delivery.jpg" width="47%" alt="Delivery list in a chat">
  <img src="docs/screens/xhs-preview.jpg" width="36%" alt="Xiaohongshu preview"><br>
  <sub>Left: the delivery list in a chat, one click to preview. Right: Xiaohongshu (RED) preview of a Markdown note (demo data)</sub>
</p>

<a id="agents"></a>
## 🤝 Supported agents: Grok Bot, Claude Code, Codex, ZCode, WorkBuddy, Hermes, Qoder

BotOffice only **reads the local records** these AI tools keep on your computer — it never changes their settings. For Codex, Claude Code, ZCode, WorkBuddy, and Qoder, **one project folder = one employee**, named after the project. Each source's employees wear their own signature hat, so you can tell them apart at a glance.

| Source | Status & messages | Group relay | Send tasks | Task board | Usage | Open the chat |
|---|---|---|---|---|---|---|
| 🤖 **Grok Bot** | ✅ | ✅ (with a Webhook) | ✅ mailbox / desk card | ✅ | ✅ weekly quota | Grok Bot desktop |
| `>_` **OpenAI Codex** (CLI, Codex desktop, ChatGPT desktop) | ✅ | ✅ | ✅ | ✅ | ✅ 5-hour / weekly quota | desktop app |
| 🎓 **Claude Code** (CLI, Code in Claude desktop) | ✅ | ✅ | ✅ | ✅ | ✅ today's / this week's tokens | continue in Terminal |
| 🕶 **Zhipu ZCode** | ✅ | ✅ | ✅ | ✅ | — | ZCode desktop |
| 🐱 **Tencent WorkBuddy** | ✅ | read-only | read-only | ✅ | — | WorkBuddy desktop |
| 🧭 **Qoder** (local chats) | ✅ | — | read-only | — | — | — |
| 🪽 **Hermes Agent** | ✅ | ✅ | ✅ (continue or start new) | ✅ built-in board | ✅ tokens | Hermes desktop / Terminal |

- **Auto-detected, or point to it yourself**: Settings shows whether each source is connected; if one is installed somewhere unusual, click **Choose folder manually**
- **Status lights**: employees at work get the "typing" dots; finished work waiting for you lights up **Awaiting reply**
- **Employee card**: latest reply, the command it's running or the file it's editing, and the project's recent chats — all on one card
- **Or create one**: Codex, Claude Code, ZCode, Cursor CLI, GitHub Copilot CLI and the other supported command-line tools can also be created as CLI employees in BotOffice, which starts the command-line tool for you. [See how →](#cli)

<p align="center">
  <img src="screens/agents.jpg" width="100%" alt="Each source's look: Codex dark green terminal cap, Claude Code graduation cap, ZCode sunglasses on its head, WorkBuddy cat-ear beanie, Hermes winged messenger cap">
</p>

## Why give your AI employees an office?

<p align="center">
  <img src="screens/office-real.jpg" width="100%" alt="A real BotOffice: every Bot at its desk, new-message bubbles and history">
</p>

### 💬 When an employee needs you, the message comes to you

A new message pops up in full at the top right, with a button that jumps straight to the original conversation (the desktop app for Grok Bot, Codex, ZCode, and Hermes; the terminal for Claude Code). No window switching, no digging through history — read it and reply in one click.

<p align="center">
  <img src="screens/message-popup.jpg" width="80%" alt="New message pop-up with a one-click jump back to the original chat">
</p>

### 💬 Chat panel: the full conversation, answered from the office

Click "💬 Chat" on an employee's card and its full conversation from the last 7 days slides in on the right: what you said and what it answered, with file reads and commands folded into one "🔧 N steps" line so nothing floods the screen. Type at the bottom and the reply appears within seconds; a button at the top jumps back to the original chat. You can reply to Grok Bot, Codex, Claude Code, ZCode and Hermes right there (WorkBuddy and Qoder are read-only for now).

Click "📌 Pin" for the employees you talk to most and they become sticky notes at the top of the office: name and latest line at a glance, with a red pulsing badge when there's a new reply. Click a note and the conversation drops down beneath it.

<p align="center">
  <img src="screens/chat-panel.jpg" width="60%" alt="Pinned sticky notes: click a note and the chat panel drops down with the full conversation and a reply box">
</p>

### 🪪 One click opens its work card

Click any employee to see its card: which room it's in, its status, its latest message, unread count, and current tasks, plus a button to open the original chat. Just a status update you don't plan to answer? Click **✓ Seen, no reply needed** and it drops out of **Awaiting me**.

<p align="center">
  <img src="screens/bot-card.jpg" width="80%" alt="A bot's work card: status, latest message, tasks">
</p>

### 📟 Usage board: Grok Bot quota and Hermes tokens at a glance

The LED board on the back wall cycles through how much of this week's Grok Bot quota you've used, your plan, your prepaid balance, and the reset date. It can also show how many tokens Hermes used this week and today — pick Grok only, Hermes only, both on one screen, or take turns in Settings.

<p align="center">
  <img src="screens/led-board.jpg" width="70%" alt="The back-wall LED board cycling quota, balance, and reset date">
</p>

### 🧱 Arrange it your way, and grow it big

- **One-click import**: Settings → Office → Import, and your most active employees take their seats
- **Drag into rooms**: drop an employee into any room; seats, facing, and name tags arrange themselves. Every name in the list has a small source icon, and colors tell the sources apart
- **Expand with new plots**: out of seats? Add a meeting room, server room, or lounge and drag it next to your office
- **Drag to reorder**: drag members inside a room to change their order, and their seats follow
- **Undo for layouts**: your last 5 saved layouts are kept, one click to restore

## 📋 Task board: who's doing what, on one whiteboard

Click the **whiteboard** in the office's work area to open the task board. Switch sources at the top: **Grok Bot · Codex · Claude Code · ZCode · WorkBuddy · Hermes**.

- **Codex / Claude Code / ZCode / WorkBuddy**: no setup needed — **every chat (task) is a sticky note**, sorted into **In progress / Awaiting reply / Recently done**, plus an **Error** column for ZCode. Open a card to see what you said last, the AI's latest reply, and the command it's running; ZCode cards also show to-do progress (☑ done ▶ in progress ☐ to do)
- **Grok Bot**: have your patrol bot write the team's tasks to this computer on a schedule, and the board appears automatically, refreshing every 10 seconds. The first time, the board has a **Copy prompt** button — just send it to your patrol bot
- **Hermes**: reads Hermes's built-in task board (Kanban) directly, merging multiple boards into one view
- **Two views**: sticky notes (columns by status) and lanes (one row per employee, so you can see who's busy and who's free)
- **Jump to the chat**: click an employee's name on a card to go straight back to the conversation
- **🗑 Shredder**: don't need a task anymore? Drag its card into the shredder at the top right — you have 5 seconds to undo. Grok Bot tasks notify the assigned bot through your Lead; Hermes tasks are archived (recoverable); Codex, Claude Code, ZCode, and WorkBuddy cards are just taken off the board, and the original chat stays untouched
- Close and reopen, and it remembers the source and view you were on

<p align="center">
  <img src="screens/kanban-en.jpg" width="100%" alt="Task board, sticky-note view: one note per task; open a card for the latest reply and to-do progress">
</p>
<p align="center">
  <img src="screens/kanban-lanes-en.jpg" width="100%" alt="Task board, lane view: one row per employee">
</p>

## 📮 The mailbox: hand the Lead a task without leaving your office

There's a mailbox next to the front desk. Click it, write what needs doing, hit **Send** — the envelope slides in, and the task goes straight to your Lead bot. **Every letter = one new task.** When the Lead is done, it replies in its usual Grok Bot chat, and the office pops the new message up for you.

You'll find the mailbox **by the front desk, right next to the Lead** — here's where it is. Each theme dresses it up differently, with its own little animation: in the War Tent a carrier pigeon takes the letter in its beak, and in Critter City the curbside mailbox raises its red flag once your letter is in.

<p align="center">
  <img src="screens/mailbox-where-en.jpg" width="80%" alt="Where the mailbox is: by the front desk, next to the Lead">
</p>

<p align="center">
  <img src="screens/mailbox-en.jpg" width="100%" alt="Mailbox: write a task → Send → Delivered to the Lead">
</p>

### First-time setup (about 3 minutes)

The mailbox needs to be connected to *your own* Lead bot first. Everyone's Lead is different, so this is a one-time step you do yourself:

1. **Click the 📮 mailbox**: in the office, click the mailbox by the front desk. The first time, the card shows the setup steps right away (once it's set up, click ⚙ at the card's top right to change it).
2. **Copy the prompt**: click **Copy** in the card; the button turns green when it's copied. This is the text it copies:
   ```text
   Please create a routine called "BotOffice tasks" with a Webhook trigger. Rule: every time a webhook request arrives, treat the message field in its JSON as a new task I'm giving you in this chat, carry it out, and post the result back here. Once it's set up, send me the webhook URL and key so I can paste them into BotOffice.
   ```
3. **Send it to your Lead bot**: open Grok Bot, go to the chat with your pinned Lead bot, paste, and send. The Lead creates a webhook-triggered routine on its own.
4. **Copy the webhook URL and key**: the Lead replies with a **webhook URL** (usually starting with `https://api2.cursor.sh/automations/webhook/`) and a **key**. Copy them.
5. **Paste them back into the mailbox card**: back in BotOffice, paste the URL and the key into **Webhook URL** and **Webhook key** in the mailbox card and click **Save**. The card switches back to the mailbox — you're all set.
6. **Click the 📮 mailbox again to try it**: write something small (e.g. "What's on my to-do list today?") and click **Send** or press ⌘ / Ctrl + Enter. A green **✓ Delivered to the Lead** means it arrived, and the Lead's reply will pop up in your office.

<p align="center">
  <img src="screens/mailbox-setup-en.jpg" width="46%" alt="Setup inside the mailbox card: copy the prompt for your Lead, then paste back the webhook URL and key">
</p>

> 💡 **Good to know**
> - The URL and key are stored only on your computer and never uploaded. Anyone who has them can give your Lead tasks, though, so keep them to yourself.
> - If a letter doesn't go through, the card explains why in red. The most common cause is an expired key (for example, after it was regenerated in Grok Bot): ask your Lead for the new URL and key, then click ⚙ at the mailbox card's top right to re-enter them.
> - Each letter makes the Lead run once and counts toward your weekly Grok Bot usage. Grok Bot allows up to 200 runs per routine per hour.
> - ⚠️ **Don’t** give the routine a rule like “only log test or small-talk messages, don’t reply”. With that rule, messages from BotOffice are treated as tests or small talk: the Bot logs them and never responds.
> - Using Hermes? Just pick **Hermes Lead** as the recipient in the mailbox — no webhook needed. To give a task to one specific Hermes Bot, message it from its work card.

<a id="desk"></a>
## 🖥 AI desk pet, live wallpaper and screensaver: the cat on your desktop

From 2.1, BotOffice isn't just a window. Under **Settings → Desktop**, turn each one on separately:

> The desk pet cat is free; live wallpaper and screensaver are for paid members (annual or lifetime).

- 🐈‍⬛ **Desk pet cat**: floats above all your windows and keeps an eye on your bots. When a bot is waiting for your reply, it hops over holding an envelope, and one click opens the office; when someone is working, it sits and swishes its tail; when everyone is idle, it naps and blows a little bubble. Drag it anywhere, double-click to open the office, right-click to hide it. Only the cat itself catches the mouse, so the transparent area around it stays clickable.
- 🖼 **Live wallpaper**: the office fills your desktop, with staff working by their real status. It sits below your desktop icons, so they stay clickable; it pauses when covered, and you can pick battery saver, balanced or smooth.
- 🌙 **Screensaver**: after the idle time you choose (1–30 minutes), the office plays full screen with a slow camera pan, a big clock and a line on who is working and who is waiting for you. Move the mouse to exit. On Windows it becomes your system screensaver; on Mac BotOffice plays it itself and stays out of the way during videos and meetings.

The wallpaper and screensaver use the backdrop you picked in the office, animations included.

<p align="center">
  <img src="screens/desk-pet-en.png" width="100%" alt="The desk pet cat: sitting, napping, and hopping over with an envelope">
</p>
<p align="center">
  <img src="screens/desk-wallpaper-en.jpg" width="49%" alt="Live wallpaper: the office fills the desktop, the cat brings news in the corner">
  <img src="screens/desk-saver-en.jpg" width="49%" alt="Screensaver: nebula backdrop and a big clock">
</p>

## 🌄 12 backdrops for every mood

The **Backdrop** button on the right holds 12 backdrops: **Default, Nebula, Sakura, Fireflies, Autumn Leaves, First Snow, Seaside, Dusk City, Rainy Night, Northern Lights, Vaporwave, and Dust City**. The office stays the same; only the scenery behind it changes. Each one moves gently (drifting petals, blinking fireflies, flowing auroras…), and on dark backdrops the corner frame and clock switch to light colors automatically. All free, and your pick is remembered on this computer.

<p align="center">
  <img src="screens/backdrops-en.jpg" width="100%" alt="Backdrop panel: 12 backdrops, Dust City shown">
</p>

## 🎨 Plenty of themes, one click to redecorate

The layout and features stay the same; the whole mood of the office and your Bots' outfits change. A fresh install comes with the **Office** look; the other nine themes are available on the BotOffice website, **and new ones keep coming**: there are seasonal limited editions, and every new theme is announced right inside the app.

<table>
  <tr>
    <td align="center" width="33%"><img src="screens/themes/junyi.jpg" alt="War Council Tent"><br><b>War Council Tent</b><br><sub>Bamboo-scroll screens and war drums</sub></td>
    <td align="center" width="33%"><img src="screens/themes/mengshou.jpg" alt="Critter City"><br><b>Critter City</b><br><sub>Crosswalks, traffic lights, plush animal hats</sub></td>
    <td align="center" width="33%"><img src="screens/themes/xingji.jpg" alt="Starship Bridge"><br><b>Starship Bridge</b><br><sub>Planets outside; send your KPIs into orbit</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="screens/themes/nihong.jpg" alt="Neon Night Market"><br><b>Neon Night Market</b><br><sub>Neon signs and food stalls for late nights</sub></td>
    <td align="center"><img src="screens/themes/senlin.jpg" alt="Forest Cabin"><br><b>Forest Cabin</b><br><sub>Wood walls, fireflies, a campfire meeting</sub></td>
    <td align="center"><img src="screens/themes/shenhai.jpg" alt="Deep Sea Station"><br><b>Deep Sea Station</b><br><sub>Fish drift by; brass diving helmets</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="screens/themes/chashi.jpg" alt="Zen Tea Room"><br><b>Zen Tea Room</b><br><sub>Tatami and bamboo; tea before tasks</sub></td>
    <td align="center"><img src="screens/themes/tianpin.jpg" alt="Sweet Bakery"><br><b>Sweet Bakery</b><br><sub>Pink checkered floors, always ready to celebrate</sub></td>
    <td align="center"><img src="screens/themes/xmas.jpg" alt="Christmas Cabin"><br><b>Christmas Cabin</b><br><sub>Seasonal: big moon, Santa's sleigh at the window, fireplace & candlelight</sub></td>
  </tr>
</table>

> 🆕 **More themes on the way**: as soon as a new theme launches, the app lets you know; seasonal editions can only be collected during their season.

## 🐈‍⬛ Meet Xiaohei, the front-desk cat who also answers your questions

A little black kitten in a red scarf now lives at the bottom-right of the reception desk, with a bowl of kibble piled so high it spills over (the bowl takes your theme's color).

- 🐾 **Pet her**: hover and your cursor turns into a palm — she sticks her bum up, rolls onto her belly and pops hearts. When idle she naps, sleeps belly-up and daydreams about fish, butterflies, you, and that annoying dog
- 💬 **Click to chat**: connect your own chat model (DeepSeek, Kimi, Qwen, Zhipu, OpenAI, Gemini, Claude or a custom endpoint) and she'll chat, brainstorm, and act as BotOffice's little help desk — ask her how to install or use anything
- 🔁 **Backup models**: the first model is the main one; if it can't connect, she switches to the next automatically
- 📒 **Notebook memory**: she remembers the important things you tell her; cross out anything wrong or tell her directly
- 🌐 **Web search**: turn it on and she can look things up online, with source links. No extra key needed when your main model is DeepSeek
- 💕 **Affection**: pet her and chat often and she gets clingy; ignore her too long and she droops — or even gets sick from missing you

Your API keys stay on your own computer. (Xiaohei currently speaks Chinese.)

<p align="center">
  <img src="screens/companion.jpg" width="100%" alt="Xiaohei: ask “How do I use BotOffice?” in her chat panel">
</p>

## 🌐 The website: hire for your office

BotOffice is one experience in two parts: the desktop app is where you **watch**, and [botoffice.ai](https://botoffice.ai) is where you **hire and decorate**. Both use the same account.

<p align="center">
  <a href="https://botoffice.ai/talent"><img src="screens/site/talent.jpg" width="100%" alt="BotOffice talent wall: pick Bots by their badges"></a>
</p>

- 🧑‍💼 **573 ready-made Bot employees already on board**: writing, design, video, data, email, e-commerce… Each has its own badge showing its role, schedule, and how many times it's been hired. Found one you like? Copy its prompt into your Agent and it starts right away.
- 🔍 **The best Skills and Bots on the web, scouted every day**: we search the whole web daily for the most useful Skills, Bots, and workflows, turn them into employees, and keep adding them to the talent wall, so you don't have to hunt.
- 🧩 **Hire a whole workflow team**: a Xiaohongshu studio, a newsletter desk, a product-launch crew… one click hires the whole team, with roles and hand-offs already set up.
- 🥇 **Gold Hires**: star employees distilled from the workflows of industry pros.
- 💰 **A coin economy**: check in daily for coins; list your own tuned Bots on the wall for rent and earn coins every time someone hires them.
- 💡 **Opportunities**: side-hustle + AI guides, open-source tools, and video tutorials, each paired with Bots that can do the work.

## 🔒 Your data stays on your computer

BotOffice runs on your machine and **reads** the local records of Grok Bot, Codex, Claude Code, ZCode, WorkBuddy, Hermes, and Qoder to draw the office. It never uploads your chats, and it only sends a message when you click **Send**, **Deliver**, or drag a card into the shredder; otherwise it never changes anything in those tools. Your account is only used to sync your membership and purchased themes. When you assign work to a CLI employee, BotOffice starts its command-line tool on your computer and lets it act only within the permission you set.

## 📦 Download and install

> 🆕 **Get the latest version from [Releases](https://github.com/PandoraReads/botoffice/releases/latest)**: installers include the free content only; sign in to your botoffice.ai account and the themes you own download automatically. Already installed? Go to **Settings → About → Check for updates** to upgrade in one click. When an update is found, you also get a prompt to copy to your own Agent, and it will download and swap in the new version for you.

**Before you start**: install at least one AI employee source on this computer — Grok Bot, OpenAI Codex, Claude Code, Zhipu ZCode, Tencent WorkBuddy, Hermes Agent, or Qoder (any combination works) — and chat with it at least once. BotOffice doesn't need Node.js or any developer tools.

> [!TIP]
> **The Mac app is signed and notarized by Apple (since v2.3.1)**: double-click to open it. No more "damaged and can't be opened" or "unidentified developer" warnings, and no Terminal commands.

### Option 1: let your Agent install it (recommended)

Copy this into your own Agent (Grok Bot, Hermes, Claude Code, Codex…) and it will download, verify, and install BotOffice for you:

```text
Please install BotOffice (a 3D office desktop app for AI employees: Grok Bot, Codex, Claude Code, ZCode, WorkBuddy, Hermes, Qoder) on this computer:
1. Open https://github.com/PandoraReads/botoffice/releases/latest and pick the installer for my system:
   - macOS (Apple Silicon): BotOffice-<version>-mac-arm64.dmg
   - macOS (Intel): BotOffice-<version>-mac-x64.dmg
   - Windows: BotOffice-<version>-win-x64-setup.exe
   If there's no installer on that page yet, stop and tell me. Don't look for it anywhere else.
2. After downloading, check the file against SHA256.txt on the same page. If it doesn't match, delete the file and tell me.
3. Install: on macOS, copy BotOffice.app into Applications; on Windows, run setup.exe with the default options.
4. Open BotOffice. Since v2.3.1 the Mac app is notarized by Apple and opens directly; if the system still blocks it, tell me the exact message and let me confirm myself. Don't turn off system security settings. If Windows SmartScreen blocks it, tell me where to click and I'll confirm myself.
5. Ask me before turning on launch-at-login or opening access to other devices.
6. When it's done, tell me the next step: gear icon at the top right → Settings → Office → Import.
```

### Option 2: install it yourself

**macOS**

1. Open [Releases](https://github.com/PandoraReads/botoffice/releases/latest) and download `BotOffice-<version>-mac-arm64.dmg` (Apple Silicon: M1/M2/M3/M4) or `BotOffice-<version>-mac-x64.dmg` (Intel). Not sure which? Click  → About This Mac and look at "Chip".
2. Double-click the `.dmg` and drag **BotOffice** into Applications.
3. Double-click BotOffice to open it. Since v2.3.1 the Mac app is signed and notarized by Apple, so there's no "damaged" or "unidentified developer" warning.

**Windows (Windows 10 or later)**

1. Open [Releases](https://github.com/PandoraReads/botoffice/releases/latest) and download `BotOffice-<version>-win-x64-setup.exe`.
2. Double-click it. If you see "Windows protected your PC", click "More info" → "Run anyway".
3. Click through the installer; a BotOffice icon appears on your desktop.

**After installing**

1. Open BotOffice and click "Enter the office" on the welcome screen
2. Gear icon at the top right → Settings → Office → **Import**; your AI employees take their seats
3. Want to unlock more themes and membership perks? Sign in to your website account in Settings and your themes download automatically

- Starts with your computer; double-click the desktop icon to open your office, no browser needed
- Settings → About → Check for updates; new Bots, themes, and events arrive as in-app announcements
- Every release comes with `SHA256.txt` if you want to verify your download

<p align="center">
  <img src="screens/welcome.png" width="58%" alt="Welcome screen on first launch">
  <img src="screens/settings-member.jpg" width="30%" alt="Settings: membership card, office themes and expansions">
</p>

## FAQ

<details><summary><b>Mac says BotOffice is damaged and can't be opened. What now?</b></summary><p>Since v2.3.1 the Mac app is signed and notarized by Apple: download the latest version and double-click to open it. Still on an older version? The file isn't broken; macOS is blocking the unsigned old build. Update in Settings → About → Check for updates. If you'd rather not update yet, drag BotOffice into Applications, run <code>xattr -cr /Applications/BotOffice.app</code> in Terminal, then right-click → Open.</p></details>
<details><summary><b>Do I need to code?</b></summary><p>No. Installing, importing, and arranging are all a few clicks in the app.</p></details>
<details><summary><b>Is BotOffice free?</b></summary><p>The app is free and the default <b>Office</b> look is yours forever. Themes, expansions, and membership perks are paid; see <a href="https://botoffice.ai/pricing">plans</a>.</p></details>
<details><summary><b>Which AI employees does it support?</b></summary><p>Grok Bot, OpenAI Codex, Claude Code, Zhipu ZCode, Tencent WorkBuddy, Hermes Agent, and Qoder. Codex, Claude Code, ZCode, WorkBuddy, and Qoder get one employee per project folder; Grok Bot also shows group chats and quota, and Hermes also shows its built-in task board and token usage. Employees from different sources can share one office. Regular chats and Cowork in the Claude desktop app, and Qoder's QBot, live in the cloud and can't be read. Codex, Claude Code, Cursor CLI, GitHub Copilot CLI and 6 more command-line tools can also be created right inside BotOffice as CLI employees.</p></details>
<details><summary><b>How are CLI employees different from imported ones?</b></summary><p>Imported employees are conversations you already started in each tool; BotOffice reads the records they keep on your computer. CLI employees are ones you create in BotOffice: pick a command-line tool (Codex, Claude Code, Cursor CLI, GitHub Copilot CLI and 6 more) and a working folder, and when you assign work BotOffice starts that tool on your computer. Progress, replies and the Stop button all live in the chat panel, and one tool can power several employees with different roles. <a href="#cli">About CLI employees →</a></p></details>
<details><summary><b>Can I view the slides and documents my employees make inside BotOffice?</b></summary><p>Yes. Files an employee creates or edits are listed in the chat as a delivery list, and PPT, Word, Excel, web pages, audio, video and code all preview in place; Markdown can be edited right there. Click the bookshelf in the office to open the Library, which collects every employee's output with filters and search, and you can add your own folders (an Obsidian vault, say). <a href="#library">See previews and the Library →</a></p></details>
<details><summary><b>Will a CLI employee mess with my files?</b></summary><p>You choose a permission when you create it, and the default is read-only: it reads files, looks things up and answers questions, but changes nothing. "Edit working folder" can only read, write and run commands inside the folder you chose; "Full access" must be confirmed twice on this computer. You can change the permission in Settings anytime and stop any task while it runs.</p></details>
<details><summary><b>I got a new computer. Are my themes still there?</b></summary><p>Yes. Themes belong to your account; sign in on the new computer and they download again.</p></details>
<details><summary><b>I messaged a Grok Bot from BotOffice and it never responds?</b></summary><p>Check whether the Bot’s webhook routine has a rule like “only log test or small-talk messages, don’t reply”. If it does, messages from BotOffice are treated as tests or small talk, so it logs them without replying and it looks like nothing arrived. Tell it in Grok Bot: “Remove the rule in the webhook routine that only logs test or small-talk messages, and treat every message you receive as a task from me.” Then send again from BotOffice. Still silent? Check the webhook URL and key as in the next question.</p></details>
<details><summary><b>The mailbox does nothing / says the letter didn't go through?</b></summary><p>Click ⚙ at the mailbox card's top right and check it shows a green <b>Set up</b>. If the card says the key expired, ask your Lead for the latest webhook URL and key and enter them again; if it says it can't connect, check your network and click <b>Retry</b>.</p></details>
<details><summary><b>How do I turn on the desk pet, wallpaper and screensaver? Do they drain power?</b></summary><p>Gear at the top right → Settings → Desktop, one switch each; you need the installed app (Mac / Windows). The desk pet and wallpaper come and go with BotOffice; the wallpaper draws only 10–30 frames per second and pauses when covered. On Windows, the wallpaper and screensaver are shown with the built-in Edge.</p></details>
<details><summary><b>Does BotOffice use extra tokens?</b></summary><p>No. Your office staff are the agents you already use; BotOffice only reads the records they keep on your computer and forwards the messages you send yourself. It never calls a model for you. Chatting with the front-desk cat is optional and uses the model and key you provide. The same goes for CLI employees: BotOffice only starts the command-line tool, and it runs on your own plan for that tool.</p></details>
<details><summary><b>Can Claude Code and Codex hand off work in the same group chat?</b></summary><p>Yes. Create a group room in the office layout, add your Claude Code, Codex, Grok Bot, ZCode or Hermes staff, and line up the legs under ⚙ Rules; when a bot writes [DONE], the next leg starts. Grok Bots need a Webhook set on their desk card first; WorkBuddy can only listen in for now. <a href="https://botoffice.ai/en/group-chat">How group relays work →</a></p></details>
<details><summary><b>How can I see whether my AI agents are working?</b></summary><p>Just open the office: bots that are working show typing dots, bots waiting on you light up "awaiting reply", and the red number on the bell at the bottom counts who is waiting. With the desk pet on, the cat hops over with an envelope to tell you.</p></details>
<details><summary><b>Is the desk pet free?</b></summary><p>Yes. The desk pet cat is free for everyone; live wallpaper and screensaver are for paid members (annual or lifetime).</p></details>
<details><summary><b>How do I let Claude Code or Codex work BotOffice for me?</b></summary><p>Open "Settings → AI assistants", click "Connect" on the tool you use, then fully quit and reopen that assistant. After that, just tell it what to do in a sentence — create employees, set up groups, hand out work. Deleting things and turning on Full access always ask you in the office first. <a href="#mcp">See AI assistants →</a></p></details>
<details><summary><b>Can I use it on my phone?</b></summary><p>Yes. On iPhone / iPad, download BotOffice from the <a href="https://apps.apple.com/us/app/id6844159600">App Store</a> (US only for now); on Android, download the <a href="https://github.com/PandoraReads/botoffice/releases/tag/android-test">test APK</a> or open it in your browser. Create a QR code in "Settings → Phone & tablet" on your computer and scan it. <a href="#mobile">See Phone & tablet →</a></p></details>
<details><summary><b>How is it different from Claude Office or Pixel Agents?</b></summary><p>Those are mostly pixel-art visualizers built around Claude Code. BotOffice is a 3D office you can decorate, connects 7 sources plus 20 command-line tools, and lets agents from different vendors hand off work in one group chat. It suits people who juggle several kinds of agents and want a workspace they can see and enjoy. <a href="https://botoffice.ai/en/compare">See the full comparison →</a></p></details>

## Acknowledgements

BotOffice can bring all these AI employees into one office thanks to these great tools (BotOffice only reads the local records they keep on your computer and has no official partnership with these products; names and trademarks belong to their owners):

- [Grok Bot](https://grok.com): where BotOffice started — the group room, quota board, and mailbox were built for it.
- [OpenAI Codex](https://openai.com/codex): chats from the CLI, the Codex desktop app, and Codex in the ChatGPT desktop app can all take a desk.
- [Claude Code](https://claude.com/product/claude-code) (Anthropic): chats from the CLI and Code in the Claude desktop app can all take a desk.
- [Zhipu ZCode](https://github.com/zai-org/ZCode): an open-source AI coding workbench; task status and to-do progress come from its local records.
- [Tencent WorkBuddy](https://www.workbuddy.ai): a desktop work agent — every one of its tasks shows up in the office.
- [Hermes Agent](https://hermes-agent.nousresearch.com) (Nous Research): every Hermes Bot can take a desk, and the task board also reads Hermes's built-in Kanban.
- [Qoder](https://qoder.com): your local Qoder chats can take a desk too.
- Command-line tools behind CLI employees: [Google Antigravity CLI](https://antigravity.google), [Cursor CLI](https://cursor.com/cli), [GitHub Copilot CLI](https://github.com/features/copilot/cli), [OpenCode](https://opencode.ai), [Qwen Code](https://github.com/QwenLM/qwen-code), [Kimi Code](https://code.kimi.com) and MiniMax Code — BotOffice starts them on your computer to do the work.
- [Pixabay](https://pixabay.com): some of the app's music and sound effects come from Pixabay's royalty-free library — thanks to the creators.
- [Maidang's Bot Town](https://www.mdldm.club/grok-bots): some Bot employee prompts were inspired by Bot Town — thanks to Maidang for sharing.

## License

BotOffice is free-to-download, closed-source software. This repository publishes installers, update announcements, and project information only; it contains no source code. The LICENSE file inside the installer covers the applicable terms.

---

<p align="center">
  <a href="https://botoffice.ai"><img src="logo.svg" width="40" alt="BotOffice"></a><br>
  <b>BotOffice · Give every AI employee a desk</b><br>
  <sub><a href="https://botoffice.ai">botoffice.ai</a> · <a href="https://botoffice.ai/talent">Talent Wall</a> · <a href="https://botoffice.ai/deploy">Office Makeover</a> · <a href="https://botoffice.ai/pricing">Plans</a></sub><br>
  <sub>© Chengdu Duoyuan Culture Communication Co., Ltd.</sub>
</p>

<sub>Last updated: 2026-12-08 · v2.6.0</sub>
