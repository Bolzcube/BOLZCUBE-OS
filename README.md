<p align="center"><img src="assets/logo.webp" alt="BOLZCUBE" width="430"></p>

<p align="center"><strong>English</strong> · <a href="docs/Deutsch.md">Deutsch</a> · <a href="docs/Chinese.md">简体中文</a> · <a href="docs/Spanish.md">Español</a></p>

# BOLZCUBE · One controller, one game library

I’m Stefan, an independent developer in Germany. I’m building a living-room console that lets you pick a profile, assign controllers and launch compatible games from different generations without leaving the couch.

**[▶ BOLZCUBE DS · 24-second menu tour](https://github.com/Bolzcube/BOLZCUBE-OS/blob/main/docs/DS-Tour.md)** — See how I save favourites across six systems.

[Console prototype](https://github.com/Bolzcube/BOLZCUBE-OS/blob/main/docs/Console.md) · [OS and controller tests](https://github.com/Bolzcube/BOLZCUBE-OS/blob/main/docs/Controller.md) · [bolzcube.com](https://bolzcube.com/) · [kontakt@bolzcube.com](mailto:kontakt@bolzcube.com)

**[December 2026 · Six systems on a DS Lite](https://github.com/Bolzcube/BOLZCUBE-OS/blob/main/docs/December-2026.md)** · [News & screenshots](https://bolzcube.com/neuigkeiten.html?lang=en) · [Official website](https://bolzcube.com/?lang=en)

**[Try the Monster Tamers demo](https://bolzcube.com/?lang=en#interesse)** · [Project updates](https://bolzcube.com/neuigkeiten.html?lang=en) · [SNES audio boot notes](docs/SNES-audio.md) · [Instagram](https://www.instagram.com/bolzcube/) · [TikTok](https://www.tiktok.com/@bolzcube) · [Bilibili](https://space.bilibili.com/3747579766509236)

![BOLZCUBE prototype menu with the CUBE-PLAY tile selected](assets/interface.webp)

*The running prototype. Choose a system with the controller and open it directly from the menu.*

## What you can try today

[Monster Tamers](https://bolzcube.com/games.html?lang=en#monster-tamers) is my own adventure RPG. The demo takes you through the second seal. Swim, fly, build a house or hide a base. The guide is optional.

1. [Sign up on the BOLZCUBE website](https://bolzcube.com/?lang=en#interesse) and confirm your email address.
2. Follow the invitation in your inbox. Check your spam folder if it hasn’t arrived.
3. Choose the **Windows download** on a PC or play the **mobile version in your browser**.

[![Monster Tamers title artwork](assets/monster-tamers.webp)](https://bolzcube.com/games.html?lang=en#monster-tamers)

## WildVale

My second game is a **fantasy RPG** with co-op planned. In WildVale, you choose where you come from and which class to play. A beast tamer, for example, can invest in pack talents and give exhausted companions time to recover.

I’m currently working on character progression and how armour fits different characters in motion. WildVale is in development. [Follow development updates](https://bolzcube.com/neuigkeiten.html?lang=en).

## From the living room to a DS Lite

| Project | Status as of 20 December 2026 | What comes next |
| --- | --- | --- |
| **BOLZCUBE** | Working console prototype. Online play worked in my recent network tests. | Test more hardware, controllers and network conditions before production. |
| **BOLZCUBE DS** | Experimental OS for an R4 card on Nintendo DS Lite. In my tests, games from six systems ran smoothly. | Explore Nintendo 64 and GameCube support. Both are experimental. The 2DS and 3DS are later targets. |
| **WinBolzcube** | Planned Windows edition for playing directly on a PC. | A small fee is planned. The price and release date are still open. |
| **BOLZCUBE handheld** | Long-term hardware goal, separate from the DS project. | Requires funding and a production partner or manufacturing capacity. |

**BOLZCUBE DS will be free** through the website after registration and email confirmation, alongside the Monster Tamers demo. The DS build is still in development. The six-system observation applies to the games tested so far. It does not imply full catalog compatibility.

## Inside the project

What happens in the short interval before a game starts its own sound program? I’ve worked on a high-level emulation (HLE) of the SNES audio boot step. [Read about its scope and what the tests show](docs/SNES-audio.md).

| Controller assignment on the prototype | Enclosure design concept |
| --- | --- |
| ![Controller configuration screen](assets/controllers.webp) | ![Concept rendering of the proposed console enclosure](assets/product.webp) |

## Feedback and partnerships

**Players and developers** · [Share a test result or ask a technical question](https://github.com/Bolzcube/BOLZCUBE-OS/issues/new/choose). Include the platform, the steps you took and what you saw. Please keep personal data, game files, firmware and private download links out of public issues.

**Hardware and distribution partners** · I’m looking for a partner to manufacture and sell a compact console. I handle BOLZCUBE OS, hardware adaptation and software updates. [Contact Stefan](mailto:kontakt@bolzcube.com) to discuss a pilot or distribution arrangement.

This repository contains public project notes and images. Source code, system images, game files and BIOS files are outside its scope. BOLZCUBE is an independent project. Product names identify the systems discussed and imply no endorsement.
