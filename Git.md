```
You could even do it the other way around:
- make your bitbucket repo
git clone bitbucket-repo
cd bitbucket-repo
git remote add upstream torvalds:linux
git fetch upstream
git reset --hard upstream/master
git push origin master -f

You can get the right version with:
git fetch upstream --tags
git tag
git checkout <tagname>
git checkout -b newbranchname

git clone git@github.com:torvalds/linux.git
git remote add bitbucket git@bitbucket:....
git push bitbucket

or even
git remote rm origin
git remote add origin ...
git push origin
```