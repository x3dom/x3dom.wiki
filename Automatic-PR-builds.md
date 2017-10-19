Using github it is convenient to fork x3dom and then use the online
editor to work on the code. To test and use the new code, it is
preferable to build the x3dom.js distribution with the manage.py build
script. This step is sometimes a hurdle because it requires cloning to
a local computer, setting up Python, invoking the script and uploading
the results. Before submitting a pull request to the main master
branch, it is also necessary to test the new code, preferably by
building a new x3dom.js .

To help with the building step, I am setting up a special BuildPR
branch on my github X3DOM branch
(https://github.com/andreasplesch/x3dom/tree/BuildPR). The BuildPR
branch is synced with the main master branch and triggers automatic
building of x3dom whenever a PR is received against it. This is all
done on the travis ci service. The build is then deployed to
http://x3dom-builds.surge.sh/latest and http://x3dom-builds.surge.sh/build_x . The
10 most recent builds are kept under build_0 to build_9.
http://x3dom-builds.surge.sh provides a listing of all builds. The commit_xxx and PR_NUMBER_**
files link directly back to Github.

(I may separate out the latest, most recently requested build to its
own domain: x3dom-testing.surge.sh . This would be easy to do.)

It will be useful to try this build service by just retargeting
existing PRs from the main master branch to the andreasplesch/BuildPR
branch. travis and/or github may behave differently when dealing with
PRs from forks other than the owner's. Any feedback and ideas for
improvement are welcome and may be submitted as issues.

PS: it is possible to submit a PR which modifies the build script and
thereby allows uploading of arbitrary content. So you can only really
trust the build results of your own PRs. Using other builds or other
files served from this domain requires the level of trust you would
have when using information from an unknown web site.

also see:
https://github.com/x3dom/x3dom/wiki/Contributing-your-changes