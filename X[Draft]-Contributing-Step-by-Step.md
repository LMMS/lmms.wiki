If you'd like to help develop LMMS, you've come to the right place. This guide gives an overview of the steps involved in contributing to LMMS's development, and links to useful resources for each step of the way.

### The process

#### 0. Get connected
It's _recommended_ to join our **#devtalk channel** on the [LMMS Discord](discord.gg/PruNxpG). Discussions and questions go here.

#### 1. Decide what you'd like to work on
Take your pick!
  * There's lots of [existing issues](https://github.com/lmms/lmms/issues) to choose from, and some of them are [good for beginners](https://github.com/lmms/lmms/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22).
   * If you know what area of LMMS you want to work on, you can check if there's a relevant [meta issue](https://github.com/lmms/lmms/issues?q=is%3Aissue+is%3Aopen+label%3Ameta) and pick something from there.
  * Else, [open an issue](https://github.com/LMMS/lmms/wiki/Reporting-Issues) yourself (but please _check no such issue exists yet_). Ask on #devtalk, if in doubt.

#### 2. Build your own copy of LMMS
Before coding, get a local copy of LMMS' source code:
  * Decide for a branch to start at. This can be a hard decision! Clarify it in the issue or on discord.
  * [Compile it](https://github.com/LMMS/lmms/wiki/Compiling).

#### 3. Set up your IDE
To be explained...

#### 4. Familiarize yourself with the relevant code
Now it's time to find the part of LMMS' code relevant to your improvement.
  * As for the code itself:
    * Our internal effects and instrument plugins are found in [lmms/plugins](https://github.com/LMMS/lmms/tree/master/plugins).
    * GUI stuff is in [src/gui](https://github.com/LMMS/lmms/tree/master/src/gui).
      * Piano roll and the other editors are in, you guessed it, [src/gui/editors](https://github.com/LMMS/lmms/tree/master/src/gui/editors).
    * You can try looking at [merged pull requests](https://github.com/LMMS/lmms/pulls?utf8=%E2%9C%93&q=is%3Apr+is%3Amerged) to see what files are changed for what kind of feature.
      * For example, [adding ghost notes](https://github.com/LMMS/lmms/pull/4575) involved a lot of [changes in PianoRoll.cpp and Pattern.cpp](https://github.com/LMMS/lmms/pull/4575/files).
  * In addition, we have some wiki pages about how parts of the code work:
    * [LMMS Architecture](https://github.com/LMMS/lmms/wiki/LMMS-Architecture) for a general overview.
    * [Plugin development](https://github.com/LMMS/lmms/wiki/Plugin-development) for development of instruments or effects.
    * [Automation Internals](https://github.com/LMMS/lmms/wiki/Automation-Internals) for automation improvements.

#### 5. Implement your improvement
Finally, get to work!
  * Your changes should follow the [coding conventions](https://github.com/LMMS/lmms/wiki/Coding-conventions).
    * Comment your code where required.
    * Comment members using doxygen, unless they're obvious.
    * If you had to dive into other classes, don't waste that effort, comment those as well.
  * If appropriate, add [unit tests](https://github.com/LMMS/lmms/wiki/Unit-testing).

#### 6. Check your code
Check the following points to make your review pass:
  * Check existing [unit tests](https://github.com/LMMS/lmms/wiki/Unit-testing) still run: `make tests && tests/tests`.
  * Make manual tests for everything your code may have affected
    * Does the new solution work?
    * Is no old functionality destroyed?
  * Did you follow the [coding conventions](https://github.com/LMMS/lmms/wiki/Coding-conventions)?
    * Especially, spaces after `if`, `else`, `for`, `while` and `switch` are often forgotten. A quick check: `git diff <base-version> | grep -v '^-' | grep '[^A-Za-z]\(if\|else\|for\|while\|switch\)('`
    * Another common mistake: `{` and `}` should be alone in their code line, unless the block is closed in the same line: ` git diff <base-version> | grep '{' | grep -v '\${' | grep -v '^-' | grep -v '^+\?[[:space:]]*{[[:space:]]*$' | grep -v '^[^{}]*{[^{}]*}[^{}]*$'`
  * If you plan to let your PR being merged via a merge commit, clean up (`git rebase -i`) all commits. 
    * *Commit messages will be visible even after merge*. Change commit message like "Changes." into something significant!
    * Commits that won't compile or that fixed previous commits should be squashed.

#### 7. Create a pull request ("PR") and await review
Once your changes work on your local copy, it's time to share them.
  * [Create a PR](https://github.com/LMMS/lmms/wiki/Submitting-a-patch).
  * Investigate CI failures on the PR webpage.
  * Label your PR if you have permission:
    * As long as it's not ready for review, use "in progress" or "needs clarification"
    * When ready for review, label as "needs code review" and "needs style review"
  * Your changes will be reviewed according to [this guide](https://github.com/LMMS/lmms/wiki/Reviewing-Pull-Requests). If you'd like this step to be faster, you can help out by reviewing other's PRs!

#### 8. Celebrate!
Actually, you might get a few comments about things you have to change first. Even so, you've come a long way, so give yourself a pat on the back! Once any issues with your pull request are worked out, it can be merged and LMMS will be better for it :)
