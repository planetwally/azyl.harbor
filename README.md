# AZYL.studio

**Everything you run, in one place.** One app for [AZYL.inference](https://azyl.ai/products/inference/), [AZYL.agents](https://azyl.ai/products/agents/) and [AZYL.memory](https://azyl.ai/products/memory/): your local models, your agents and what they remember, in one window, with one sidebar and one search. It's one small Rust program (about 5 MB) with its web app built in, opened as its own window, in the same look as [azyl.ai](https://azyl.ai). There is an Android app for your phone.

![The Today page of AZYL.studio: a sidebar with the five places, a headline "Everything you run, in one place.", four figures (the model loaded, agents working, what is waiting on you, what is remembered), and a card for each of Agents, Local Models and Memory](docs/today.webp)

More at **[azyl.ai/products/studio](https://azyl.ai/products/studio/)**.

## What it does

![Agents inside AZYL.studio: the Studio sidebar on the left, a room called Release 2.4 readiness in the middle, and the room's state on the right](docs/agents-room.webp)

- **One app, five places.** Today, Chat, Agents, Local Models and Memory share one sidebar, with the open place's own lists under it. `Ctrl+Alt+1…5` switch between them. Each screen has its own address, so bookmarks and Back work, and each app stays loaded once opened, so a half-written message or a reply being written is still there when you come back.
- **One search.** `Ctrl+K` from anywhere searches chats, models, agents' rooms, messages and tickets, and what is remembered, and takes you to the answer.
- **Today.** What is waiting on you across all three apps (approvals, go-aheads, reviews, questions, memory notes), which agents are working, the model that is loaded, how much is remembered, and a quiet line of readings: disk, memory, video memory. A strip appears above it only when something is off: a disk nearly full, memory running out, something stopped for lack of memory, video memory full, or a graphics card that is busy but held at a low clock.
- **Chat with a model or an agent.** Chat always opens a new chat. Its list of models has three groups: your local models, remote models (a model an agent reaches by signing in to a plan, such as Grok, ChatGPT or Claude; the sign-in belongs to that agent, so choosing it opens the agent's own chat) and your agents by name.

![A new chat in AZYL.studio with the model list open: Local models, Remote models and Agents](docs/chat-picker.webp)

- **Hand a chat to an agent. Make an agent from a model.** A chat becomes a ticket on the task board with its latest messages and a link back; a model becomes an agent in AZYL.agents that answers through AZYL.inference.
- **Mission control and the memory graph, one click away.** The Overview of Agents and of Local Models link to Mission control, and Memory's to the graph.
- **Notifications.** A reply that is ready, a question for you, something to review: when you are looking at another window Studio tells you, and the window title counts what is waiting.
- **Two apps side by side** on a wide window, with a divider you can drag.
- **Three looks.** One app (the default), a rail of apps down the side, or a bar along the top: **Settings → Studio looks like**. Dark, light, or the system's.
- **Light on video memory.** About a third less than the bare pages on a 4K window, so a model can use it instead; `azyl-studio gpu off` draws the window on the processor, with none.
- **From your phone.** `azyl-studio remote on` publishes Studio privately on your tailnet with Tailscale: only your Tailscale account gets in, and nothing is open to the internet. On a phone the five places become a strip along the top. There is an Android app, and **Settings → On your phone** shows a QR code.

![AZYL.studio on a phone: Today, the Agents overview and the model list](docs/phones.webp)

## What it is, and is not

AZYL.studio is a shell, not a rewrite. The three apps stay separate programs with their own data, releases and addresses, and each still works alone; Studio sits in front of them and carries their pages and calls on one address (`/inference/`, `/agents/`, `/memory/`). **It shows the AZYL apps; it does not include them.** AZYL.inference is [its own download](https://github.com/planetwally/azyl.inference/releases/latest); AZYL.agents and AZYL.memory are in early access (see [azyl.ai/products](https://azyl.ai/products/)). An app that isn't installed says so, and the rest carry on.

Studio stores nothing: no database, no chats, no keys or passwords. Each app keeps its own rules for who may use it (AZYL.agents asks for its password, AZYL.memory sits behind it, AZYL.inference trusts this computer and your Tailscale login), and Studio passes requests on as they came.

## Download

From [**Releases**](https://github.com/planetwally/azyl.studio/releases/latest):

| File | For |
|---|---|
| `azyl-studio-<version>-linux-x86_64.tar.gz` | Linux on x86_64 with glibc 2.39 or newer: Fedora 40+, Ubuntu 24.04+, Debian 13+ |
| `azyl-studio-<version>.apk` | Android 11+ (the app opens your AZYL.studio over Tailscale) |
| `SHA256SUMS` | Checksums for both |

macOS and Windows builds aren't available yet.

## Install (Linux)

```sh
tar xzf azyl-studio-*-linux-x86_64.tar.gz
cd azyl-studio-*-linux-x86_64
./install.sh --at-login     # or ./install.sh to start it only when you open it
```

That adds **AZYL Studio** to your app menu and the `azyl-studio` command (`azyl-studio` opens it, and `azyl-studio start | stop | restart | status | logs` manage the server). It opens in its own window in a Chromium-family browser (Chrome, Vivaldi, Brave, Edge), or in your default browser.

It runs as your user, in a systemd user service, and listens on `127.0.0.1:8088` only; `azyl-studio remote on` publishes it on your tailnet, over HTTPS, with Tailscale. It finds AZYL.inference on port 8092 and AZYL.agents on port 8090. `./install.sh --remove` uninstalls it and keeps its settings, and the apps it shows are never touched.

The download contains no source code: the program, the installer and launcher, the Android app, the license and the third-party notices.

## The Android app

Run `azyl-studio remote on` (needs [Tailscale](https://tailscale.com) on the computer and the phone). On your phone, open the address it shows, then **Settings → On your phone → Get the Android app**, and allow the install. Or install the `.apk` from the release directly. The app asks for your Studio's address once (`https://<your computer>.<your tailnet>.ts.net:8088/`) and remembers it.

## License

AZYL.studio is free for **noncommercial** use under the [PolyForm Noncommercial License 1.0.0](LICENSE.md): personal use, research, study, hobby projects, and use by charities, schools and public bodies. You may modify it and share it for those purposes too. **Commercial use, including commercial use of a modified version, needs a separate license**; ask at [wally@azyl.ai](mailto:wally@azyl.ai?subject=AZYL.studio%20commercial%20license).

The program includes open-source components under their own licenses, and its web app carries fonts under the SIL Open Font License; see `THIRD-PARTY-NOTICES.txt` in the download.

Copyright (c) 2026 Wally Koscielny · [azyl.ai](https://azyl.ai)
