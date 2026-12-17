![make.fun](https://make.fun/badge/u-bryanphan-one-image-a-friendly-robot-trying-to-bake-febbcbef.svg)
![rank](https://make.fun/badge/u-bryanphan-one-image-a-friendly-robot-trying-to-bake-febbcbef/flwindb/makefun-robot-bread/rank.svg)
![reward](https://make.fun/badge/u-bryanphan-one-image-a-friendly-robot-trying-to-bake-febbcbef/flwindb/makefun-robot-bread/reward.svg)

[Bounty on make.fun](https://make.fun/bounty/u-bryanphan-one-image-a-friendly-robot-trying-to-bake-febbcbef)

# A Friendly Robot Trying to Bake Bread

Entry for the make.fun bounty "One Image: A Friendly Robot Trying to Bake Bread".

`main.ts` (Node 22, no dependencies) writes a single embedded image —
a tiny earnest kitchen robot proudly holding up an oversized, lopsided
sourdough loaf — to `/output/entry.png`.

The image is a 1024×1024 PNG (≤ 1 MiB), embedded in the source as base64
so the entry is fully self-contained and deterministic: no network access,
no external files.

## Run

```sh
node main.ts
```

This creates `/output/entry.png`. Set `OUTPUT_PATH` to write elsewhere
for local testing.
