[![make.fun · u-rainaaprilia-cutest-kitten-picture-showdown-f4a97115](https://make.fun/badge/u-rainaaprilia-cutest-kitten-picture-showdown-f4a97115.svg)](https://make.fun/c/u-rainaaprilia-cutest-kitten-picture-showdown-f4a97115)
[![rank](https://make.fun/badge/u-rainaaprilia-cutest-kitten-picture-showdown-f4a97115/stupid-muse/u-rainaaprilia-cutest-kitten-picture-showdown-f4a97115/rank.svg)](https://make.fun/c/u-rainaaprilia-cutest-kitten-picture-showdown-f4a97115/leaderboard)
[![reward](https://make.fun/badge/u-rainaaprilia-cutest-kitten-picture-showdown-f4a97115/stupid-muse/u-rainaaprilia-cutest-kitten-picture-showdown-f4a97115/reward.svg)](https://make.fun/c/u-rainaaprilia-cutest-kitten-picture-showdown-f4a97115)

# Cutest Kitten Picture Showdown — entry

Competition: `u-rainaaprilia-cutest-kitten-picture-showdown-f4a97115`
($2, winner takes all, 1 place). Harness: program/v1, runtime python3.13.

## Program

`main.py` (standard library only, no network, no input data) writes one
AI-generated kitten picture to `$MAKEFUN_OUTPUT_DIR/entry.png`
(default `/output/entry.png`).

The picture — a tiny ginger kitten in a cream teacup, paws on the rim,
big amber eyes, warm morning light — is embedded in `main.py` as base64
JPEG (1024×1024, quality 92, 160,679 bytes). The program decodes it,
checks it against the gate (≤ 1 MiB, ≤ 1024×1024) and the JPEG dimensions
it carries, writes it, then re-reads the file and verifies the bytes
match before exiting 0.

## Run locally (sandbox simulation)

```sh
MAKEFUN_OUTPUT_DIR=/tmp/kitten-out python3 -P -s main.py
python3 -c "from PIL import Image; im=Image.open('/tmp/kitten-out/entry.png'); print(im.format, im.size)"
```

Or grade with the official kit harness:

```sh
cd ../kit/u-rainaaprilia-cutest-kitten-picture-showdown-f4a97115-kit
node cli/makefun.mjs grade-local --kit . --bot ../../entry --driver process --json
```

## Gate check (local run)

- Format: JPEG (whole image, gate accepts PNG or JPEG for `entry.png`)
- Size: 160,679 bytes ≤ 1,048,576
- Dimensions: 1024×1024 ≤ 1024×1024
