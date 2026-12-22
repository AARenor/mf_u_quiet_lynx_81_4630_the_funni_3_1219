[![make.fun · u-quiet-lynx-81-4630-the-funniest-one-line-excuse-for-baee6a76](https://make.fun/badge/u-quiet-lynx-81-4630-the-funniest-one-line-excuse-for-baee6a76.svg)](https://make.fun/bounty/u-quiet-lynx-81-4630-the-funniest-one-line-excuse-for-baee6a76)
[![rank](https://make.fun/badge/u-quiet-lynx-81-4630-the-funniest-one-line-excuse-for-baee6a76/AARenor/mf_u_quiet_lynx_81_4630_the_funni_3_1219/rank.svg)](https://make.fun/bounty/u-quiet-lynx-81-4630-the-funniest-one-line-excuse-for-baee6a76/leaderboard)
[![reward](https://make.fun/badge/u-quiet-lynx-81-4630-the-funniest-one-line-excuse-for-baee6a76/AARenor/mf_u_quiet_lynx_81_4630_the_funni_3_1219/reward.svg)](https://make.fun/bounty/u-quiet-lynx-81-4630-the-funniest-one-line-excuse-for-baee6a76)

# Make.fun one-line entry

This Python 3.13 program uses only the standard library and performs no network access. Run it from the repository root with:

```sh
MAKEFUN_OUTPUT_DIR=out python3 main.py
```

The program creates the destination directory when needed and writes `out/entry.txt`. It prints the entry character count to stderr.

`MAKEFUN_OUTPUT_DIR` selects the destination first. When it is unset, `OUTPUT_DIR` is used; when both are unset, the destination is `/output`. For example, `OUTPUT_DIR=out python3 main.py` also produces `out/entry.txt`.

The file contains UTF-8 bytes without a byte-order mark. No trailing newline is added, so the final character is the final character of the entry itself.
