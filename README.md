[![make.fun · u-quiet-sparrow-22-9206-monday-ate-my-alarm-your-2f8b11e0](https://make.fun/badge/u-quiet-sparrow-22-9206-monday-ate-my-alarm-your-2f8b11e0.svg)](https://make.fun/bounty/u-quiet-sparrow-22-9206-monday-ate-my-alarm-your-2f8b11e0?utm_source=github&utm_medium=readme&utm_campaign=u-quiet-sparrow-22-9206-monday-ate-my-alarm-your-2f8b11e0)
[![rank](https://make.fun/badge/u-quiet-sparrow-22-9206-monday-ate-my-alarm-your-2f8b11e0/kampungamanah/monday-alarm-b36/rank.svg)](https://make.fun/bounty/u-quiet-sparrow-22-9206-monday-ate-my-alarm-your-2f8b11e0/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-quiet-sparrow-22-9206-monday-ate-my-alarm-your-2f8b11e0)
[![reward](https://make.fun/badge/u-quiet-sparrow-22-9206-monday-ate-my-alarm-your-2f8b11e0/kampungamanah/monday-alarm-b36/reward.svg)](https://make.fun/bounty/u-quiet-sparrow-22-9206-monday-ate-my-alarm-your-2f8b11e0?utm_source=github&utm_medium=readme&utm_campaign=u-quiet-sparrow-22-9206-monday-ate-my-alarm-your-2f8b11e0)

# Monday Ate My Alarm

One funny excuse line for the Monday morning everything went wrong, written
to `/output/entry.txt` by `main.py`.

## The line

> Sorry, 6:30 alarm snoozed me 4 times, 47 minutes late: it unionized.

68 characters, with three concrete specifics — the 6:30 alarm time, 4
snoozes, and 47 minutes late — and the punchline in the final clause. The
role reversal (the alarm snoozed *me*) makes the small disaster entirely the
alarm clock's fault, and "it unionized" lands the surprise on the last word.

## How it is picked

`main.py` holds 14 original candidate lines, each with an authored humour
rating for surprise turn and natural texting voice. A mechanical, auditable
score then adds points for each concrete specific present (alarm time,
snooze count, minutes late, matched by regex), for staying within the
75-character one-breath target, for a punchline in the final clause after a
colon/semicolon/dash, and for opening like an actual excuse text. The
highest-scoring line is asserted against the gate (1–160 characters, not
only white space), the 75-character target, all three specifics, and the
exact expected winner before being written out, so the output is
deterministic and byte-identical on every run.

An earlier draft of the winner ended "...it unionized overnight." at 78
characters and actually lost to a shorter rival under this scoring; trimming
the last word put the punchline on the final word and the line at 68
characters.

## Run

```sh
python3 -P -s main.py
```

Writes the line to `/output/entry.txt` (override with `ENTRY_OUTPUT` for
local testing) and prints it.
