This guide helps project leaders perform their tasks.

# Review pull requests
Thanks to Github's web interface, reviewing a pull request is very simple. These are some steps that MUST always be followed before merging any patches into the w3af project:

 1. Review the code via github's web
 2. Fetch the code locally, run the unittests:
```text
git remote add righettod https://github.com/righettod/w3af.git
git fetch righettod remote_branch_name:new_local_branch_name
git checkout new_local_branch_name
nosetests --config=nose.cfg path/to/tests.py
git branch -d new_local_branch_name
```
Please note that the username (in this example `righettod`) and the `remote_branch_name` are available at the pull request.

# Revert pull requests
Cross your fingers and hope you don't have to, ever, use [this link](http://www.davehking.com/2012/11/24/reverting-a-github-pull-request.html).

# Forks

When you access the [w3af homepage in github](https://github.com/andresriancho/w3af) you see a very nice icon on the top-right corner with the number of forks the project has. Curiosity makes you ask these questions:

### Which users are forking w3af?
This question is easy to answer by reading the [network graph](https://github.com/andresriancho/w3af/network/members).

### Which files are they changing?
It is possible to compare two repositories using [Github's compare view](https://github.com/blog/612-introducing-github-compare-view)

```text
You can build the compare view URL manually with the following format: https://github.com/USER/REPO/compare/[USER:]GIT-REF…[USER:]GIT-REF. USER is your GitHub username, REPO is your GitHub repository, and GIT-REF can be a tag, branch, or commit SHA1. It’s also possible to do cross-repository compares by prepending another GitHub username to the git ref, with a colon dividing the username and git ref.
```

A couple of real-life examples:
 * https://github.com/andresriancho/w3af/compare/andresriancho:threading2...tvelazquez:threading2
 * https://github.com/andresriancho/w3af/compare/andresriancho:threading2...righettod:threading2

There are some problems with this approach, we don't know which branch they are working in (they might even create new branches), there might not be changes in the fork and we would be creating a compare view URL manually without knowing that.

I should create a python script that interacts with github's API to list all forks and then diff them using the git command and if there are any changes create a compare URL for me to review manually.

### Why aren't they sending pull requests? How do I contact those users?
TBD