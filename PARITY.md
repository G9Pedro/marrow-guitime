# Parity with GUI Time

Upstream: [Haage001/GUI-Time](https://github.com/Haage001/GUI-Time), branch `main`, commit `f69de14d5c1efdb93f847a73974b91d231b49815`,
CC0-1.0.

## Features and options

| Upstream | Here |
|---|---|
| Clock item and `hh:mm` of the overworld | same |
| Five positions and four display modes (config file) | settings screen |
| Sleep sign at upstream's times for clear, rain and thunder, and a warning sign before | same images and times |
| Phantom image at night after the threshold (disabled: `showPhantomIndicator` is `final false`) | works, off by default |

## Differences

| Upstream | Here | Why |
|---|---|---|
| Reads the client's rain and thunder levels | Rain above 0.2, thunder times rain above 0.9 | Minecraft's own thresholds, applied to the levels Marrow gives |
| Overworld clock is read in every dimension | In the Nether and End it is the game time plus the offset last seen in the overworld | Marrow gives the clock of the current world; joining outside the overworld shows game time until the overworld is visited |
| Time since rest starts at 0 each session, replaced by the server's statistic when one arrives | Saved per world, saved every 5 s | No statistics packet for mods; up to 5 s can be lost on leaving |
| Hidden with F1 | same | |

## Better than the original

| What | Proof |
|---|---|
| The phantom indicator can be used | test "the phantom sign counts the ticks since sleep..." |
| The count survives leaving the world | same test |
| Dying starts the count again | test "sleeping and dying start the count again..." |
