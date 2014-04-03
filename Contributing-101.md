Ready to contribute with the w3af project but don't know anything about git or development? This guide will help you contribute.

# 10 steps to contributing

1. [Create a Github user](https://github.com/signup/free) and [add your SSH key](https://help.github.com/articles/generating-ssh-keys)
2. Fork the w3af repository by [browsing w3af's project page](https://github.com/andresriancho/w3af) and clicking on the _"Fork"_ button that's on the top-right part of the page
3. Learn about Git by reading through these documents:
 * [Git in 5 minutes](https://speakerdeck.com/bitsandbooks/git-in-5-minutes)
 * [Git cheat-sheet](http://www.git-tower.com/files/cheatsheet/Git_Cheat_Sheet_grey.pdf)
4. Install and configure git, make sure you enter the correct values for `git config`:
```bash
sudo apt-get install git
git config --global user.name "Your Name Here"
git config --global user.email "your@email.com"
```
5. Download the source code from your fork and start a new feature branch. Make sure you replace `<username>` in the first command, `<feature_name>` in the other:
```bash
git clone --recursive git@github.com:<username>/w3af.git
cd w3af
git branch <feature_name> origin/master
git checkout <feature_name>
```
6. Modify w3af's source code and **test it as much as possible**
7. Verify all your changes are shown with status and diff. If new files are missing, add them.
```
git status
git diff
git add plugins/some/file.py
```
8. Commit your changes making sure you describe _exactly what you've done_ and how you tested it.
```
git commit -m "describe the changes here" path/to/changes/
```
9. Push your changes to Github:
```
git push origin <feature_name>
```
10. Replace `<username>` and `<feature_name>` in this link and copy+paste it in your browser in order to create a "Pull Request". 

 Add title and description for your changes; and change the branch against which you're sending the pull-request to `develop`. In the following screenshot you'll see that the target branch is `master`, you need to change that to `develop` by clicking on "Edit":

 ![Edit branch](images/edit-branch.png)

 If all goes well, we'll merge your changes into w3af's main repository.
```text
https://github.com/<username>/w3af/pull/new/<feature_name>
```
The link above will open the Github pull request page with the references below:
```text
Source : The branch <feature_name> coming from your Fork repository,
Target : The branch master coming from the W3AF repository. 
```

# Advanced contributors

Advanced contributors and w3af developers need to follow all the guidelines explained in the [Developer's-Guide](https://github.com/andresriancho/w3af/wiki/Developer's-Guide) document.