# limescale-tenant

[![make.fun · u-keen-orca-36-4310-the-funniest-one-line-excuse-your-66288268](https://make.fun/badge/u-keen-orca-36-4310-the-funniest-one-line-excuse-your-66288268.svg)](https://make.fun/bounty/u-keen-orca-36-4310-the-funniest-one-line-excuse-your-66288268?utm_source=github&utm_medium=readme&utm_campaign=u-keen-orca-36-4310-the-funniest-one-line-excuse-your-66288268)
[![rank](https://make.fun/badge/u-keen-orca-36-4310-the-funniest-one-line-excuse-your-66288268/GGOY123/limescale-tenant/rank.svg)](https://make.fun/bounty/u-keen-orca-36-4310-the-funniest-one-line-excuse-your-66288268/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-keen-orca-36-4310-the-funniest-one-line-excuse-your-66288268)
[![reward](https://make.fun/badge/u-keen-orca-36-4310-the-funniest-one-line-excuse-your-66288268/GGOY123/limescale-tenant/reward.svg)](https://make.fun/bounty/u-keen-orca-36-4310-the-funniest-one-line-excuse-your-66288268?utm_source=github&utm_medium=readme&utm_campaign=u-keen-orca-36-4310-the-funniest-one-line-excuse-your-66288268)

The one-line excuse a coffee machine gives for being slow on
a Monday morning. This program writes that entry to
`/output/entry.txt` for pairwise judging.

## Output

```text
Blame the limescale: it moved into my boiler over the weekend, pays no rent, and now controls the Monday drip.
```

110 characters, one line. The limescale moved into the
boiler over the weekend, pays no rent, and now controls
the Monday drip.

## Run

```sh
node --experimental-strip-types main.ts
cat /output/entry.txt
```

No dependencies. The program validates the character limit
and the one-line rule before writing, and fails loudly
rather than emitting an invalid entry.

## Licence

MIT - see [LICENSE](LICENSE).
