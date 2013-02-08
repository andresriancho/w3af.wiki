# Introduction
Ready to contribute with the w3af project but don't know anything about git or development? This guide will help you contribute.

# 10 steps to contributing

* [Create a Github user](https://github.com/signup/free)
* [Fork the w3af repository](https://github.com/andresriancho/w3af/fork)
* Install git `apt-get install git`
* Install git flow `apt-get install git-flow`
* Download the source code from your fork, replace <username> in the first command and <feature_name> in the last one:
```
git clone --recursive git@github.com:<username>/w3af.git
cd w3af
git branch master origin/master
git flow init -d
git flow feature start <feature_name>
```
* Modify w3af's source code and **test it**
* Use `git status` and `git diff` to review your changes
* Use `git commit path/to/changes/` to commit your changes, make sure you describe _exactly what you've done_
* Push your changes to Github:
```
git flow feature publish <feature_name>
```
10. Replace `<username>` in this link and copy+paste it in your browser in order to create a "Pull Request" https://github.com/<username>/w3af/pull/new/master . Complete the required parameters in order for us to understand your changes.

# Advanced contributors

Advanced contributors and w3af developers need to follow all the guidelines explained in the [Developer's-Guide](https://github.com/andresriancho/w3af/wiki/Developer's-Guide) document.