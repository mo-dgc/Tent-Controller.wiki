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
~/Tent-Controller $ git checkout dev
~/Tent-Controller $ git pull
```

At this point, you would be running the latest and greatest dev branch and would see the changes.  

@TODO: Update restarting services

