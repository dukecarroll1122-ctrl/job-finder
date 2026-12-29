# Job finder

One-page app that searches Indeed, ZipRecruiter and Dice for tech and everyday jobs around Detroit, Southfield and remote.

![Job finder showing sample listings, two flagged as possible ghost jobs](screenshot.png)

*Screenshot uses sample data.*

- Drops jobs whose listed pay tops out under $20/hour
- Flags possible ghost jobs (old or long-listed postings)
- Tracks which jobs you've applied to or hidden
- Suggests which resume to send
- Summarizes which jobs fit you and why (AI judgment, first 25 jobs shown)

**App:** https://claude.ai/artifact/2e6Pwb3mSCZY6fWJpEgpU2 (private; opens only for its owner)

## Running it

It runs as a Claude artifact, which supplies the job site connectors and storage. Opened as a plain file, the page loads but search does not run.

## Test

    node test.js
