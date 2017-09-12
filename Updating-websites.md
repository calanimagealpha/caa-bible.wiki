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

Weekly Konshuu changes:
After Game Night, update Konshuu on the website.
1. Download the finalized pdf of Volume __, Issue __. Name it whatever the issue # is. For instance, Volume 50 Issue 1's pdf should be 1.pdf.
2. Place the pdf in the respective Volume folder. If the volume folder has not been created, create it.
3. Go to calanimagealpha.com/konshuu/index.html
4. There will be a comment titled "Add NEW Konshuu Here!". Add this line of code, where the volume # and issue # are given as examples: `<button onclick="renderPdf(this, '46/1.pdf')">Volume 46 Issue 1</button>`
5. Push your changes and check https://calanimagealpha.com/konshuu/ if it worked.
```
git push origin master
git push live master
```



Change the volume # and issue # to fit your situation. ex: for Volume 50, Issue 1, it will be '50/1.pdf' and Volume 50 Issue 1