We are documenting our process to organize and prioritize our work using GitHub's tools.

# Projects and Milestones

Our code is organized into [projects](https://github.com/unlock-protocol/unlock/projects) which are roughly mapped by directories inside our monorepo.
Projects do not have end dates but they have [milestones](https://github.com/unlock-protocol/unlock/milestones), which are ways to determine progress on our goals. The milestones are units (and sub-units) of our [roadmap](https://github.com/unlock-protocol/unlock/wiki/Roadmap).  For example, [version 1 is a milestone](https://github.com/unlock-protocol/unlock/milestone/2).

We use 2 weeks sprints to work on "Epics". A Epic is a group of related tasks, such as "User Accounts" or "Integration Tests". The Epics are defined based on user stories for the milestone.
A cycle is a set of 3 2 weeks sprints. The first 2 sprints are dedicated to implementing features toward a release, while the 3rd sprint is dedicated to backlogs and scheduling (post mortem for the cycle and planification of the next cycle).

The epics are made of [issues](https://github.com/unlock-protocol/unlock/issues). These are atomic units of work that need to be completed, and may be bugs or new features (or subsets of new features).

# Labels and Priorities

We also use [labels](https://github.com/unlock-protocol/unlock/labels) as a way to classify tasks and issues using other dimensions. For example, we use P-0, 1, 2, 3 to identify the priority of a given task of issue.

* [P-0](https://github.com/unlock-protocol/unlock/issues?q=is%3Aissue+is%3Aopen+label%3Ap-0): Blocking bugs that we should drop everything to fix.
* [P-1](https://github.com/unlock-protocol/unlock/issues?q=is%3Aissue+is%3Aopen+label%3Ap-1): Bugs that must be fixed before the next release.
* [P-2](https://github.com/unlock-protocol/unlock/issues?q=is%3Aissue+is%3Aopen+label%3Ap-2): Bugs that should be fixed before the next release, time and resources permitting.
* [P-3](https://github.com/unlock-protocol/unlock/issues?q=is%3Aissue+is%3Aopen+label%3Ap-3): Bugs that should be fixed when there's time.

We reach milestones by solving issues based on their priority.

# Task Status

Inside each project, we use kanban boards to identify the state of each task/issue, from "todo" to "done". This allows everyone on the team, and in the community, to easily see which work is in progress.

# Submitting Pull Requests

Each code change is submitted as a pull request (see [contributions](https://github.com/unlock-protocol/unlock/wiki/Getting-Started)). 

# The Road to Production

Once reviewed and approved, the change is merged into our master branch and immediately deployed to our staging environment (smart contracts changes currently need to be manually deployed to rinkeby). Each commit in the `master` branch should be expected to be deployed in production and should hence be "production-grade". 
Some of our projects are actually currently deployed to production with every merge in master (this is the case for locksmith for example).

We currently [automate](https://github.com/unlock-protocol/unlock/blob/master/.circleci/config.yml#L272) the deployments to production on Tuesday at 4:30pm ET. The deployed code is based on the latest commit sent 4 days prior (Friday at 4:30PM). 

If needed, we can also deploy specific versions using [CircleCI's API](https://circleci.com/docs/2.0/build-processing/). TK

Deployments for fixes:
* Fix for a p-0 bug: deployed ASAP, including all previously commits
* Fix for p-1 bug: deployed in the next business day, including all previously commits
* Fix for p-2 and p3: deployed as part of our "regular" deployment schedule.
