Maintain a Repo
---------------
* Maintain only one major branches: master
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

Write a [good commit message]. Example format:

    #IssueId Present-tense summary under 50 characters

    * More information about commit (under 72 characters).
    * More information about commit (under 72 characters).

    http://project.management-system.com/ticket/123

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
group2/foo
group1/bar
group2/bar
group3/bar
group1/baz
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

Suppose you have different stages for each change you call 'new', 'testing' and 'verified'. You can name your branches with abbreviated versions of these tags, always spelled the same way, to both group them and to remind you which stage you're in.

```
new/frabnotz
new/foo
new/bar
test/foo
test/frabnotz
ver/foo
```

*Rationale: One can quickly tell which branches have reached each different stage, and you can group them together easily using Git's pattern matching options.*

*For example:*

```
$ git branch --list "test/*"
test/foo
test/frabnotz

$ git branch --list "*/foo"
new/foo
test/foo
ver/foo

$ gitk --branches="*/foo"
Use slashes to separate parts
```

### Branch name delimiters

* Use any delimiter you like in branch names. However, slashes tend to be the most flexible. You might prefer to use dashes or dots. But slashes let you do some branch renaming when pushing or fetching to/from a remote.

```
$ git push origin 'refs/heads/feature/*:refs/heads/phord/feat/*'
$ git push origin 'refs/heads/bug/*:refs/heads/review/bugfix/*'
```

Slashes also work better for tab expansion (or command completion) in a shell. This allows easy searching with the <kbd>TAB</kbd> key. Zsh then gives me a list of branches which match the part of the token I have typed. This works for preceding tokens as well as embedded ones.

```
$ git checkout new<TAB>
Menu:  new/frabnotz   new/foo   new/bar
```

```
$ git checkout foo<TAB>
Menu:  new/foo   test/foo   ver/foo
```

zshell is very configurable about command completion and I could also configure it to handle dashes, underscores or dots the same way. 
It also lets you search for branches in many git commands, like the following:

```
git branch --list "feature/*"
git log --graph --oneline --decorate --branches="feature/*" 
gitk --branches="feature/*" 
```

*Caveat: Slashes can cause problems. Because branches are implemented as paths, you cannot have a branch named "foo" and another branch named "foo/bar". This can be confusing for new users.*


Review Code
-----------

A team member other than the author reviews the pull request. They follow
[Code Review](/code-review) guidelines to avoid
miscommunication.

They make comments and ask questions directly on lines of code in the GitHub
web interface or in the project's chat room.

For changes which they can make themselves, they check out the branch.

    git checkout <branch-name>
    ./bin/setup
    git diff staging/master..HEAD

They make small changes right in the branch, test the feature on their machine,
run tests, commit, and push.

When satisfied, they comment on the pull request `Ready to merge.`