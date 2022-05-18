1) Create a new branch off the master branch : 
```bash
git checkout -b natives-src master
```
2) Do your changes.
3) Add the target folders for the upcoming commit.
```bash
git add ./src/natives
```
4) Commit the changes for the next push. 
```bash
git commit -m 'Message'
```
5) Push the changes to the new branch.
```bash
git push --set-upstream https://github.com/Organization/REPO-NAME natives-src
```
6) Do a PR from github.
