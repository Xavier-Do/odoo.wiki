Introduction
------------

Runbotmerge aka Merge Bot can be found [here](https://github.com/odoo/runbot/tree/master/runbot_merge)

The merge bot is a tool to orchestrate pull requests merging into the stable branches of Odoo.


Odoo workflow
-------------
### For a developer

1. Create your PR
2. Squash appropriate commits to keep only meaningful one
3. Write commit messages respecting the [commit guidelines](https://www.odoo.com/documentation/11.0/reference/guidelines.html#commit-message-structure)
4. If your PR contains more than one commit, clean the pull request description to match the [commit guidelines](https://www.odoo.com/documentation/11.0/reference/guidelines.html#commit-message-structure) too (it will be used as the merge commit message)
5. Ask a review to one of the authorized reviewer 

### For a reviewer
1. Review the pull request with "Approve" (or use the `review` command) if all of the above are correct

Available Commands
------------------

A command string is a line starting with the mergebot's name (**robodoo**) and followed by various commands.

* **retry**

  resets a PR in error mode to ready for staging

  can be used by a reviewer or the PR author to re-stage the PR after
  it's been updated or the target has been updated & fixed.

* **r(review)+**

  approves a PR, can be used by a reviewer or delegate reviewer

  submitting an "approve" review implicitly r+'s the PR

* **r(eview)-**

  removes approval from a PR, allows un-reviewing a PR in error (staging
  failed) so it can be updated and re-submitted

Examples
--------

