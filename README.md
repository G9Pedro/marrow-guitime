# GUI Time (Unofficial Marrow Port)

<!-- pictures -->
<img src="./docs/logo.svg" width="96" align="right" alt="">

![GUI Time in the game](./docs/cover.webp)

![later](./docs/later.webp)

![noon](./docs/noon.webp)
<!-- /pictures -->

A clock in a screen corner, a red `!` when you can sleep and a second sign shortly before that.
For Minecraft `26.4.1` with [Marrow](https://marrowmc.com), written in Blood. Client only: it works on any server.

> **Unofficial port:** This project is an independent, unofficial Marrow port of
> [Haage001/GUI-Time](https://github.com/Haage001/GUI-Time) (branch `main`, commit
> `f69de14d5c1efdb93f847a73974b91d231b49815`, CC0-1.0). It is not made by, endorsed by, or affiliated with the upstream author or
> Mojang Studios. It was written new in Blood after the behaviour of the upstream mod.

## Settings

| Option | Default |
|---|---|
| HUD corner: top left, top right, top center, bottom left, bottom right | bottom right |
| Display mode: none, icon only, time only, both | both |
| Sleep indicator | on |
| Phantom indicator | off |
| Phantom threshold in ticks | 72000 |

## The phantom indicator

It counts the ticks since you last slept or died and saves the count for each world. **It cannot know the
time before the mod was installed**, and it does not count time you play that world without the mod. The
real phantom timer lives on the server.

## Better than the original

- **The phantom indicator works.** Upstream has it disabled in code.
- The count is kept when you leave the world, and dying starts it again.

[`PARITY.md`](./PARITY.md) has the full comparison.

## Install

In the Marrow launcher, or `marrow add guitime`.

## Status

Tested with the Marrow test host and a short fuzz run. Its in-game test, [`tests/e2e/guitime.json`](./tests/e2e/guitime.json), passes in the real Minecraft 26.4.1.

```
marrow test .
```

## License

- Port code: MIT ([`LICENSE`](./LICENSE)).
- Upstream images: CC0-1.0 ([`LICENSE-UPSTREAM`](./LICENSE-UPSTREAM),
  [`THIRD_PARTY_NOTICES.md`](./THIRD_PARTY_NOTICES.md)).
