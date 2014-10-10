** Checkout remote branch **
git checkout -b ashwin-dev origin/ashwin-dev

** Push changes to remote branch **
git push origin ashwin-dev

** Merge your branch to master and push **
git checkout master
git pull               
git merge ashwin-dev      
git push origin master
