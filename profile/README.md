<h1>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/fapost-reel/reel/main/brand/logo-white.svg">
    <img src="https://raw.githubusercontent.com/fapost-reel/reel/main/brand/logo.svg" alt="Reel" height="72">
  </picture>
</h1>

Reel takes a coding task on your Mac from a description to a pull request.

You describe what you want. Reel judges how risky it is, chooses the steps, and starts a fresh Claude Code agent for each
one. It runs the project's own checks itself, sends back what fails, and stops to ask you where a decision is yours. A page
in your browser shows every step as it happens.

The process is code, not a prompt, so no agent can skip a step. The agents work in a macOS sandbox, on your Mac and on your
own Claude subscription. Reel sends nothing about its use to anybody. MIT-licensed.

**Reel is at an early stage.** You build it from the sources, and for now it is meant for work on Reel itself, not on your
work projects.

**[Get started](https://github.com/fapost-reel/reel#first-run)** · **[Changelog](https://github.com/fapost-reel/reel/blob/main/CHANGELOG.md)** · **[What is ahead](https://github.com/fapost-reel/reel#what-is-ahead)**

## Repositories

| | |
|---|---|
| [**reel**](https://github.com/fapost-reel/reel) | The program: the daemon, the page in your browser, and the decisions behind them |

## Contributing

Issues and pull requests are welcome. [AGENTS.md](https://github.com/fapost-reel/reel/blob/main/AGENTS.md) says how work goes
here, for people and agents alike.

Reel grew out of [Jig](https://github.com/fapost-jig/jig). It is not a product of Anthropic.
