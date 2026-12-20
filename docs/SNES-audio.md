[← BOLZCUBE](../README.md) · [Deutsch](#deutsch)

# SNES audio · Before the first note

An SNES game supplies a sound program to the audio processor. Something has to receive that program before it can run. This short boot phase is the part I worked on.

```text
Game starts  →  Audio boot handshake  →  Program transfer  →  Game sound program takes over
                 └─────── BOLZCUBE HLE scope ───────────┘
```

## What the HLE does

High-level emulation (HLE) reproduces the behaviour the game expects during startup. The aim is to let it hand over its sound program without bundling the original audio boot ROM. Once the handoff is complete, the emulator’s existing audio processor and sound hardware emulation continue the work.

I tested the approach in an experimental build based on [Mesen](https://github.com/SourMesen/Mesen2). The audio boot work is an independent BOLZCUBE experiment. Credit for the underlying emulator belongs to its contributors.

## How to read the evidence

Synthetic tests exercised the startup behaviour. A game reaching its title screen is a useful observation, but it does not establish accurate timing or correct audio throughout a play session. There is no public compatibility percentage.

Three questions help separate possible issues when testing:

- **Startup** — Does the game progress beyond the audio handoff?
- **Playback** — Do music and effects begin when expected?
- **Repeatability** — Does the same behaviour occur after a fresh start?

For technical discussion, describe the observed behaviour and test environment in text. Please keep ROMs, firmware, private builds and dumps out of reports.

## Deutsch

Bevor ein SNES-Spiel Musik abspielen kann, überträgt es sein Tonprogramm an den Audioprozessor. Die eigene High-Level-Emulation von BOLZCUBE bildet das erwartete Verhalten während dieser kurzen Startphase nach. So soll die Übergabe ohne mitgeliefertes Original-Boot-ROM funktionieren. Danach übernimmt die vorhandene Audioemulation.

Ich habe diesen Ansatz in einer experimentellen, auf Mesen basierenden Version mit synthetischen Tests erprobt. Für die Bewertung trenne ich drei Beobachtungen. Startet das Spiel zuverlässig? Setzen Musik und Geräusche zum richtigen Zeitpunkt ein? Lässt sich das Ergebnis nach einem Neustart wiederholen? Ein erfolgreicher Start allein belegt noch keine fehlerfreie Tonwiedergabe im gesamten Spiel.
