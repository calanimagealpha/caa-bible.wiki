Updating the CAA / Anime Destiny websites is a fairly straightforward process.

* This guide assumes you are familiar with [git](https://rogerdudler.github.io/git-guide/).  Please read the linked guide if you are not familiar.

* Clone the website you wish to work on.
```
git clone https://github.com/calanimagealpha/calanimagealpha.com
cd calanimagealpha.com
# make sure to leave the username as git
# for AD website, change calanimagealpha.com to calanimedestiny.com:
```
* Make some changes and commit them

* Push your changes and pull into ocf web
```
git push origin master
ssh animage@tsunami.ocf.berkeley.edu
cd public_html
git pull
# change animage to animedestiny for ad website
```

Weekly Konshuu changes:
After Game Night, update Konshuu on the website.
1. Download the finalized pdf of Volume __, Issue __. Name it whatever the issue # is. For instance, Volume 50 Issue 1's pdf should be 1.pdf.
2. Place the pdf in the respective Volume folder. If the volume folder has not been created, create it.
3. Go to calanimagealpha.com/konshuu/index.html
4. There will be a comment titled "Add NEW Konshuu Here!". Add this line of code, where the volume # and issue # are given as examples: `<button onclick="renderPdf(this, '46/1.pdf')">Volume 46 Issue 1</button>`
5. Push your changes and check https://calanimagealpha.com/konshuu/ if it worked.
```
#follow code block above
```



Change the volume # and issue # to fit your situation. ex: for Volume 50, Issue 1, it will be '50/1.pdf' and Volume 50 Issue 1