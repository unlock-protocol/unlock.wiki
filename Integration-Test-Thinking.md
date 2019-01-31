Currently we have have a decent amount of unit test coverage for most of Unlock's components, and some integration tests as well. With the recent release of our [v0](https://github.com/unlock-protocol/unlock/tree/v0), we'd like provide emphasis around integration testing that provides coverage over functionality that we have highlighted as being necessary for a wider release of the software.

These tests cover how the application works, as opposed to how it is implemented. In the sake of time, we will not be covering the aesthetics of the pages, scenes, etc but they should probably be addressed in the near term future.

**Examples of items to be covered are the following:**

* Is the dashboard accessible from the home page?
* Is a warning displayed when a wallet is unavailable?

This should provide us with a high signal way to ensure that the software does indeed implement the required functionality for each phase; underlying code may not be well tested but will aid in helping to track down the source of issues related to broken features.

A few items that are not immediate concerns but should be addressed as we start to implement our suite of integration tests; unlock-app (the platform) has a number of dependencies, that can and probably should be isolated in an attempt to provide stability to the platform as we "move faster" increasing the number of features available in the platform.
