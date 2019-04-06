Each application uses environment variables for configuration.

We want to be able to conveniently run application in development without requiring the developer to set environment variables manually, while still ensuring that we do not run the application in staging or production with the wrong variables.

Each application can "hard code" the default "dev" version of these environment variables, but for other environments, the application should run be getting them from the environment itself.

For example, the unlock-app needs the `PAYWALL_URL` to be set in order to run:
* The unlock-app can hard-code a value for it which will be used in the `dev` environment. (for example `http://0.0.0.0:3001`).
* For any other environment (passed as `UNLOCK_ENV`, which defaults to `dev`), the application should fail to deploy or start when any variable is missing. This way we cannot have an application which runs with the wrong (default) environment variables in staging or production environment.
* The environment variables are passed to the environment through docker when needed.

In CI, we use the environment set by our continuous integration tool. The script which run directly in the CI environment have access to these variables and can use them. The script which are running inside docker are selectively passing these environment variables to the running docker containers. See `tests.sh` or `deploy.sh` for details on how this works.
Finally, some scripts can override the environment variables with custom values such as in `integration-tests.sh`.

We should not set environment variables in any other place.
