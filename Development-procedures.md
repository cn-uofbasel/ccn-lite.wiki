
1. Check if your code follows the [Coding conventions](https://github.com/cn-uofbasel/ccn-lite/wiki/Coding-coventions) (TODO). If the code does not comply these style rules, your code will not be merged.

1. Create a new branch in your own fork for every new feature or fix. Then create the pull request from this branch, once you completed your task (feature or fix). Every commit in this branch will be added to the pull request. Use labels to classify your pull request (only maintainers can assign labels). See also the [guidelines for creating a good pull request](https://github.com/cn-uofbasel/ccn-lite/wiki/Guidelines-for-creating-a-good-pull-request).

1. The master branch should always be in a working state. The CCN-lite maintainers will create release tags based on this branch, whenever a milestone is completed.

1. New features and fixes will always be submitted as pull requests. A pull request will be merged if the CCN-lite maintainers acknowledge the request. We currently use GitHub's review feature to comment and acknowledge PRs. Before it will get merged, the pull request has to stay open long enough to discuss possible issues, but no longer than 30 days. The more extensive the changes in the pull request, the more time should be given for discussion.

1. Comments on a pull request should be added to the request itself, and **not** to the commit.

1. Only CCN-lite maintainers have commit rights to the main RIOT repository. However, even they have to create pull requests to submit their changes. A RIOT contributor cannot acknowledge his own pull request. All current CCN-lite maintainers are listed in the wiki (Maintainers) TODO.

1. Keep commits to the point, e.g., don't add whitespace/typo fixes to other code changes. If changes are layered, layer the patches.

1. Describe the technical detail of the change(s) as specific as possible.

1. When updating a pull request, push the changes as individual commits so the
   reviewers can tell how their comments have been addressed. (I.e. Refrain from
   squashing/amending changes to the pull request immediately. Add the label
   "NEEDS SQUASHING" instead so this will not be forgotten.)

   E.g.: "address comment by @UserName - fix license header
          comment URL"

   Once the pull request gets acknowledged, these follow up commits can be squashed
   in a reasonable manner before merging.

1. Closing an issue or pull request must always be accompanied by a comment indicating why it gets closed.

1. TODO: Add information for adding new feature xyz which should be documented in the wiki