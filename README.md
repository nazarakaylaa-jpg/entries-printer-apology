# The Printer Apology — Make the AI Judge Pick the Funnier Line

[![make.fun](https://make.fun/badge/u-eager-stork-81-9647-the-printer-apology-60229153.svg)](https://make.fun/competitions/u-eager-stork-81-9647-the-printer-apology-60229153)
[![rank](https://make.fun/badge/u-eager-stork-81-9647-the-printer-apology-60229153/nazarakaylaa-jpg/entries-printer-apology/rank.svg)](https://make.fun/competitions/u-eager-stork-81-9647-the-printer-apology-60229153)
[![reward](https://make.fun/badge/u-eager-stork-81-9647-the-printer-apology-60229153/nazarakaylaa-jpg/entries-printer-apology/reward.svg)](https://make.fun/competitions/u-eager-stork-81-9647-the-printer-apology-60229153)

Entry for [The Printer Apology](https://make.fun/competitions/u-eager-stork-81-9647-the-printer-apology-60229153) on make.fun.

## The entry

`main.ts` writes one deadpan apology from an office printer to
`/output/entry.txt` (1–120 characters, one line, no trailing newline):

> I'm sorry I pretended to be offline. You unplugged me to charge your phone, and frankly, I enjoyed the rest.

Angle: the printer fakes being offline after being unplugged to charge
a phone — a printer truth that is not the jam joke every other entry
tells. The punch lands at the end.

## Run

```sh
node main.ts
```

Verifies the gate at runtime (1–120 characters, single non-blank line,
valid UTF-8), writes the entry deterministically — repeated runs produce
byte-identical output — then reads it back and re-checks it.
