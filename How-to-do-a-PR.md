![image](https://user-images.githubusercontent.com/60224159/169114621-bd1fcc21-8272-4f56-b2ed-5f707b37c095.png)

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

![image](https://user-images.githubusercontent.com/60224159/169115221-26ba5366-085c-47b0-83c9-bac48aee3418.png)

![image](https://user-images.githubusercontent.com/60224159/169115578-74237a5a-7761-4d30-aa2d-4cfd9f0e97db.png)
