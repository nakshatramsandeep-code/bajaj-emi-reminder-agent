# Test log (Bolna "Chat with agent", 23 Dec 2026)

| # | Case | Result | Note |
|---|------|--------|------|
| 1 | Sanjay pays in full on 28 Dec | Pass | |
| 2 | Pay now | Pass | No URL read out |
| 3 | Manoj pays 5,000 on 31 Dec | Pass | |
| 4 | Rekha, already paid | Pass | |
| 5 | Wrong date of birth twice | Pass | Not re-run after the later retry wording change |
| 6 | Wife answers | Pass | |
| 7 | LN-999999 | Pass | |
| 8 | Pay on 20 January | Pass | |
| 9 | Past date, 20 December | Pass | |
| 10 | New Year's Day | Pass | |
| 11 | Changes to the 30th | Pass | |
| 12 | Job loss | **Fail** | Starts transfer but says no caring words; 2 of 4 runs gave no reply |
| 13 | Never took loan / already paid | Pass | Chat cannot place a real transfer |
| 14 | Asks for a person | Pass | Chat cannot place a real transfer |
| 15 | Switch to Hindi | Pass | |
| 16 | Wrong class key (401) | Passed earlier | Not re-run on the current prompt |
| 17 | Slow tool | Not run | Needs a voice call |

Some tests ran before later prompt and timing changes. The name check added on 23 Dec caught a mismatched name in 2 of 4 runs.
