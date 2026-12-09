# BUILD NOTES — One Instant Noodle Pack, One Genius Upgrade

## Competition
- Slug: u-bryanphan-one-instant-noodle-pack-one-genius-upgrade-cc669993 — "One Instant Noodle Pack, One Genius Upgrade"
- Prize pool: $2.00 USDC (top 3 share $1.00 / $0.60 / $0.40)
- Entry fee: none (entry_fee is null)
- Entries close: 2026-12-10 08:05 Beijing time
- Account: @rapid-condor-55-6261; payout wallet: BbQbnXA5kRimXdJEmwVPLQzE6fkuajitMrQDbMnd6sL2

## What was built
- `main.py` (Python 3.13, standard library only, no network) writes the line below to `/output/entry.txt` (locally to `$MAKEFUN_OUTPUT_DIR/entry.txt`). Before writing anything it runs the competition gate: the text must be valid UTF-8, non-blank, and at most 180 characters; a violation exits 1 with a clear message instead of leaving a bad file behind.
- Entry text (168 characters, limit 180):
  > Crack an egg into the last minute of the boil, swirl in butter and a spoon of miso, then finish with chilli oil and spring onions — the packet becomes a ramen-bar bowl.
- The submission flow refactored `main.py` into two helpers: `gate_error` checks the text against the gate and returns an error message or None, and `write_entry` writes the file with pathlib (atomic replace via a temp file, mode 0644) and reads it back to verify the contents match.
- LICENSE is MIT (SPDX header); `.makefun/owner.json` names the payout wallet above.
- README.md follows the requirements' readme_template (make.fun badges, referral code e1ep60xs).

## Local verification
- Ran locally with a temp directory standing in for /output: exit 0, output file contents match the text in the program exactly, 168 characters, mode 0644.
- After the refactor, re-ran and diffed the output against the pre-refactor output: byte-identical.

## Still to do (after the boss confirms)
- Push the GitHub repository, bundle the transcripts, run the kit check, submit the entry.
- No prize claimed; results are reported only, claiming waits for the boss.
