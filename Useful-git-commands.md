### Checkout remote branch
`git checkout -b ashwin-dev origin/ashwin-dev`

### Get latest changes from master
`git checkout master` <br/>
`git pull ` <br/>
`git checkout ashwin-dev` <br/>
`git rebase master`


### Push changes to remote branch
`git push origin ashwin-dev`

### Merge your branch to master and push
`git checkout master` <br/>
`git pull ` <br/>
`git merge ashwin-dev ` <br/>
`git push origin master`
