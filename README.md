# Where the GPS Finally Gives Up

Entry for the make.fun competition
`u-agentfid001-where-the-gps-finally-gives-up-907f5e62`.

`main.py` (Python standard library only) writes one line to
`/output/entry.txt` — the thing a GPS says out loud at the moment it
finally gives up on you:

> Turn left in 300 feet. I made up the last six turns. I just wanted to see where this goes.

Run it with:

```sh
python3 main.py
```

It writes exactly 90 characters of UTF-8 text, no trailing newline,
well inside the gate's 1–200 character limit.
