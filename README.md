# AZYL.harbor

*Formerly AZYL.studio (until 1.2.0). The command `azyl-studio` still works, and the next install moves an older one over.*

**Governed agentic AI, local and remote.** One download holds the whole suite: [AZYL.inference](https://azyl.ai/research/inference/) (your local models), [AZYL.agents](https://azyl.ai/research/agents/) (agents that work together, with approvals and an audit trail), [AZYL.memory](https://azyl.ai/research/memory/) (what they remember) and AZYL.harbor, the one app that puts them in a single window with one sidebar, one search and **one password**. The programs are small and compiled, their web apps are inside them, and each opens as its own window in the same look as [azyl.ai](https://azyl.ai). There is an Android app for your phone.

![The Today page of AZYL.harbor: a sidebar with the six places, a headline "Governed agentic AI, local and remote.", four figures (the model loaded, agents working, what is waiting on you, what is remembered), and a card for each of Agents, Local Models and Memory](docs/today.webp)

More at **[azyl.ai/research/harbor](https://azyl.ai/research/harbor/)**.

## Governance

Agents and chats run commands, change files and browse the web. Harbor is where you say what they may do, see what they did, and stop them.

![The Activity page of AZYL.harbor: a timeline of what agents and chats did, each line with the command, what allowed it and how it ended](docs/activity.webp)

- **Approve from anywhere.** What waits for your yes, from an agent or a chat, is on Today: the exact command, why it asks and how long it waits, with Allow and Deny. The Android app can listen while it is closed and show the question as a notification; the answer needs the phone unlocked. Nothing passes through a push service: the phone asks your own Harbor.
- **Your rules.** *Ask me first*, *never* or *allow*, for a command or a kind of tool, for the agents, the chat or both. *Ask* and *never* hold with Full access on too. Try a command to see what each app would do with it; nothing is run.
- **One record.** **Activity** is one timeline of who did what, in which chat, what allowed it and how it ended. AZYL.agents and the chat each seal their record line by line (every line carries the hash of the one before), and you can check the seals or export them there. It shows careless or partial edits; someone with your user account could rewrite a whole file.
- **Pause everything.** Stops the agents in the middle of what they do and takes the tools from the chats, until you carry on. Chats still answer.
- **Trace an answer.** On any reply: what it was given from memory, the pages it read and the tools it used, with why each was allowed.
- **Memory, reviewed in groups.** What waits for a look is sorted into groups to accept or reject at once, with undo.

The rules can't reach inside a Hermes or a Claude Code agent: those run their own commands, under their own settings. The pause does stop their replies. The Rules page says which agents follow the rules.

![The Rules page of AZYL.harbor: rules in plain words, and a box to try a command without running it](docs/rules.webp)

## What it does

![Agents inside AZYL.harbor: the Harbor sidebar on the left, a room called Release 2.4 readiness in the middle, and the room's state on the right](docs/agents-room.webp)

- **One app, six places.** Today, Chat, Agents, Local Models, Memory and Governance share one sidebar, with the open place's own lists under it. `Ctrl+Alt+1…6` switch between them. Each screen has its own address, so bookmarks and Back work, and each app stays loaded once opened, so a half-written message or a reply being written is still there when you come back.
- **One search.** `Ctrl+K` from anywhere searches chats, models, agents' rooms, messages and tickets, and what is remembered, and takes you to the answer.
- **Today.** What is waiting on you across all three apps (approvals, go-aheads, reviews, questions, memory notes), which agents are working, the model that is loaded, how much is remembered, and a quiet line of readings: disk, memory, video memory. A strip appears above it only when something is off: a disk nearly full, memory running out, something stopped for lack of memory, video memory full, or a graphics card that is busy but held at a low clock.
- **Chat with a model or an agent.** Chat always opens a new chat. Its list of models has three groups: your local models, remote models (a model an agent reaches by signing in to a plan, such as Grok, ChatGPT or Claude; the sign-in belongs to that agent, so choosing it opens the agent's own chat) and your agents by name.

![A new chat in AZYL.harbor with the model list open: Local models, Remote models and Agents](docs/chat-picker.webp)

- **The chat has the tools an agent has.** Switch on **Tools** in the message box and a model can run commands in a sandbox (the system read-only, your home folder out of sight, only a workspace of its own writable), keep files in that workspace, search the web, drive a browser or a desktop of its own, draw a page it wrote and look at it, and search your earlier chats. It asks first where that matters: a command only when it could do harm, and anything outside its workspace always. Agents got the page preview the chat already had, so the two kits are the same.
- **Hand a chat to an agent. Make an agent from a model.** A chat becomes a ticket on the task board with its latest messages and a link back; a model becomes an agent in AZYL.agents that answers through AZYL.inference.
- **Mission control and the memory graph, one click away.** The Overview of Agents and of Local Models link to Mission control, and Memory's to the graph.
- **Notifications.** A reply that is ready, a question for you, something to review: when you are looking at another window Harbor tells you, and the window title counts what is waiting.
- **Two apps side by side** on a wide window, with a divider you can drag.
- **Three looks.** One app (the default), a rail of apps down the side, or a bar along the top: **Settings → Harbor looks like**. Dark, light, or the system's.
- **Light on video memory.** About a third less than the bare pages on a 4K window, so a model can use it instead; `azyl-harbor gpu off` draws the window on the processor, with none.
- **From your phone.** `azyl-harbor remote on` publishes Harbor privately on your tailnet with Tailscale: only your Tailscale account gets in, then only with your password, and nothing is open to the internet. On a phone the places, with their names, are one bar along the bottom where a thumb reaches, with the pages of the open place (Today's Activity and Rules, the agents' Inbox and Board, Local Models' Engine and Requests, Memory's Claims and Review) in a row above it. There is an Android app, and **Settings → On your phone** shows a QR code.

![AZYL.harbor on a phone: Today, the Agents overview and the model list](docs/phones.webp)

## What is in the download, and how it fits together

Four programs, installed together and started together: **AZYL.harbor** (the window and the one address), **AZYL.inference** (models on llama.cpp and other engines, and the chat), **AZYL.agents** (agents, rooms, the task board, approvals) and **AZYL.memory** (what agents and chats remember, with where each memory came from). Harbor is a shell in front of the other three: it carries their pages and calls on one address (`/inference/`, `/agents/`, `/memory/`), and each program keeps its own data and still works on its own address too. Harbor itself stores nothing but its settings, your rules and the password's hash.

**One password.** On the first screen you choose one password. It opens Harbor, AZYL.agents and AZYL.memory, here and on your phone: you sign in once, not once per app. It is kept only as a scrypt hash, in a file that only you can read; `azyl-harbor password` in a terminal changes it, and so does Harbor's settings.

## Download

From [**Releases**](https://github.com/planetwally/azyl.harbor/releases/latest):

| File | For |
|---|---|
| `azyl-harbor-<version>-linux-x86_64.tar.gz` | the whole suite, for Linux on x86_64 with systemd and glibc 2.39 or newer: Fedora 40+, Ubuntu 24.04+, Debian 13+ |
| `azyl-harbor-<version>.apk` | Android 11+ (the app opens your AZYL.harbor over Tailscale; the same file is inside the download) |
| `SHA256SUMS` | Checksums for both |

macOS and Windows builds aren't available yet.

## Install (Linux)

```sh
tar xzf azyl-harbor-*-linux-x86_64.tar.gz
cd azyl-harbor-*-linux-x86_64
./install.sh --at-login     # or ./install.sh to start it only when you open it
```

That puts the four programs in `~/.local/lib`, adds four systemd user services and **AZYL Harbor** to your app menu, and gives you the `azyl-harbor` command (`azyl-harbor` opens it; `status`, `stop all`, `restart all`, `logs`, `password`, `remote on`), `azyl` (a terminal chat) and `azyl-memory`. Open **AZYL Harbor**: the first screen asks you to choose your password. It opens in its own window in a Chromium-family browser (Chrome, Vivaldi, Brave, Edge), or in your default browser.

Everything runs as your user and listens on this computer only (`127.0.0.1`: Harbor on 8088, AZYL.agents on 8090, AZYL.inference on 8092, AZYL.memory on 8094); `azyl-harbor remote on` publishes Harbor, and only Harbor, on your tailnet over HTTPS, with Tailscale. The one password stands at Harbor's door and at AZYL.agents'; AZYL.inference's and AZYL.memory's own ports answer any user of the computer, as they always have, so on a computer you share with others use them through Harbor. `./install.sh --remove` uninstalls the programs and keeps your data. Your models stay where you put them.

The download contains no source code: the programs, the installer and launcher, the Android app, the license and the third-party notices.

## The Android app

Run `azyl-harbor remote on` (needs [Tailscale](https://tailscale.com) on the computer and the phone). On your phone, open the address it shows, then **Settings → On your phone → Get the Android app**, and allow the install. Or install the `.apk` from the release directly. The app asks for your Harbor's address once (`https://<your computer>.<your tailnet>.ts.net:8088/`) and remembers it; then it asks for your password, once. **Settings → Notifications → Listen when it is closed** turns on questions with Allow and Deny while the app is closed (it is off until you choose it).

## License

The suite is free for **noncommercial** use: personal use, research, study, hobby projects, and use by charities, schools and public bodies. All four programs are under the [PolyForm Strict License 1.0.0](LICENSE.md). **Commercial use, and distributing them, changing them or building on them for any purpose, needs a separate license**; ask at [wally@azyl.ai](mailto:wally@azyl.ai?subject=AZYL.harbor%20commercial%20license).

Downloads up to version 1.3.0 came with the PolyForm Noncommercial License 1.0.0 for AZYL.harbor, AZYL.inference and AZYL.agents; those copies keep it.

The programs include open-source components under their own licenses, and their web apps carry fonts under the SIL Open Font License; see `THIRD-PARTY-NOTICES.txt` in the download.

Copyright (c) 2026 Wally Koscielny · [azyl.ai](https://azyl.ai)
