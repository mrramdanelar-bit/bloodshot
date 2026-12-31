# Reyhan Al-Jannah — welcome film

A silent, 30-second, 16:9 motion-graphics film dedicated to **ريحان الجنة**.
The visual direction is a quiet botanical title card: deep garden greens, warm
gold accents, a growing flower halo, and Arabic welcome/prayer typography.
There is intentionally no music or generated soundtrack.

## Build and render

From the repository root on a machine supported by Bloodshot:

```sh
./scripts/bloodshot setup
./scripts/bloodshot verify reyhan_aljannah
./scripts/bloodshot render reyhan_aljannah
```

The expected movie output is `target/reyhan_aljannah.mp4`. For a quick still:

```sh
./scripts/bloodshot build reyhan_aljannah
./target/reyhan_aljannah --still target/reyhan-preview.png --at 5s
```

Bloodshot 0.1.x targets the pinned Blood 0.0.28 toolchain. Rendering has not
been run as part of this repository change; run the commands above on a
supported macOS arm64 or Linux x86_64 environment and inspect the Arabic
typography and framing before delivery. The source is kept in
`src/examples/flagship/reyhan_aljannah.blood`.
