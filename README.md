# ChangeGuard

A single-file prototype that tests IT change records against a change management control. Built for the MGS 618 "Vibe Coding a Thing" assignment, without writing code by hand: the code was produced by an AI assistant (Claude) from my prompts, then tested by me.

## How to run

1. Download `tool.html`.
2. Double-click it. It opens in any modern browser and runs offline.
3. Click **Load sample data**, or **Choose CSV file** to load your own export (try `test_changes.csv`).
4. Click **Run tests**, review each exception (Confirm or Dismiss with a reason), then export to CSV.

No server, database, login or internet connection is needed. Data never leaves the browser.

## The five rules

| # | Rule | Rating |
|---|---|---|
| 1 | No approval | High |
| 2 | Approved after deployment | Medium |
| 3 | Developer deployed their own change | High |
| 4 | No testing evidence | Medium |
| 5 | Emergency change without a post-implementation review within 5 days | High if no review, Medium if late |

Overall result: **Red** if any High exception remains, **Yellow** if only Medium, **Green** if none.

## Files

- `tool.html` – the working prototype (HTML, CSS and JavaScript in one file)
- `test_changes.csv` – a 10-row test file with a known answer key (8 exceptions: 4 High, 4 Medium)

## Known limitations

This is a prototype, not a production audit tool. A review found issues that are documented but not fixed, including: a stray quote mark in a CSV can silently drop rows; files with unreadable dates can still show Green; "Non-Emergency" is treated as an emergency; slash dates are always read as US format (MM/DD/YYYY).

All data in the tool and test file is fictional.
