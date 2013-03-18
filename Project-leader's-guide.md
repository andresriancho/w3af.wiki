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