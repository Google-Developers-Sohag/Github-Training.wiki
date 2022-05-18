- `git pull https://github.com/Organization/REPO-NAME.git BRANCH-NAME` -> updates the current branch data with the data present on BRANCH-NAME.

## Example : 
```bash
pavl@pavl-machine:/home/twisted/GradleProjects/DummyJni$ git pull https://github.com/Google-Developers-Sohag/Github-Training.git master
remote: Enumerating objects: 19, done.
remote: Counting objects: 100% (16/16), done.
remote: Compressing objects: 100% (11/11), done.
remote: Total 11 (delta 3), reused 0 (delta 0), pack-reused 0
Unpacking objects: 100% (11/11), done.
From https://github.com/Google-Developers-Sohag/Github-Training
 * branch            master     -> FETCH_HEAD
Updating c8a162b..2906bff
Fast-forward
 LICENSE                          | 674 +++++++++++++++++++++++++++++++++++++++
 README.md                        |   2 +
 build/build.sh                   |   0
 {master => shared}/TestJni.class | Bin
 {master => shared}/libTestJni.so | Bin
 5 files changed, 676 insertions(+)
 create mode 100644 LICENSE
 create mode 100644 build/build.sh
 rename {master => shared}/TestJni.class (100%)
 rename {master => shared}/libTestJni.so (100%)
```