<img src="docs/corevia/cover.svg" width="100%" alt="Corevia Game Studio: directors, leads, specialists and engine teams">

Building a game alone is hard because nobody disagrees with you. This template puts a studio around one Claude Code session: a director who protects the idea, a lead who asks for tests, a producer who asks when it will be done.

<sub>Built on [Claude Code Game Studios](https://github.com/Donchitos/Claude-Code-Game-Studios) by Donchitos · MIT · part of the [Corevia toolkit](https://github.com/Berkedrms)</sub>

## You stay the boss

The agents do not run off and build a game. For every decision they ask first, show you two to four options with their trade-offs, and wait. Nothing is written until you say yes.

## Open the studio

```bash
git clone https://github.com/Berkedrms/corevia-game-studio.git my-game
cd my-game
claude
```

Then type `/start`. It asks where you are, from "no idea yet" to "I already have a prototype", and takes you to the right step.

## From idea to release

| Stage | Commands to know |
|---|---|
| Find the game | `/brainstorm` `/art-bible` `/map-systems` |
| Design it | `/design-system` `/design-review` `/balance-check` |
| Set it up | `/setup-engine` `/create-architecture` `/create-stories` |
| Build it | `/dev-story` `/code-review` `/story-done` |
| Bring in a team | `/team-combat` `/team-level` `/team-ui` `/team-audio` |
| Test it | `/qa-plan` `/smoke-check` `/playtest-report` |
| Ship it | `/release-checklist` `/patch-notes` `/hotfix` |

## Who works here

- **3 directors:** creative, technical and a producer
- **8 leads:** design, code, art, audio, narrative, QA, release and localization
- **23 specialists,** from level design and shaders to security and accessibility
- **15 engine experts,** five each for Godot, Unity and Unreal

Eleven rule files apply by folder. Code in `src/gameplay` may not contain hard-coded values, for example, while `prototypes` is allowed to be messy. Twelve hooks check commits, assets and session notes along the way.

It also works for a game you have already started: open Claude Code in your project with these files and run `/adopt`.

## Credits

Corevia Game Studio stands on [Claude Code Game Studios](https://github.com/Donchitos/Claude-Code-Game-Studios) by Donchitos. The core work is theirs and their license applies: see [LICENSE](LICENSE). The original documentation is kept word for word in [UPSTREAM.md](UPSTREAM.md).

I maintain this edition, including the cover, the guide on this page and its place in the Corevia toolkit.

## Türkçe

Tek kişilik oyun geliştirmeye stüdyo düzeni getiriyor: 49 ajan, 72 komut. Yönetmenler fikri koruyor, liderler test istiyor, karar her zaman sende kalıyor. Godot, Unity ve Unreal için ayrı uzmanlar var.

---

**Corevia toolkit:** [Studio](https://github.com/Berkedrms/corevia-studio) · [Agents](https://github.com/Berkedrms/corevia-agents) · [Skills](https://github.com/Berkedrms/corevia-skills) · [Library](https://github.com/Berkedrms/corevia-library) · [Dev Team](https://github.com/Berkedrms/corevia-dev-team) · [Code Kit](https://github.com/Berkedrms/corevia-code-kit) · **Game Studio** · [Godot](https://github.com/Berkedrms/corevia-godot) · [Image Lab](https://github.com/Berkedrms/corevia-image-lab) · [Office 3D](https://github.com/Berkedrms/corevia-office-3d) · [Screen](https://github.com/Berkedrms/corevia-screen)

Made by [Berke Durmuş](https://github.com/Berkedrms) in İstanbul · [LinkedIn](https://www.linkedin.com/in/berke-durmus)
