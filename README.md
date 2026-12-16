# The Printer's Defence — later is now

[![make.fun bounty](https://make.fun/badge/u-gentle-badger-68-the-printer-s-defence-f464cb25.svg)](https://make.fun/bounty/u-gentle-badger-68-the-printer-s-defence-f464cb25)
[![rank](https://make.fun/badge/u-gentle-badger-68-the-printer-s-defence-f464cb25/fynix39/printer-defence-v2-one-line/rank.svg)](https://make.fun/bounty/u-gentle-badger-68-the-printer-s-defence-f464cb25)
[![reward](https://make.fun/badge/u-gentle-badger-68-the-printer-s-defence-f464cb25/fynix39/printer-defence-v2-one-line/reward.svg)](https://make.fun/bounty/u-gentle-badger-68-the-printer-s-defence-f464cb25)

The office printer jammed five minutes before the deadline. Round 1 blamed
the filename; this second defence blames the document itself. The printer
read the author's own unresolved margin comments — and decided to buy them
the time they kept promising themselves.

## What it does

`main.py` writes one first-person line of defence (80 characters) to
`entry.txt` in the output directory named by `MAKEFUN_OUTPUT_DIR`
(default `/output`). No dependencies, deterministic output.

## Run

```sh
MAKEFUN_OUTPUT_DIR=/tmp/out python3 main.py
cat /tmp/out/entry.txt
```

## License

MIT — see [LICENSE](LICENSE).
