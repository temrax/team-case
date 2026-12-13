# Checking a personal review

For the personal delivery in the [team case](../delivery/github-team.md), read
the pull request number, author login and current head from GitHub immediately
before checking the review. Repeat these checks for the new head after each push.

Read the verdict by its digest. Match the repository, pull request number and head
to GitHub, then compare `team.account` with the full author login.

Check that the review command reported success for the report and that the stored
report names the same head and verdict digest. In team mode,
[`reportReview`](../../packages/core/src/vcs.ts) checks the acting login against
`team.account` again before writing the report. The report text alone does not
identify the account.
