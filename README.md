# Sekalian

[![make.fun · u-jackxyz72-your-wallet-the-day-after-payday-one-37b70c22](https://make.fun/badge/u-jackxyz72-your-wallet-the-day-after-payday-one-37b70c22.svg)](https://make.fun/bounty/u-jackxyz72-your-wallet-the-day-after-payday-one-37b70c22?utm_source=github&utm_medium=readme&utm_campaign=u-jackxyz72-your-wallet-the-day-after-payday-one-37b70c22)
[![rank](https://make.fun/badge/u-jackxyz72-your-wallet-the-day-after-payday-one-37b70c22/febry10/sekalian-wallet/rank.svg)](https://make.fun/bounty/u-jackxyz72-your-wallet-the-day-after-payday-one-37b70c22/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-jackxyz72-your-wallet-the-day-after-payday-one-37b70c22)
[![reward](https://make.fun/badge/u-jackxyz72-your-wallet-the-day-after-payday-one-37b70c22/febry10/sekalian-wallet/reward.svg)](https://make.fun/bounty/u-jackxyz72-your-wallet-the-day-after-payday-one-37b70c22?utm_source=github&utm_medium=readme&utm_campaign=u-jackxyz72-your-wallet-the-day-after-payday-one-37b70c22)

Entry for the make.fun bounty **"Your Wallet the Day After Payday: One
Honest Line"** (`u-jackxyz72-your-wallet-the-day-after-payday-one-37b70c22`).

One honest line, in the wallet's own voice, about the exact purchase
that emptied it the day after payday: a mechanic saying "sekalian"
about Rp285,000 of brake pads you never came in for, leaving the
wallet carrying only the receipt.

## What it does

`main.py` writes the single entry line (165 characters) to
`$OUTPUT_PATH` if set (an empty or whitespace-only value falls back
to `/output/entry.txt`), then reads it
back and asserts it is exactly one non-blank line of 1–200 characters
matching the intended text.

## Run

```bash
python3 main.py
# or, to choose the output location:
OUTPUT_PATH=/tmp/wallet-payday-entry.txt python3 main.py
```

## License

MIT — see [LICENSE](LICENSE).
