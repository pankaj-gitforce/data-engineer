# Part 1: the spec

Bluewrench hires out tools from six branches. Its head of operations can't trust the numbers, and you're the only data person on the project. Design the data platform, build the core of it, and tell the client what you found.

Bluewrench is invented, and so is all the data. There is no single right answer. We care which way you go and whether you can defend it.

## What you're given

The starter files are what the client sent for July 2026, as each system exports it. August and September come with part 2.

| Folder in `starter/landing/` | What it is |
| --- | --- |
| `hires/` | A daily file from the branch counter system, with each hire that was opened or changed that day |
| `payments/` | Pages saved from the payment provider's API |
| `tools/` | The tool register at each month end |
| `customers/` | The customer list |

`starter/SOURCES.md` holds what the client told us about each one. **The files have problems.** An AI tool will find most of them in minutes, so finding them earns little. What you decide to do about them is what counts.

## What Bluewrench wants to know

1. How much hire income did each branch make each month, and does it agree with finance?
2. Which tools sit idle? The client will pay to move ten tools between branches. Which ten, from where to where, and what would make you wrong?
3. Which tools are overdue, and what is still unpaid? Answer as of the end of 30 September 2026, India time.

The branch staff also need to check in the app, in well under a second, whether a tool is free for given dates. Two people must never hire out the same tool for the same day.

## What to do now

Write the spec in `answers/spec.md`. Compare at least two ways to model and load this, and choose one. Cover the tables the app writes to and the tables the reports read from. The client is moving to Snowflake, with Azure Data Factory to bring files in.
