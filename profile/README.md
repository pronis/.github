<p align="center"><img src="https://raw.githubusercontent.com/pronis/pronis/main/docs/img/cockpit.png" alt="The Pronis cockpit" width="820"></p>

**Pronis** is a personal AI layer that runs on your own computer: a small local model by default, a cloud model only if you allow one, and a cockpit on your desktop where your chats, mail, notes, research and coding agents meet.

**Start at [pronis/pronis](https://github.com/pronis/pronis).** It is the composition root: its README explains what Pronis does, and its installer clones every other repository below for you.

| Repository | Role |
| --- | --- |
| [pronis](https://github.com/pronis/pronis) | Composition root: installer, boot, doctor, policy, background jobs, alignment, the docs. |
| [engine](https://github.com/pronis/engine) | The fork of [OpenJarvis](https://github.com/open-jarvis/OpenJarvis): agents, tools, memory, the chat server. |
| [context](https://github.com/pronis/context) | The context proxy every model call passes through: caps, redaction, ledger, routing. |
| [surface](https://github.com/pronis/surface) | The cockpit, the avatar and the desktop window. |
| [senses](https://github.com/pronis/senses) | What reaches the engine from outside, marked untrusted at the door and scored before it can interrupt you. |
| [voice](https://github.com/pronis/voice) | Speech in and out. |
| [research](https://github.com/pronis/research) | The research lane: questions in, pages of cited claims out. |
| [hands](https://github.com/pronis/hands) | Desktop control, each input behind an approval card. |

The engine, the surface, the context proxy, the background runner and the memory are the core; everything else is an addon you switch on or off in the cockpit's Marketplace. A few addons are still in development and not published yet.

Apache-2.0. Linux. Early.
