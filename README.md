<p align="center"><img src="assets/logo.webp" alt="BOLZCUBE" width="430"></p>

<p align="center"><strong>English</strong> · <a href="docs/Deutsch.md">Deutsch</a> · <a href="docs/Chinese.md">简体中文</a> · <a href="docs/Spanish.md">Español</a></p>

# BOLZCUBE · One controller, one game library

**[▶ Christmas video · BC64, BOLZCUBE DS and BOLZCUBE 2DS](https://bolzcube.com/neuigkeiten.html?lang=en)** · Merry Christmas! Thank you for your support.

I’m Stefan, an independent developer in Germany. I’m building a living-room console that lets you pick a profile, assign controllers and launch compatible games from different generations without leaving the couch.

[**Try Monster Tamers**](#what-you-can-try-today) · [**Watch the DS tour**](docs/DS-Tour.md) · [**Development journal**](docs/Progress.md) · [**Partnerships**](#feedback-and-partnerships)

[bolzcube.com](https://bolzcube.com/) · [kontakt@bolzcube.com](mailto:kontakt@bolzcube.com)

![BOLZCUBE prototype menu with the CUBE-PLAY tile selected](assets/interface.webp)

*The running prototype. Choose a system with the controller and open it directly from the menu.*

| [BOLZCUBE DS](https://github.com/Bolzcube/BOLZCUBE-DS) | [WildVale](https://github.com/Bolzcube/WildVale) |
| --- | --- |
| [![DS menu tour](assets/ds-tour.jpg)](docs/DS-Tour.md) | [![WildVale tower](https://raw.githubusercontent.com/Bolzcube/WildVale/main/images/vale3.jpg)](https://github.com/Bolzcube/WildVale) |
| Explore the DS Lite menu and shared favourites. | See the tower, stone guardian and snowy valley in early game images. |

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

| Project | Status as of 24 December 2026 | What comes next |
| --- | --- | --- |
| **BOLZCUBE** | Working console prototype. Online play worked in my recent network tests. | Test more hardware, controllers and network conditions before production. |
| **BOLZCUBE DS** | DS Lite requires an R4 card. A free release is coming soon. | Request it now by email · [kontakt@bolzcube.com](mailto:kontakt@bolzcube.com?subject=BOLZCUBE%20DS%20-%20DS%20Lite%20R4) |
| **BOLZCUBE 2DS** | Currently requires a modded Nintendo 2DS or 3DS. | A separate R4 version will follow later. |
| **BC64** | In simulation, BC64 loaded all 16 time trial starting grids. | A full race and a test on a physical DS Lite are still pending. |
| **WinBolzcube** | Planned Windows edition for playing directly on a PC. | A small fee is planned. The price and release date are still open. |
| **BOLZCUBE handheld** | Long-term hardware goal, separate from the DS project. | Requires funding and a production partner or manufacturing capacity. |

**BOLZCUBE DS will be free** through the website after registration and email confirmation, alongside the Monster Tamers demo. The DS build is still in development. The six-system observation applies to the games tested so far. It does not imply full catalog compatibility.

## Inside the project

[Console prototype](docs/Console.md) · [Controller tests](docs/Controller.md) · [December update](docs/December-2026.md) · [Project news](https://bolzcube.com/neuigkeiten.html?lang=en)

What happens in the short interval before a game starts its own sound program? I’ve worked on a high-level emulation (HLE) of the SNES audio boot step. [Read about its scope and what the tests show](docs/SNES-audio.md).

| Controller assignment on the prototype | Enclosure design concept |
| --- | --- |
| ![Controller configuration screen](assets/controllers.webp) | ![Concept rendering of the proposed console enclosure](assets/product.webp) |

## Feedback and partnerships

**Players and developers** · [Share a test result or ask a technical question](https://github.com/Bolzcube/BOLZCUBE-OS/issues/new/choose). Include the platform, the steps you took and what you saw. Please keep personal data, game files, firmware and private download links out of public issues.

**Hardware and distribution partners** · I’m looking for a partner to manufacture and sell a compact console. I handle BOLZCUBE OS, hardware adaptation and software updates. [Contact Stefan](mailto:kontakt@bolzcube.com) to discuss a pilot or distribution arrangement.

[Instagram](https://www.instagram.com/bolzcube/) · [TikTok](https://www.tiktok.com/@bolzcube) · [Bilibili](https://space.bilibili.com/3747579766509236)

This repository contains public project notes, images and a menu video. Source code, system images, game files and BIOS files are outside its scope. BOLZCUBE is an independent project. Product names identify the systems discussed and imply no endorsement.
