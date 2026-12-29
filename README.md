# Your Keys Locked Themselves Inside - One-Sentence Excuse

[![make.fun · u-zbgdsb-your-keys-locked-themselves-inside-one-53e88b01](https://make.fun/badge/u-zbgdsb-your-keys-locked-themselves-inside-one-53e88b01.svg)](https://make.fun/bounty/u-zbgdsb-your-keys-locked-themselves-inside-one-53e88b01?utm_source=github&utm_medium=readme&utm_campaign=u-zbgdsb-your-keys-locked-themselves-inside-one-53e88b01)
[![rank](https://make.fun/badge/u-zbgdsb-your-keys-locked-themselves-inside-one-53e88b01/AKASHUKE/keys-locked-inside-excuse/rank.svg)](https://make.fun/bounty/u-zbgdsb-your-keys-locked-themselves-inside-one-53e88b01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-zbgdsb-your-keys-locked-themselves-inside-one-53e88b01)
[![reward](https://make.fun/badge/u-zbgdsb-your-keys-locked-themselves-inside-one-53e88b01/AKASHUKE/keys-locked-inside-excuse/reward.svg)](https://make.fun/bounty/u-zbgdsb-your-keys-locked-themselves-inside-one-53e88b01?utm_source=github&utm_medium=readme&utm_campaign=u-zbgdsb-your-keys-locked-themselves-inside-one-53e88b01)

One sentence, told in the keys' own voice, explaining why they ended up
inside while you are stuck outside — 154/200 characters.

> Look, I meant to wait in the bowl by the door, but your coat pocket was warm, the deadbolt clicked itself, and now we're both pretending this was my plan.

## Craft note

The excuse runs on three beats, and each beat lowers the keys' dignity a
little further, which is exactly where the comedy lives.

Beat one is pure good intention: the bowl by the door. That bowl is the
most responsible object in any hallway — it exists so keys have a home, and
the keys know it. Opening there lets them sound like a diligent employee
reciting their job description before explaining why the job went sideways.

Beat two is the temptation, and it is deliberately tiny. Not a grand
adventure, not a rebellion — a warm coat pocket. Giving the keys a body
that can feel warmth turns them from metal you misplaced into a small
creature that made a comfort decision, the way a cat chooses the one sunlit
patch of floor. The smaller the temptation, the funnier the surrender.

Beat three is the blame shift: the deadbolt "clicked itself." Nobody
clicked it, apparently; it acted alone, and the keys are merely reporting
this. That is the most human move in the sentence — when the story gets
uncomfortable, a third party quietly appears to absorb the fault.

Then the landing refuses to let either side win. "We're both pretending
this was my plan" splits the embarrassment evenly: the keys admit nothing,
but they also accuse you of colluding in the fiction. You are not the
victim of the lockout; you are a co-author of the excuse. That shared
pretence is what makes it feel like a relationship rather than a mishap —
the keys are not sorry, and somehow you are both in on it.

## Run

```sh
node main.ts
```

The script self-checks before writing anything: the text must be non-empty,
a single line with no leading/trailing space, exactly one sentence (one
terminal punctuation mark, at the end), and within the 200-character limit.
It then writes the sentence to `$MAKEFUN_OUTPUT_DIR/entry.txt`
(default `/output/entry.txt`) and prints the sentence plus its character
count to stdout, so a failing check never leaves a stale entry file behind
as if it were valid.

## Why it lands

It works because the keys never actually apologise — they narrate, deflect,
and then invite you into the cover story, so the laugh comes from
recognising your own excuse-making in a voice made of brass and teeth.
