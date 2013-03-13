# Introduction
Ready to contribute with the w3af project but don't know anything about git or development? This guide will help you contribute.

# 10 steps to contributing

1. [Create a Github user](https://github.com/signup/free) and [configure the SSH keys](https://help.github.com/articles/generating-ssh-keys)
2. Fork the w3af repository by [browsing to the w3af project at github](https://github.com/andresriancho/w3af) and clicking on the _"Fork"_ button that's on the top-right part of the page
3. Install git `sudo apt-get install git`
4. Install git flow `sudo apt-get install git-flow`
5. Download the source code from your fork, configure the git username and email, and start a new feature branch with `git-flow`. Make sure you replace `<username>` in the first command, `<feature_name>` in the last and enter the correct values for `git config`:
```bash
git clone --recursive git@github.com:<username>/w3af.git
cd w3af
git config user.name "Your Name Here"
git config user.email "your@email.com"
git branch master origin/master
git flow init -d
git flow feature start <feature_name>
```
6. Modify w3af's source code and **test it as much as possible**
7. Use `git status` and `git diff` to review your changes
8. Use `git commit path/to/changes/` to commit your changes, make sure you describe _exactly what you've done_
9. Push your changes to Github:
```
git flow feature finish <feature_name>
git push
```
10. Replace `<username>` in this link and copy+paste it in your browser in order to create a "Pull Request" `https://github.com/<username>/w3af/pull/new/master` . Complete the required parameters in order for us to understand your changes. If all goes well, we'll merge your changes into w3af's main repository.

# Recommended references
 * [Git cheat-sheet](http://www.git-tower.com/files/cheatsheet/Git_Cheat_Sheet_grey.pdf)
 * [Git flow cheat-sheet](http://danielkummer.github.com/git-flow-cheatsheet/#features)

# Advanced contributors

Advanced contributors and w3af developers need to follow all the guidelines explained in the [Developer's-Guide](https://github.com/andresriancho/w3af/wiki/Developer's-Guide) document.