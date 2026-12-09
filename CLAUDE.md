# Working in this repo

- Start every change from the latest `main`. Open the pull request against `main`, never against another branch.
- If an earlier pull request is still open, ask whether to merge it first. Do not build on top of an unmerged branch.
- To release, bump `versionCode` and `versionName` in the pull request. Merging it into `main` publishes `v<versionName>`. Do not push version tags by hand.
