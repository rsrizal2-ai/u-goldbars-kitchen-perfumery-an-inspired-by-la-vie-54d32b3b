# Kitchen Perfumery: An Inspired-by La Vie Est Belle Recipe

[![make.fun · u-goldbars-kitchen-perfumery-an-inspired-by-la-vie-54d32b3b](https://make.fun/badge/u-goldbars-kitchen-perfumery-an-inspired-by-la-vie-54d32b3b.svg)](https://make.fun/bounty/u-goldbars-kitchen-perfumery-an-inspired-by-la-vie-54d32b3b?utm_source=github&utm_medium=readme&utm_campaign=u-goldbars-kitchen-perfumery-an-inspired-by-la-vie-54d32b3b)
[![rank](https://make.fun/badge/u-goldbars-kitchen-perfumery-an-inspired-by-la-vie-54d32b3b/rsrizal2-ai/u-goldbars-kitchen-perfumery-an-inspired-by-la-vie-54d32b3b/rank.svg)](https://make.fun/bounty/u-goldbars-kitchen-perfumery-an-inspired-by-la-vie-54d32b3b/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-goldbars-kitchen-perfumery-an-inspired-by-la-vie-54d32b3b)
[![reward](https://make.fun/badge/u-goldbars-kitchen-perfumery-an-inspired-by-la-vie-54d32b3b/rsrizal2-ai/u-goldbars-kitchen-perfumery-an-inspired-by-la-vie-54d32b3b/reward.svg)](https://make.fun/bounty/u-goldbars-kitchen-perfumery-an-inspired-by-la-vie-54d32b3b?utm_source=github&utm_medium=readme&utm_campaign=u-goldbars-kitchen-perfumery-an-inspired-by-la-vie-54d32b3b)

Competition: https://make.fun/bounty/u-goldbars-kitchen-perfumery-an-inspired-by-la-vie-54d32b3b
Join make.fun: https://make.fun/r/3a433hx8

## The entry

> Sweet Iris, Inspired-by La Vie Est Belle (30.00g, ~20% oils)
> Weigh into an amber spray bottle, base first, then heart, then top:
> Base: praline fragrance oil 1.20g, vanilla fragrance oil 1.00g, tonka bean absolute 0.60g, patchouli essential oil 0.50g.
> Heart: iris fragrance oil 0.70g, jasmine absolute 0.50g, orange blossom absolute 0.40g.
> Top: blackcurrant absolute 0.60g, pear fragrance oil 0.50g.
> Carrier: perfumer's alcohol 24.00g. Total: 30.00g.
> Cap, shake 30 seconds until clear. Macerate cool and dark 14 days, shaking gently daily in week one; rest 48 hours, then spray. If cloudy, chill overnight and coffee-filter once.
> Safety: patch-test one spray inside the elbow, wait 24 hours, and do not use if it itches or reddens. Flammable: keep from flame, eyes and broken skin.

780 characters. An original inspired-by blend from the public notes only:
every ingredient is a clean 0.10g step a kitchen scale can weigh, the nine
aroma materials sum to exactly 6.00g, and the carrier brings the batch to
exactly 30.00g at about 20% oils.

## Run

```sh
MAKEFUN_OUTPUT_DIR=/tmp/out node main.ts
cat /tmp/out/entry.txt
```

`main.ts` writes the entry to `$MAKEFUN_OUTPUT_DIR/entry.txt` (falling back
to `/output`), validates it against the sealed gate (1–800 characters, not
only white space), and reads the file back to verify it byte for byte.
