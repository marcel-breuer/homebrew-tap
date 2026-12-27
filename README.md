# Homebrew Tap

[Homebrew](https://brew.sh) casks for my open-source macOS menu bar apps.

| App | What it does | Requires | Install |
| --- | --- | --- | --- |
| [TokenGlance](https://github.com/marcel-breuer/tokenglance) | Shows token usage from AI coding tools | macOS 14 | `brew install --cask marcel-breuer/tap/tokenglance` |
| [DockerSweep](https://github.com/marcel-breuer/docker-sweep) | Monitors and cleans local Docker storage | macOS 13 | `brew install --cask marcel-breuer/tap/dockersweep` |
| [Portnado](https://github.com/marcel-breuer/portnado) | Gives local dev servers stable `.localhost` names | macOS 14 | `brew install --cask marcel-breuer/tap/portnado` |

All casks currently support Apple silicon only.

## Update and uninstall

```sh
brew update
brew upgrade --cask tokenglance
brew uninstall --cask tokenglance
```

Release workflows in the app repositories update the versions and checksums here. Please report app problems in the repository of the affected app.
