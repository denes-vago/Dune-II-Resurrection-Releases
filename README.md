![DUNE II: Resurrection](assets/dune-ii-resurrection-banner.png)

**DUNE II: Resurrection** rebuilds the classic real-time strategy campaign for modern systems,
with high-resolution windowed and fullscreen modes, modern controls, advanced AI, multiplayer,
and an integrated scenario editor.

Lead House Atreides, Harkonnen, or Ordos through the original campaign, or build a custom battle
around the rules you choose.

**[Download the latest release](https://github.com/denes-vago/Dune-II-Resurrection-Releases/releases/latest)**
· [All releases and version history](https://github.com/denes-vago/Dune-II-Resurrection-Releases/releases)

Available for **Windows, macOS, and Linux**. Every package includes its Java runtime;
no separate Java installation is required.

![A desert battlefield in DUNE II: Resurrection](assets/screenshots/header.png)

## Features

- **Complete campaign:** all 66 original scenarios, strategic maps, briefings, Mentats, and finales.
- **Modern battlefield control:** high-resolution windowed and fullscreen modes, multiple selection,
  formations, control groups, production queues, and rally points.
- **Advanced AI:** computer commanders expand, scout, manage their economy, and adapt their attacks.
- **Custom matches:** configure players, AI difficulty, alliances, match limits, and observer views.
- **Multiplayer:** host or join a lobby, coordinate through chat, and return for the next match.
- **Integrated editor:** create terrain, forces, objectives, reinforcements, and complete scenario packages.

## Download and install

Open the **[latest release](https://github.com/denes-vago/Dune-II-Resurrection-Releases/releases/latest)**
and choose the package for your operating system and processor:

| System | Processor | Package |
| --- | --- | --- |
| Windows | Intel / AMD, 64-bit | `windows-x64.msi` installer or `windows-x64.zip` portable package |
| macOS | Apple Silicon (M-series) | `macos-arm64.dmg` |
| macOS | Intel | `macos-x64.dmg` |
| Linux | Intel / AMD, 64-bit | `linux-x64.tar.gz` |
| Linux | ARM64 | `linux-arm64.tar.gz` |

The filenames begin with `d2r-` and the release version, followed by the platform shown above.

- **Windows:** run the MSI installer, or extract the entire portable ZIP and launch
  `Dune II Resurrection.exe`. Keep the extracted files together.
- **macOS:** open the DMG and drag `Dune II Resurrection.app` to Applications.
- **Linux:** extract the entire archive and launch `bin/Dune II Resurrection` from the extracted
  directory. Keep the extracted files together.

Packages are self-signed by **Dennis T. Vago**. Windows SmartScreen and macOS Gatekeeper may
display a warning on first launch. The certificate is not certified by Apple or Microsoft;
see the [verification guide](VERIFYING_RELEASES.md) to check the downloaded files.
On macOS, the self-signed application can require **Control-click → Open** on first launch.

### Saved games and settings

User data is stored outside the installed application directory:

| System | User data location |
| --- | --- |
| Windows | `%APPDATA%\Dune II Resurrection` |
| macOS | `~/Library/Application Support/Dune II Resurrection` |
| Linux | `$XDG_DATA_HOME/d2r`, or `~/.local/share/d2r` |

## Screenshots

Click a screenshot to view it at full size.

| Original campaign | Build your stronghold |
| :---: | :---: |
| [![House Atreides advisor presenting the campaign selection](assets/screenshots/benegesserit.png)](assets/screenshots/benegesserit.png) | [![A developed desert base during a quiet construction phase](assets/screenshots/peace.png)](assets/screenshots/peace.png) |
| Choose your House and conquer Arrakis. | Balance production, power, and spice. |

| Mission briefings | Tactical battle |
| :---: | :---: |
| [![Harkonnen Mentat delivering a late-campaign mission briefing](assets/screenshots/mentat.png)](assets/screenshots/mentat.png) | [![Large armies fighting across a developed desert battlefield](assets/screenshots/battle.png)](assets/screenshots/battle.png) |
| Campaign briefings and Mentat presentations. | Large formations collide across Arrakis. |

| Scenario editor | Multiplayer lobby |
| :---: | :---: |
| [![The integrated scenario editor showing terrain and structure tools](assets/screenshots/editor.png)](assets/screenshots/editor.png) | [![A multiplayer lobby with AI configuration and chat](assets/screenshots/lobby.png)](assets/screenshots/lobby.png) |
| Build and package new battlefields. | Configure players, teams, AI, and rules. |

## Verify a download

Each release includes detached `.sig` signatures, `SHA256SUMS`, `SHA256SUMS.sig`, the public
release key, the self-signed release certificate, and verification instructions.

Follow the [verification guide](VERIFYING_RELEASES.md), also included with every release.
The expected SHA-256 fingerprint of the release certificate is:

```text
96:0C:C7:80:33:D0:DB:20:B1:61:95:61:AB:DB:F1:FA:36:BA:DB:5E:52:FB:D9:F1:C7:80:CB:F2:3A:C0:D7:AA
```

## Feedback

Share questions and ideas in [Discussions](https://github.com/denes-vago/Dune-II-Resurrection-Releases/discussions),
or report bugs in [Issues](https://github.com/denes-vago/Dune-II-Resurrection-Releases/issues).

## About the project

Development began in 2012 as a hobby project. The game is written from scratch in Java,
without an existing game engine, with the aim of preserving the feel of Dune II while adding
modern controls and new ways to play.

DUNE II: Resurrection is an **unofficial fan-made project**. It is not affiliated with or endorsed
by the owners of the Dune franchise.
