To push for first time : 
```bash
pavl@pavl-machine:/home/twisted/GradleProjects/DummyJni$ git init
Reinitialized existing Git repository in /home/twisted/GradleProjects/DummyJni/.git/
pavl@pavl-machine:/home/twisted/GradleProjects/DummyJni$ git add .
pavl@pavl-machine:/home/twisted/GradleProjects/DummyJni$ git commit -m 'Test master'
[main 86e9783] Test master
 3 files changed, 1 insertion(+), 1 deletion(-)
 rename TestJni.class => master/TestJni.class (100%)
 rename libTestJni.so => master/libTestJni.so (100%)
pavl@pavl-machine:/home/twisted/GradleProjects/DummyJni$ 
git push --set-upstream https://github.com/Google-Developers-Sohag/Github-Training.git master
Username for 'https://github.com': 
Password for 'https://scrappers.tm@gmail.com@github.com': 
Counting objects: 7, done.
Delta compression using up to 4 threads.
Compressing objects: 100% (7/7), done.
Writing objects: 100% (7/7), 3.48 KiB | 712.00 KiB/s, done.
Total 7 (delta 0), reused 0 (delta 0)
To https://github.com/Google-Developers-Sohag/Github-Training.git
 * [new branch]      master -> master
Branch 'master' set up to track remote branch 'master' 
from 'https://github.com/Google-Developers-Sohag/Github-Training.git'.
```

1) git init -> initializes github for this package.
2) git add . -> adds a folder to attach to the next commit, in this case `.` is the current directory.
3) git commit -m 'Message' -> commits the added directories/files.
4) git push --set-upstream https://github.com/Organization/REPO-NAME BRANCH -> pushes the changes on a branch.