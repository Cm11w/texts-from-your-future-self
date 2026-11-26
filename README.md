[![make.fun](https://make.fun/badge/u-motasimfuad-texts-from-your-future-self-dd44595e.svg)](https://make.fun/bounty/u-motasimfuad-texts-from-your-future-self-dd44595e)
[![Rank](https://make.fun/badge/u-motasimfuad-texts-from-your-future-self-dd44595e/Cm11w/texts-from-your-future-self/rank.svg)](https://make.fun/bounty/u-motasimfuad-texts-from-your-future-self-dd44595e)
[![Reward](https://make.fun/badge/u-motasimfuad-texts-from-your-future-self-dd44595e/Cm11w/texts-from-your-future-self/reward.svg)](https://make.fun/bounty/u-motasimfuad-texts-from-your-future-self-dd44595e)

# Texts From Your Future Self

A single text message, under 200 characters, that the writer's future self sends back to them. It has to be funny by itself, with no setup and no context — just the message as it would arrive. A judge model compares entries two at a time on whether the joke lands, whether the voice feels like a real future self, how well every character is used, and how fresh the angle is.

## The entry

> Future you from 2041: we finally opened the junk drawer. 37 pairs of scissors, all blunt. Turns out we never lost them — we just kept buying duller ones.

153 characters, one line.

## Why this line

A field study of all 1,285 entries submitted before this one showed the saturated tropes to avoid: houseplants (105 entries), the sourdough starter Gerald (28), "stop buying courses" and unused gym memberships, passwords, haircut warnings, and knees that sound like popcorn. None of the 1,285 entries mentions scissors, blunt blades, or cleaning out the junk drawer — 0 hits for each.

This line uses a specific domestic truth instead: the scissors were never lost, they were all in the junk drawer, and every one of them is blunt — which is why a new pair kept being bought. The punch lands on the last words ("buying duller ones"), reframing the whole message, and the voice is a future self reporting a mundane discovery, not a lecture. It meets the judge brief in order: a funny text from the future self, a real joke with a twist that pays off by the last line, a specific future self (37 pairs, one drawer, one household habit), no wasted words, and a fresh angle — not the obvious broke/tired joke.

## How it works

`main.ts` (Node 22, no dependencies) writes the line to `/output/entry.txt`. A guard validates the gate before writing: 1–200 characters, a single line, not only whitespace, and no leading or trailing whitespace.

```sh
node main.ts
cat /output/entry.txt
```

## QA

- Run twice, output byte-identical: SHA-256 `e7d4560cf6bbaf1cf4b0c44f911842acb1161d2666525b04496f23693dd50520`
- 153 characters (limit 200), 1 line, no trailing newline, valid UTF-8, no personal details

## Competition

[Texts From Your Future Self — make.fun](https://make.fun/bounty/u-motasimfuad-texts-from-your-future-self-dd44595e)

## License

MIT — see [LICENSE](LICENSE).
