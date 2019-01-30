We are documenting our process to organize and prioritize our work using GitHub's tools.

# Projects and Milestones

Work is organized into [projects](https://github.com/unlock-protocol/unlock/projects) (sometimes called [**epics**](https://en.wikipedia.org/wiki/User_story#Relationship_and_Usage_of_User_Stories_to_Epics,_Themes,_Initiatives)). These are large sets of related work. For example, [our paywall app is a project](https://github.com/unlock-protocol/unlock/projects/6).

Projects do not have end dates but they have [milestones](https://github.com/unlock-protocol/unlock/milestones), which are ways to determine progress on our goals. The milestones are units (and sub-units) of our [roadmap](https://github.com/unlock-protocol/unlock/wiki/Roadmap). For example, [version 1 is a milestone](https://github.com/unlock-protocol/unlock/milestone/2).

In turn, projects contain [issues](https://github.com/unlock-protocol/unlock/issues). These are atomic units of work that need to be completed, and may be bugs or new features (or subsets of new features).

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

We automate deployments to production using tag releases inside git. This is currently manual and we expect to release code that has been "staging" for at least a couple of days. However, in some rare cases we may have to deploy code to production which has just been added to master. This is mostly the case for fixes.

Deployments for Fixes:
* Fix for a p-0 bug: deployed ASAP, including all previously commits
* Fix for p-1 bug: deployed in the next business day, including all previously commits
* Fix for p-2 and p3: deployed as part of our "regular" deployment schedule.

For extreme cases, we may have to `reset` the master branch to an earlier commit but this should be considered as a last resort approach.