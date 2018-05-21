# Introduction

Currently, x3dom.org builds and hosts nightly developer builds of the master branch. In addition, Travis CI constructs builds from andreasplesch/x3dom/master each time there is a new commit. These builds are deployed to https://x3dom-dev.surge.sh .

# Workflow

In order to continuously sync andreasplesch/x3dom/master with x3dom/x3dom/master, we use a Zapier.com zap. This is essentially a web enabled cron job which looks for new commits for x3dom/xdom/master and then creates a new PR to andreasplesch/x3dom/master which is immediately merged.

Then Travis CI recognizes the newly merged commits and runs through the build process defined in .travis.yml . It first clones the repo, then installs a few  packages which are necessary to use the manage.py script for building. After building, Travis downloads previously deployed versions in order to preserve them, adds the newly build version as the latest version and deploys back to surge.sh.

# Future

It would be good to avoid the Zapier route. Directly enabling Travis CI integration on x3dom/x3dom would work best.

Travis also has a cron job feature which could be used to sync instead of Zapier. Github API calls (with curl) on a cron job would check for new commits, create a new PR, and immediately commit. This could happen in an empty syncer branch for efficiency. The commits would then trigger the regular build.

However, the frequency is only daily.

CircleCI is an Travis alternative. It would take a while to learn how to use it but it has more frequent automatic scheduling, apparently unrestricted.
