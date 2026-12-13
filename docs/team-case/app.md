# Checking an app review

For the app delivery in the [team case](../delivery/github-team.md), match the
pull request author's full GitHub login to `team.account` in the v3 verdict.
Keep the `[bot]` suffix when comparing accounts. A person with the same name
as the app slug has a [different account](../design/bot-accounts.md).

The app can attest to a review. If the app tries to grant acceptance, check for
`approver_unlisted` and verify that the acceptance ref did not move.
