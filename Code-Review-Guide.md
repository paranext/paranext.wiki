- PR author should merge the pull request once approved or enable auto-merge.
- If the PR is very large, or you believe there will be multiple reviewers, do not enable auto-merge. Otherwise, auto-merge is fine.
- The code reviewer should resolve their own comments in all cases. If the PR author makes a change, they can respond "Done" or add an explanation of their changes to signal that they have made the change.
- For discussions that don't need to hold up a pull request, the reviewer can communicate through Discord.
- Some review comments may be tangentially related to your code. In cases where changes seem helpful but are not relevant to your pull request, you can make a new issue and respond to the comment explaining that you have created a new issue for future work.
- You may ask for a code review in the respective `-review` channel of the [Platform.Bible Discord server](https://discord.gg/vDDQHwyp6N)
- Where available, use [Reviewable](https://reviewable.io/), not GitHub, to perform code reviews. There is a badge in the PR description when Reviewable is available. Reviewable is unavailable in private repositories at this time.
  - Reviewable only allows merging when all conversations are resolved and every changed file has been reviewed by someone on the latest revision.
  - Reviewable comments default to "Blocking". Others are not able to resolve the comment thread if you're blocking. If you set your status to "Discussing", it will keep the PR from being merged until someone sets their status to "Satisfied" on the thread. Once someone sets their status to "Satisfied", the comment thread will be considered resolved and will no longer prevent the PR from being merged. As such, you can set a comment to "Discussing" in order to make a comment optional such that the author can resolve the comment on their own.

Discuss:
- Are code reviews skippable if pair programming?