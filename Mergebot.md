Introduction
------------

Runbotmerge aka Merge Bot can be found [here](https://github.com/odoo/runbot/tree/master/runbot_merge)

The merge bot is a tool to orchestrate pull requests merging into the stable branches of Odoo.


Odoo workflow
-------------
### For a developer

1. Create your PR
2. Squash appropriate commits to keep only meaningful ones
3. Write commit messages respecting the [commit guidelines](https://www.odoo.com/documentation/11.0/reference/guidelines.html#commit-message-structure)
4. If your PR contains more than one commit, clean the pull request description to match the [commit guidelines](https://www.odoo.com/documentation/11.0/reference/guidelines.html#commit-message-structure) too (it will be used as the merge commit message)
5. Ask a review to one of the authorized reviewer 

### For a reviewer

1. Review the pull request (actually a mandatory step).
2. If there are multiple reviews requested, you can use Github's "Approve", otherwise skip to next step.
3. If all reviewers have approved, either use `review` or `delegate`, to start the merging process.

Available Commands
------------------

A command string is a line **starting** with the mergebot's name (**robodoo**, `@` prefix optional) and followed by various commands.

* **retry**

  resets a PR in error mode to ready for staging

  can be used by a reviewer or the PR author to re-stage the PR after
  it's been updated or the target has been updated & fixed.

* **r(eview)+**

  approves a PR, can be used by a reviewer or delegate reviewer

  submitting an "approve" review implicitly r+'s the PR

* **r(eview)-**

  removes approval from a PR, allows un-reviewing a PR in error (staging
  failed) so it can be updated and re-submitted

* **delegate+/delegate=<users>**
  adds either PR author or the specified (github) users as authorised

  reviewers for this PR. `<users>` is a comma-separated list of
  github usernames (no @), can be used by reviewers

* **p(riority)=2|1|0**

  sets the priority to normal (2), pressing (1) or urgent (0),
  lower-priority PRs are selected first and batched together, can be
  used by reviewers

* **rebase-**

  the default merge mode is to rebase and merge the PR into the
  target, however for some situations this is not suitable and
  a regular merge is necessary; this command toggles rebasing
  mode off (and thus back to a regular merge)

Examples
--------

### Simple

1. @alice creates a PR, write a good commit message and asks a review to @bob
2. @bob approves the PR or writes a message
   
   > robodoo review+
3. @robodoo rebases and merges the PR

### Delegation

1. @alice creates a PR, write a good commit message and asks a review to @bob
2. @bob is not certain of the content and would like a second opinion from @carol (who is not an authorized reviewer)

   > robodoo delegate=carol
3. @carol agrees with the PR and approves

   > robodoo r+ :+1: 
4. @robodoo rebases and merges the PR

### Error

1. @alice creates a PR, writes a good commit message and asks a review to @bob
2. @bob approves the PR
3. @robodoo tries to merge it but it fails (e.g. test fail or conflict after rebase); it posts a message on PR

   > Staging failed: ci/runbot failed on 4a0b13ed923
4. @alice corrects the PR
5. @bob asks to retry

   > robodoo retry please
6. @robodoo rebases and merges the PR

### Merge a community's contribution

1. @alice (community member) creates a PR and asks a review to @bob
2. @bob (reviewer) wants to slightly clean up the PR to apply code/commit [guidelines](https://www.odoo.com/documentation/11.0/reference/guidelines.html)
3. As @alice, by default, [allows commits](https://blog.github.com/2016-09-07-improving-collaboration-with-forks/) in her branch when creating a PR, @bob can add the remote, fetch and checkout the branch (or, if he is lazy, use [an alias](https://github.com/mart-e/odoo-scripts/blob/b2a6e36808fd3b9f1ab3d73ad8635056cdbf5242/git/config#L29-L69) to set in his `~/.gitconfig` to do the same)

    > ```
    > $ git get-br alice:11.0-awesome-fix
    > $ git commit --amend
    > $ git push --force-with-lease alice 11.0-awesome-fix
    > ```

4. Once the PR is ready, @bob approves the amended version

     > robodoo review+

5. @robodoo rebases and merges the PR

Feedback
--------

To avoid comments spam, Robodoo updates the PR's tag in response to the events it notices or cares about:

* if robodoo has noticed and loaded the PR, it is tagged as "seen 🙂"
* if robodoo has seen the various statuses being valid (mostly runbot), it is tagged as "CI 🤖"
* if robodoo has seen a review by a user with review rights, it is tagged as "r+ 👌"
* if you close the PR, all tags except "seen 🙂" are removed and it is tagged as "closed 💔"
* when robodoo tries to merge the PR, it is tagged as "merging 👷"
* when robodoo successfully merged the PR, the previous tag is removed, the PR is closed and tagged as "merged 🎉"
* when robodoo could not merge the PR, or some statuses failed after merging, all tags are removed except "seen 🙂" and the PR is tagged as "error 🙅"

Updating a PR (pushing or push-forcing) will revert the "CI" and "r+" tags, and any tag depending on them.