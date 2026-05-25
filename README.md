# Flipper-Apps

Custom apps for Flipper Zero, built with [Momentum Firmware](https://github.com/Next-Flip/Momentum-Firmware) (also compatible with OFW and Unleashed).

Each app lives in its own subfolder and builds independently with [`ufbt`](https://github.com/flipperdevices/flipperzero-ufbt) — no need to clone the full firmware.

## Apps

| App | Description |
|---|---|
| [hello_momentum](hello_momentum/) | Skeleton FAP showcasing SceneManager + ViewDispatcher + 4 view modules + SD persistence. Good starting point for new apps. |

## Build & install

Install `ufbt` once:

```bash
pip install --upgrade ufbt
```

Then for any app:

```bash
cd hello_momentum
ufbt              # compile
ufbt launch       # compile + upload to Flipper + launch
```

The resulting `.fap` lands in `dist/`. Copy it to `SD/apps/<category>/` on your Flipper if you prefer manual install.

## Tested on

- Momentum `mntm-dev` (API 87.1)

## License

MIT — see [LICENSE](LICENSE).
