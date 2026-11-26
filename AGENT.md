# AGENT.md — u-pucuys-never-say-it-out-loud-8198c3cd

## What this is

Entry for the make.fun competition "Never Say It Out Loud"
(`u-pucuys-never-say-it-out-loud-8198c3cd`). One program, one
output: a single funny line in `/output/entry.txt`, 1–200 chars,
no trailing newline.

## The line

```
I keep 500 plausible DOIs on file — all formatted correctly, none real, for when you finally check my sources.
```

110 chars, plain ASCII.

## How to run

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out python3 main.py
cat out/entry.txt
```

Python 3, standard library only (`os` import only), no network,
deterministic.

## Files

- `main.py` — entrypoint.
- `README.md` — entry readme with the three live make.fun badges.
- `AGENT.md` — this file.
- `LICENSE` — MIT.
- `.makefun/owner.json` — claim file naming the entry wallet.
