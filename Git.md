## Contents

* [Line endings](#annoying-line-ending-differences)
* [Grep](#Grep)
* [Your own gitignore](#your-own-gitignore)

### Generating SSH keys (copy paste from Github)

```shell
ssh-keygen -t rsa -b 4096 -C "your_email@example.com"
eval $(ssh-agent -s)
ssh-add ~/.ssh/id_rsa
cat ~/.ssh/id_rsa.pub
```

### Commands easy to forget

```
git remote -v
git rebase -i branchname or commit hash
git log --stat
git log --graph
git checkout other-branch the/path/to/yourfile
git diff yourbranch otherbranch -- file
git merge --reset

git tag tag_name
git push origin tag_name
```

### Cloning a public repo and pushing your own repo

```
# make your bitbucket repo
#
git clone bitbucket-repo
cd bitbucket-repo
git remote add upstream torvalds:linux
git fetch upstream
git reset --hard upstream/master
git push origin master -f

# you can get the right version with:
#
git fetch upstream --tags
git tag
git checkout <tagname>
git checkout -b newbranchname

git clone git@github.com:torvalds/linux.git
git remote add bitbucket git@bitbucket:....
git push bitbucket

# or even
#
git remote rm origin
git remote add origin ...
git push origin
```

### Tags

```
git tag
git push origin tag_name

```

## Annoying line-ending differences

Set `git config` to automatically resolve line-ending differences for different OS 
e.g. Unix (LF) and Windows (CRLF).

If you **don't** do this, you will get all `^M` on the end of the lines - as if you've modified all your files.
```
git config core.autocrlf true
```

### Grep

```bash
git grep -iE '(events).*'  # ignore case, extended regex
git grep -iIE '(events)[a-z]*' -- '*.cs'  # only include .cs files
```

### Your own gitignore

To create a user `.gitignore` and **not** global, do:

```bash
cd <your-repo>/.git                                  # go to your repo .git folder
nano .user_gitignore                                 # populate with your files/folders
git config core.excludesfile .git/.user_gitignore    # add it to your config
git config -l                                        # you can see it is added
```

To create a **global** `.gitignore`, do:

```bash
git config --global core.excludesfile ~/.global_gitignore   # or where desired
```