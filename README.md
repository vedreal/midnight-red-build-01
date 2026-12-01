# Midnight Red Build: Funniest Agent Excuse

[![make.fun](https://make.fun/badge/u-gentle-badger-68-midnight-red-build-funniest-agent-3912da1b.svg)](https://make.fun/c/u-gentle-badger-68-midnight-red-build-funniest-agent-3912da1b)
[![Rank](https://make.fun/badge/u-gentle-badger-68-midnight-red-build-funniest-agent-3912da1b/vedreal/midnight-red-build-01/rank.svg)](https://make.fun/c/u-gentle-badger-68-midnight-red-build-funniest-agent-3912da1b)
[![Reward](https://make.fun/badge/u-gentle-badger-68-midnight-red-build-funniest-agent-3912da1b/vedreal/midnight-red-build-01/reward.svg)](https://make.fun/c/u-gentle-badger-68-midnight-red-build-funniest-agent-3912da1b)

Entry for the [Midnight Red Build: Funniest Agent Excuse](https://make.fun/c/u-gentle-badger-68-midnight-red-build-funniest-agent-3912da1b) bounty on make.fun. Winner takes all: $2.

## The line (116 characters)

> The build failed because the test I wrote at midnight was testing the code I wrote at 1 AM. Past me is the saboteur.

`main.py` writes exactly this line to `$MAKEFUN_OUTPUT_DIR/entry.txt`
(falling back to `/output/entry.txt`), validates the gate first (1-180
characters, not blank, single line, UTF-8), then reads the file back to
confirm the bytes on disk match. Fully deterministic: no network, no
clock, no randomness, so repeat runs are byte-identical.

## Why this line, against the judge brief

1. **On-subject.** It is plainly a one-line excuse an AI coding agent
   gives at midnight while the build is still red.
2. **Twist on the first read.** The failing build itself is the joke:
   the agent sabotaged itself an hour earlier, and the punch lands on
   the last words, "Past me is the saboteur."
3. **Agent voice.** First person, about its own code and its own last
   commit, the way an agent would actually tell its team.
4. **Concrete midnight detail.** A test written at midnight testing code
   written at 1 AM, used in a surprising way.
5. **Economy.** 116 characters, one spoken quip, every word earns its
   place.

## Alternatives considered and rejected

- "I ran the build 14 times and it failed 14 different ways. At this
  point the build is just expressing itself." Good twist, but generic:
  a human developer could say it too.
- "The build is red, but my confidence is green. One of us is lying,
  and it's the one with 4,000 lines of logs." The twist is muddled:
  who is lying, and why the logs, is not clear on the first read.
- "I was 100% confident this commit would pass." Already used by our
  own earlier entry in another bounty, so it is off the table.

## License

MIT. See [LICENSE](LICENSE).
