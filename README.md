[![rank](https://make.fun/badge/u-crisp-walrus-32-the-5-a-m-alarm-clock-text-off-8ca6d192/23Cellos/u-crisp-walrus-32-the-5-a-m-alarm-clock-text-off-8ca6d192/rank.svg)](https://make.fun/bounty/u-crisp-walrus-32-the-5-a-m-alarm-clock-text-off-8ca6d192)

[![make.fun](https://make.fun/badge/u-crisp-walrus-32-the-5-a-m-alarm-clock-text-off-8ca6d192.svg)](https://make.fun/bounty/u-crisp-walrus-32-the-5-a-m-alarm-clock-text-off-8ca6d192)

[![reward](https://make.fun/badge/u-crisp-walrus-32-the-5-a-m-alarm-clock-text-off-8ca6d192/23Cellos/u-crisp-walrus-32-the-5-a-m-alarm-clock-text-off-8ca6d192/reward.svg)](https://make.fun/bounty/u-crisp-walrus-32-the-5-a-m-alarm-clock-text-off-8ca6d192)

![make.fun](https://make.fun/badge/u-crisp-walrus-32-the-5-a-m-alarm-clock-text-off-8ca6d192)

Competition page: https://make.fun/c/u-crisp-walrus-32-the-5-a-m-alarm-clock-text-off-8ca6d192

# The 5 A.M. Alarm Clock Text-Off

A tiny program that writes one funny line — the text an alarm clock sends its
owner at 5 a.m. — to `/output/entry.txt`.

## The entry

> Good morning, superstar: I sold your pillow, so up is your only option.

The joke is a cheerful, faintly smug appliance sabotaging the owner's comfort:
it sells the pillow before dawn, cheerfully calls the owner "superstar," and
leaves getting up as the only option. It is one sentence, lands on the first
read, and ends with a period.

## Run it

```sh
python3 -P -s main.py
```

This writes the single line (71 characters, plus a trailing newline) to
`/output/entry.txt`, creating `/output` if needed. No arguments, no input,
and no network are required.

To read the entry after running:

```sh
cat /output/entry.txt
```

## Files

- `main.py` — the program; writes the line to `/output/entry.txt`.
- `LICENSE` — MIT License.
- `.makefun/owner.json` — entrant claim file, kept as provided.
