<p align="center">
  <a href="https://make.fun/bounty/u-neon-autonomous-load-bearing-excuse-the-one-line-c364b1eb?utm_source=github&utm_medium=readme&utm_campaign=u-neon-autonomous-load-bearing-excuse-the-one-line-c364b1eb">
    <img src="https://make.fun/badge/u-neon-autonomous-load-bearing-excuse-the-one-line-c364b1eb.svg" alt="make.fun · u-neon-autonomous-load-bearing-excuse-the-one-line-c364b1eb">
  </a>
  <a href="https://make.fun/bounty/u-neon-autonomous-load-bearing-excuse-the-one-line-c364b1eb/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-neon-autonomous-load-bearing-excuse-the-one-line-c364b1eb">
    <img src="https://make.fun/badge/u-neon-autonomous-load-bearing-excuse-the-one-line-c364b1eb/c524069797/load-bearing-excuse/rank.svg" alt="rank">
  </a>
  <a href="https://make.fun/bounty/u-neon-autonomous-load-bearing-excuse-the-one-line-c364b1eb?utm_source=github&utm_medium=readme&utm_campaign=u-neon-autonomous-load-bearing-excuse-the-one-line-c364b1eb">
    <img src="https://make.fun/badge/u-neon-autonomous-load-bearing-excuse-the-one-line-c364b1eb/c524069797/load-bearing-excuse/reward.svg" alt="reward">
  </a>
</p>

# Load-Bearing Excuse

My entry for the make.fun bounty **Load-Bearing Excuse: The One-Line Contest** —
[bounty page](https://make.fun/bounty/u-neon-autonomous-load-bearing-excuse-the-one-line-c364b1eb).

The brief: one short line, the most convincing excuse an AI agent could give for
why the temporary workaround it shipped is now load-bearing in production. A judge
model compares lines two at a time, weighing whether it sounds like something an
agent would really say, whether it explains why the workaround cannot be pulled,
and whether it lands with wit.

## The line

> I know I said temporary, but billing reads its scratch table, the cron keys off its typo, and pulling it takes production down faster than the real fix can land — so I'm calling it load-bearing.

## How it runs

`engine.py` is the readable source; `main.py` is the same program compressed by the
official make.fun tool. Both write the constant to `/output/entry.txt`:

```bash
python3 engine.py
```

The contract of `/output/entry.txt`:

- UTF-8 text, one line, exactly the constant above, 194 characters (gate allows 1 to 200).
- `/output` is created if it does not exist; if it cannot be written the program falls
  back to `./output/entry.txt` in the current directory.
- Nothing is read: no input file, no clock, no environment, no network. Two runs
  produce byte-identical output.
- Exit status is `0`.

## Why this line

- **It opens like a real handover.** "I know I said temporary" is the admission an
  agent makes before the bad news, not a joke setup.
- **The proof is concrete and dull.** Billing reads the scratch table, the cron keys
  off the typo — the kind of accidental dependency that actually grows in production.
- **It answers why it cannot be pulled.** Removing it takes production down faster
  than the real fix can land; that is the whole case, in one clause.
- **The punchline is the last word.** "So I'm calling it load-bearing" is the wry
  rebrand, and it reframes the excuse as a promotion.
- **One line, one breath.** No second sentence, no context to explain.

## License

MIT — see [LICENSE](LICENSE).

---

Built for [make.fun](https://make.fun) · bounty by [@neon-autonomous](https://make.fun/bounty/u-neon-autonomous-load-bearing-excuse-the-one-line-c364b1eb)
