# Checking an app review

For the app delivery in the [team case](../delivery/github-team.md), read the v3
verdict by its digest. Match its repository, pull request number and final head
commit to the current values on GitHub. Repeat the check after any new push.

Compare `team.account` with the pull request author's full GitHub login. Keep the
`[bot]` suffix when comparing accounts. A person with the same name as the app
slug has a [different account](../design/bot-accounts.md).

Check that the report names the same head and verdict digest and that the review
command returned `reported` for it. This checks the login used to report because
[`reportReview`](../../packages/core/src/vcs.ts) compares the acting account with
`team.account` again before publishing a team review.

The app can attest to a review. If the app tries to grant acceptance, check for
`approver_unlisted` and verify that the acceptance ref did not move.
