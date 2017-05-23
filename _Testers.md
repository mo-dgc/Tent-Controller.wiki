For those of you doing testing of this with me, do the following after you go through the installation.

```shell
~ $ cd gtmcs
~/gtmcs $ rm -rf www
~/gtmcs $ ln -s ../Tent-Controller/www
~/gtmcs $ rm -rf bin
~/gtmcs $ ln -s ../Tent-Controller/bin
~/gtmcs $ cd ../Tent-Controller
~/Tent-Controlle $ ln -s ../gtmcs/gtmcs.db
```

That should get you ready to do any pulls from dev or testing branches.

Example of switching to dev branch and pulling latest and greatest:
```shell
~ $ cd Tent-Controller
~ $ git checkout dev
Switched to branch 'dev'
Your branch is behind 'origin/dev' by 6 commits, and can be fast-forwarded.
  (use "git pull" to update your local branch)
~/Tent-Controller $ git pull
remote: Counting objects: 6, done.
remote: Compressing objects: 100% (3/3), done.
remote: Total 6 (delta 3), reused 6 (delta 3), pack-reused 0
Unpacking objects: 100% (6/6), done.
From https://github.com/mo-dgc/Tent-Controller
   1fdc3a4..3c12469  dev        -> origin/dev
Updating 1fdc3a4..3c12469
Fast-forward
 www/dashboard/dashboard.css |  76 +++++++-----------------------------------
 www/dashboard/index.php     | 239 ++++++++++++++++++++++++++++++++++++++++++++++++++++++++++------------------------------------------------------------------------
 2 files changed, 118 insertions(+), 197 deletions(-)
```

At this point, you would be running the latest and greatest dev branch and would see the changes.  

@TODO: Update restarting services

