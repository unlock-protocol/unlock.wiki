At Unlock, we strongly believe that testing is a full part of writing any kind of code. Pull Requests must include relevant tests when applicable and we will enforce that code coverage only even increases.

Each folder inside of the root covers a different aspect of the application (`smart-contracts` include the solidity code, `unlock-app` includes the nextjs application... etc). Each of these should contain its own complete test suite, along with a command to run the tests (as of January 2019, all of these are written in Javascript, and can be run with `npm run test`).

Additionally, we provide integration tests which are run against a "complete" stack: the nextjs application interfaces with smart-contracts deployed on a local ganache instance, and interacting with a running instance of locksmith (our backend service).

We use travis to run automated tests on every pull requests (and more). The process is highlighted in our [travis.yaml](https://github.com/unlock-protocol/unlock/blob/master/.travis.yml) file. On each run, we first build docker images which are then used to run tests. All tests are run on every push.

We also use eslint and prettier to ensure compliance with style guides and uniformity of code formatting.
