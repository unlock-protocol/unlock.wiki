Our master branch is automatically deployed to production with a 4 day lag, on Monday, Tuesday, Wednesday and Thursday. 
This means that every day, at 4:30PM, a CI job runs and does the following:
* Checks out master as of 4 days prior,
* Checks out the current production code,
* If the current production code is more recent than master as of 4 days, **do nothing**.
* If, on the other end, our production code is outdated,
* A new pull request is open with the diff against the production branch and a member of the team is assigned to reviewing it,
* Once (and if!) approved, another CI job runs to actually deploy the new production branch code to the production environments.

It is possible to do custom deploys, using the following steps:
1. Check out the code you want to deploy into a new `production-xxx` branch:
```
$ BRANCH="production-$(date +%Y%m%d-%H%M%S)"
$ git checkout -b $BRANCH
```

2. Diff against the current production branch:
```
$ git fetch
$ git reset --soft origin/production
```

3. Commit! Your commit message **MUST** include the string `commit:<sha1>` where `<sha1>` is replaced with the commit from master that you are deploying.
```
$ git commit -m "Custom deploy as for commit:<sha1>" -a --no-verify 
```

4. Push the new branch:
```
git push origin $BRANCH --no-verify
```

5. Open the pull request against the `production` branch (a common mistake would be to open that PR against the master branch...). Assign someone to review the PR (using the template found in `scripts/open-production-pull-request.sh`).

6. Once approved, merge, and wait for CI to run its course!

