<p align="center"><img src="https://raw.githubusercontent.com/pronis/pronis/main/docs/img/cockpit.png" alt="The Pronis cockpit" width="820"></p>

**Pronis** is an AI assistant that runs on your own computer. It uses a small local model by default and a cloud model only if you allow one. Its cockpit, a page on your desktop, shows your chats, mail, notes, research and coding agents. It is shared by people who trust each other, friends or a whole community pooling their computers.

### Start at [pronis/pronis](https://github.com/pronis/pronis)

Read that one first: its README explains what Pronis does and how to install it, and its installer clones every other repository here.

- **Try the app** on Windows, Linux or Android ([download](https://github.com/pronis/pronis/releases/latest)), with a model on your computer, your own API key, or a friend's Pronis.
- **Run your own box**, a Linux computer running all of Pronis: [install it](https://github.com/pronis/pronis#your-own-box-linux), or [let your coding agent do it](https://github.com/pronis/pronis#or-let-your-coding-agent-do-it).

<details>
<summary>All repositories</summary>

| Repository | Role |
| --- | --- |
| [pronis](https://github.com/pronis/pronis) | Composition root: installer, boot, doctor, policy, background jobs, alignment, the docs. |
| [engine](https://github.com/pronis/engine) | The fork of [OpenJarvis](https://github.com/open-jarvis/OpenJarvis): agents, tools, memory, the chat server, and the app. |
| [context](https://github.com/pronis/context) | The context proxy every model call passes through: caps, redaction, ledger, routing. |
| [surface](https://github.com/pronis/surface) | The cockpit, the avatar and the desktop window. |
| [senses](https://github.com/pronis/senses) | What reaches the engine from outside, marked untrusted at the door and scored before it can interrupt you. |
| [voice](https://github.com/pronis/voice) | Speech in and out. |
| [research](https://github.com/pronis/research) | The research lane: questions in, pages of cited claims out. |
| [hands](https://github.com/pronis/hands) | Desktop control, each input behind an approval card. |

The engine, the surface, the context proxy, the background runner and the memory are the core. Everything else is an addon you switch on or off in the cockpit's Marketplace. A few addons are still in development and not published yet.

</details>

Apache-2.0. Early.
