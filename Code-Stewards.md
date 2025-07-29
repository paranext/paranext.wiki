# Code Stewards

A code steward (in a technical sense, more commonly known as code owner) is someone who has responsibility for some section of code or other development asset. Our general expectation is that the person listed will review and take responsibility for the content under the location mentioned. The names are ordered by higher expectation to lower expectation. If a section is not listed, those responsible in the path above that section are responsible for the section. If a section is labeled "none" or has no one assigned and no one in the path above it, no specific person is expected to review and take responsibility; rather, these tasks should be shared by the team.

PRs should now be expected to be partially approved in some cases. At least one member of the group of code stewards for some section should review changes to that section (and any other changes they need to consider for context). That member should mark the files they viewed in Reviewable and publish approval or request for changes. Anyone (including code stewards of specific sections) may review any or all changes; however, changes in sections with code stewards need to be approved by code stewards . This means it may take multiple people to review one PR.

When someone posts a PR, GitHub should automatically notify relevant code stewards. When someone is ready for a PR to be reviewed, they should post that PR in the [#reviews](https://discord.com/channels/1064938364597436416/1369016160485511222) channel. Then, when someone starts a partial review, they should react to the PR message with the `:code_review:` emoji. When someone starts a complete review (they have code stewardship over all changes that have code stewards and plan to review the whole PR), they should react to the PR message with the `:white_check_mark:` ✅ emoji. If someone notices the review has been completed by their review or the PR author notices the review is complete but the PR message has not received the `:white_check_mark:` ✅ reaction, they should react to the PR message with the `:white_check_mark:` ✅ emoji.

The PR author should take reasonable steps to communicate with others to facilitate getting the PR fully reviewed. The author should wait a while after posting the PR or sending the message since both of those things will notify others. The author can reach out to code stewards after a while if they notice a section isn't being reviewed by those code stewards.

It may be easier to get PRs through quickly in the future if they are smaller and span fewer sections so fewer people have to be involved in the review process.

### Example

For example:

sample-repo
- section 1 - Jimbo, Bill, Kara
- section 2 - Kara, Jimbo
  - (not listed) section 3
  - section 4 - Bill
- (not listed) section 5

Shelley submits a PR that contains changes to sections 1, 3, and 5 and posts a message in the [#reviews](https://discord.com/channels/1064938364597436416/1369016160485511222) channel. GitHub emails Jimbo, Bill, and Kara about the PR. Jimbo, Bill, or Kara needs to review the changes under section 1. Kara or Jimbo needs to review the changes under section 3. Anyone on the team needs to review the changes under section 5.

Ryan decides he wants to review the whole thing, but he knows there are code stewards for parts of the PR. As such, he reacts with `:code_review:`, then he goes ahead and reviews and approves the whole PR. His approval satisfies the review needs for section 5, but it only accomplishes a partial review because someone else *must* review changes to sections 1 and 3.

Then Bill jumps in and reacts with `:code_review:` because there are other code stewards for parts of the PR. He approves just section 1 and a few other files that relate to the changes in section 1. His review satisfies the review needs for section 1, but it also only accomplishes a partial review because someone else *must* review changes to section 3.

Lastly, Kara reacts with `:code_review:` because she doesn't intend to review the whole thing and approves just section 3. Her review satisfies the review needs for section 3 and completes the review because each change has been approved by a code steward or by anyone on the team in cases where there is no code steward. She notices her approval completed the review, so she goes back to the message and reacts with `:white_check_mark:` ✅.

### Code Stewards List

The following list loosely follows [.gitignore](https://git-scm.com/docs/gitignore#_pattern_format) syntax to specify code stewardship paths. Note that this is not exactly the same as [the GitHub CODEOWNERS file syntax](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners#codeowners-syntax); primarily, negating [works differently](https://stackoverflow.com/a/74964396) and is less readable.

The most up-to-date list of Code Stewards is contained in the [`.github/CODEOWNERS`](https://github.com/paranext/paranext-core/blob/main/.github/CODEOWNERS) file in each repo. Following is a list that is intended to be up-to-date as of 28 July, 2025 but may not perfectly reflect the current implementation of code stewardship.

- paranext-core
  - .erb - TJ, Matt L, Ira
  - .github - Matt L, TJ, Ira
  - src (core code)
    - **/services - TJ, Matt L, Ira
  - c-sharp, c-sharp-tests (.NET) - none
  - extensions
    - !src - TJ, Matt L
    - src
      - legacy-comment-manager/src/types/legacy-comment-manager.d.ts - Matt L, TJ, Ira
      - paratext-registration/src/types/paratext-registration.d.ts - TJ, Matt L
      - platform-lexical-tools/src/types/platform-lexical-tools.d.ts - TJ, Matt L, Jolie
      - platform-scripture-editor/src/types/platform-scripture-editor.d.ts - TJ, Matt L, Ira
      - platform-scripture/src/types/platform-scripture.d.ts - TJ, Matt L, Ira
  - lib
    - browserslist-config-detect-electron - TJ
    - papi-dts (!papi.d.ts) - TJ, Matt L
    - platform-bible-react - Jolie, Rolf, TJ, Matt L, Ira
    - platform-bible-utils - Rolf, TJ, Matt L, Jolie, Ira
  - electron-builder.json5 - TJ, Matt L, Ira
  - nodemon.json - TJ, Matt L, Ira
  - package.json - TJ, Matt L, Ira
  - tsconfig.json - TJ, Matt L, Ira
  - tsconfig.lint.json - Ira, TJ, Matt L
  - vitest.config.js - Ira, TJ, Matt L
- paratext-bible-internal-extensions
  - paratext-bible-marketplace - Tom, Jolie, Rolf
  - paratext-bible-send-receive - TJ (looking for volunteers)
- platform-bible-sample-extensions
  - create-process-test - TJ
  - theme-selector - TJ (looking for volunteers)
  - verse-ref-view - none
  - website-viewer - Sebastian
- extension-marketplace-services (!package-lock.json) - Matt G, Tom
  - react-marketplace-publishing-tool - Jolie, Matt G, Tom
- paratext-10-studio
  - !repo-patches - TJ, Matt L
- paranext-extension-template - TJ, Matt L
- paranext-multi-extension-template - TJ, Matt L
- paratext-bible-extensions (!package-lock.json) - Rolf, Jolie
- paranext - TJ, Matt L, Jolie
- dependencies - Matt L, TJ
- marble-tools (!package-lock.json) - Matt L
- dbl-resource-compatibility (!package-lock.json) - Matt L, Rolf
- platform-bible-extensions - none
- aqua-extension - none
- platform-bible-python-lib - none