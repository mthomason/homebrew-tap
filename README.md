# Michael Thomason's Homebrew Tap

Official [Homebrew](https://brew.sh) tap for [**MAD Designer**](https://github.com/mthomason/MAD) and [**Objective Morality**](https://github.com/mthomason/ObjectiveMorality).

## Install

### Objective Morality

```sh
brew install mthomason/tap/objective-morality
```

The formula installs the Python package in an isolated Homebrew virtualenv and exposes the `morals` command. The engine and the one-shot commands have no third-party runtime dependencies; the formula also installs the optional `interactive` extra (Questionary and its dependencies) so `morals new --interactive` works by default.

### MAD Designer

```sh
brew install --cask mthomason/tap/mad-designer
```

Or tap first and then install:

```sh
brew tap mthomason/tap
brew install --cask mad-designer
```

## Links

- **MAD repository:** [github.com/mthomason/MAD](https://github.com/mthomason/MAD)
- **MAD documentation:** [docs.everydayapps.com/macos.html](https://docs.everydayapps.com/macos.html)
- **MAD releases:** [github.com/mthomason/MAD/releases](https://github.com/mthomason/MAD/releases)
- **Objective Morality repository:** [github.com/mthomason/ObjectiveMorality](https://github.com/mthomason/ObjectiveMorality)
- **Objective Morality documentation:** [om.everydayapps.com](https://om.everydayapps.com/)
- **Objective Morality releases:** [github.com/mthomason/ObjectiveMorality/releases](https://github.com/mthomason/ObjectiveMorality/releases)
