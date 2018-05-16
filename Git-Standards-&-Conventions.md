Maintain a Repo
---------------
* Maintain only one major branch: **master**
* Avoid including files in source control that are specific to your
  development machine or process.
* Avoid including build files.
* Delete local and remote feature branches after merging.
* Perform work in a feature branch.
* Rebase frequently to incorporate upstream changes.
* Use a [pull request] for code reviews.

[pull request]: https://help.github.com/articles/using-pull-requests/

Write a Feature
---------------

Create a local feature branch based off master.

    git checkout master
    git pull
    git checkout -b <branch-name>

Rebase frequently to incorporate upstream changes.

    git fetch origin
    git rebase origin/master

Resolve conflicts. When feature is complete and tests pass, stage the changes.

    git add --all

When you've staged the changes, commit them.

    git status
    git commit --verbose

Write a [good commit message].
#### Messages

* Use the editor, not the terminal, when writing a commit message:

  ```shell
  # good
  $ git commit

  # bad
  $ git commit -m "Quick fix"
  ```

  Committing from the terminal encourages a mindset of having to fit everything
  in a single line which usually results in non-informative, ambiguous commit
  messages.

* The summary should always include the issue id
  ```
  Issue #15 Commit summary ...
  ```
* The summary line (ie. the first line of the message) should be
  *descriptive* yet *succinct*. Ideally, it should be no longer than
  *50 characters*. It should be capitalized and written in imperative present
  tense. It should not end with a period since it is effectively the commit
  *title*:

  ```shell
  # good - imperative present tense, capitalized, fewer than 50 characters
  Mark huge records as obsolete when clearing hinting faults

  # bad
  fixed ActiveModel::Errors deprecation messages failing when AR was used outside of Rails.
  ```

* After that should come a blank line followed by a more thorough
  description. It should be wrapped to *72 characters* and explain *why*
  the change is needed, *how* it addresses the issue and what *side-effects*
  it might have.

  It should also provide any pointers to related resources (eg. link to the
  corresponding issue in a bug tracker):

  ```text
  Short (50 chars or fewer) summary of changes

  More detailed explanatory text, if necessary. Wrap it to
  72 characters. In some contexts, the first
  line is treated as the subject of an email and the rest of
  the text as the body.  The blank line separating the
  summary from the body is critical (unless you omit the body
  entirely); tools like rebase can get confused if you run
  the two together.

  Further paragraphs come after blank lines.

  - Bullet points are okay, too

  - Use a hyphen or an asterisk for the bullet,
    followed by a single space, with blank lines in
    between

  The pointers to your related resources can serve as a footer 
  for your commit message. Here is an example that is referencing 
  issues in a bug tracker:
  
  Resolves: #56, #78
  See also: #12, #34

  Source http://tbaggery.com/2008/04/19/a-note-about-git-commit-messages.html
  ```

  Ultimately, when writing a commit message, think about what you would need
  to know if you run across the commit in a year from now.

* If a *commit A* depends on *commit B*, the dependency should be
  stated in the message of *commit A*. Use the SHA1 when referring to
  commits.

  Similarly, if *commit A* solves a bug introduced by *commit B*, it should
  also be stated in the message of *commit A*.

If you've created more than one commit,
[use `git rebase` interactively](https://help.github.com/articles/about-git-rebase/)
to squash them into cohesive commits with good messages:

    git rebase -i origin/master

Share your branch.

    git push origin <branch-name>

Submit a [GitHub pull request].

Ask for a code review in the project's chat room.

[good commit message]: http://tbaggery.com/2008/04/19/a-note-about-git-commit-messages.html
[GitHub pull request]: https://help.github.com/articles/using-pull-requests/


## Branch naming conventions

* Use grouping tokens (words) at the beginning of your branch names.
* Define and use short lead tokens to differentiate branches in a way that is meaningful to your workflow.
* Use slashes to separate parts of your branch names.
* Do not use bare numbers as leading parts. 
* Avoid long descriptive names for long-lived branches.
* Group tokens

### Grouping

Use "grouping" tokens in front of branch names. The groups can be named appropriately to match one's workflow.

```
group1/foo
group2/bar
```

## Short well-defined tokens

Use short nouns. Choose short tokens so they do not add too much noise to every one of your branch names. 

**Examples:**

|Prefix   | Use Case                                              |
|:-------:|-------------------------------------------------------|
| wip     | Works in progress; stuff I know won't be finished soon|
| feature | Feature I'm adding or expanding                       |
| bug     | Bug fix or experiment                                 |
| junk    | Throwaway branch created to experiment                |


Each of these tokens can be used to tell you to which part of your workflow each branch belongs.


Review Code
-----------

A team member other than the author reviews the pull request. They follow
[Code Review](https://github.com/thoughtbot/guides/tree/master/code-review) guidelines to avoid
miscommunication.

To test Pull Request locally, use the following command
```
git fetch origin pull/[id]/head:PR
git merge PR --no-commit --no-ff
```
Assuming your "origin" is the main repo.

When satisfied, they comment on the pull request `Ready to merge.`


Git Work Flow
----------------

### Folk and Clone At the Beginning 
(1) [folk](https://help.github.com/articles/fork-a-repo/) the repo you will work on  
(2) git clone the repo under your username

### Starting with a new feature

1. update your local
```
git fetch --all
git pull upstream master
```
2. make a new branch
```
git checkout -b your-branch-name
```
3. do work
```
git add [each file name]
git commit

git pull --rebase upstream master
git push -u origin your-branch-name
```

4. go to github.com for your fork
5. use the green "pull request" button to make a pull request

### Re-posting review changes after already pushing and making a pull request
```
git add [any new files]
git commit --amend
```
NOTE: this will overwrite whatever commit you have on your branch. Alternatively, you
can just do git commit without the amend

```
git fetch --all
git rebase -i upstream/master
git push origin +your-branch-name
```
NOTE: squash your commits into a main one when doing the rebase is necessary to keep commit history clean and readable, and make it easy for code review and history tracking 
