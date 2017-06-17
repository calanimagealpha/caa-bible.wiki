Updating the CAA / Anime Destiny websites is a fairly straightforward process.

* This guide assumes you are familiar with [git](https://rogerdudler.github.io/git-guide/).  Please read the linked guide if you are not familiar.

* Generate an ssh keypair and send the public key to the current [webmaster](Webmasters).  Ask your webmaster if you need help with this.

* Clone the website you wish to work on and add the live remote
```
git clone https://github.com/calanimagealpha/calanimagealpha.com
cd calanimagealpha.com
git remote add live ssh://git@calanimagealpha.com:/srv/www/calanimagealpha.com
git remote add staging ssh://git@calanimagealpha.com:/srv/www/staging.calanimagealpha.com
# make sure to leave the username as git
# for AD website, change calanimagealpha.com to calanimedestiny.com:
git remote add live ssh://git@calanimagealpha.com:/srv/www/calanimedestiny.com
git remote add staging ssh://git@calanimagealpha.com:/srv/www/staging.calanimedestiny.com
```
* Make some changes and commit them

* Push your changes
```
git push origin master
git push live master
```
