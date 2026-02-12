## All participants
- Where available, use [Reviewable](https://reviewable.io/), not GitHub, to perform code reviews. There is a badge in the pull request's description when Reviewable is available. Reviewable is unavailable in private repositories at this time.
- Reviewable only allows merging when all conversations are resolved and every changed file has been reviewed by someone on the latest revision.
- Read the [Introduction of Reviewable](https://docs.reviewable.io/)
- Follow the [Code Style Guide](https://github.com/paranext/paranext/wiki/Code-Style-Guide), especially the [Software Design and Review Principles](https://github.com/paranext/paranext/wiki/Code-Style-Guide#software-design-and-review-principles)
- [Devin AI](https://app.devin.ai/review) can give a good first pass code review

## Reviewers

- The code reviewer should resolve their own comments in all cases. 
- For discussions that don't need to hold up a pull request, the reviewer can communicate through Discord.
- Reviewable comments default to "Blocking". Others are not able to resolve the comment thread if you're blocking. If you set your status to "Discussing", it will keep the pull request from being merged until someone sets their status to "Satisfied" on the thread. Once someone sets their status to "Satisfied", the comment thread will be considered resolved and will no longer prevent the pull request from being merged. As such, you can set a comment to "Discussing" in order to make a comment optional such that the author can resolve the comment on their own.
- At least one [Code Steward](https://github.com/paranext/paranext/wiki/Code-Stewards) for a section of code should review at least all files in that section. Someone must review every file before Reviewable counts a PR as fully reviewed and approved, but not every group of code stewards needs to review every file.

## Authors

The author's responsibilities, including merges, are described in the [[Code Style Guide]].
- The pull request's author should merge the pull request once approved or enable auto-merge using GitHub (not Reviewable).
- If the pull request is very large, or you believe there will be multiple reviewers, do not enable auto-merge. Otherwise, auto-merge is fine.
- If the pull request's author makes a change in response to a comment, they can respond "Done" or add an explanation of their changes to signal that they have made the change.
- Some review comments may be tangentially related to your code. In cases where changes seem helpful but are not relevant to your pull request, you can make a new issue and respond to the comment explaining that you have created a new issue for future work.
- You may ask for a code review in the [`#review` channel](https://discord.com/channels/1064938364597436416/1369016160485511222) of the [Platform.Bible Discord server](https://discord.gg/vDDQHwyp6N)

## Discuss

- Are code reviews skippable if pair programming?
