1) Recall, you want to add 2 new features : -foo -baz, then follow these steps : 
- Create 2 branches from the master : 
```bash
git checkout -b 'foo-feature' master
```
```bash
git checkout -b 'baz-feature' master
```
- Now start by one of them, for example `baz-feature`.
- Do your changes to `baz-feature`.
- Add your changes using : 
```bash 
git add ./foo-folder
```
- Commit your added directories.
```bash
git commit -m 'foo-message'
```
- Now push onto foo-feature.
```bash
git push --set-uptstream https://github.com/Organization/REPO-NAME foo-feature
```
- Then create a PR.
- Repeat the same thing with `baz-feature`.

2) Avoid this : 
```bash
git checkout -b foo-feature
```
```bash
git checkout -b baz-feature
```
Because, this creates the new branches from the current ones, this will show conflicts if the parent branch has a changeable PR.
--All branches should be created from the master--