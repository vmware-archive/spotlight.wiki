Here is an example integration of circle CI with Spotlight

    server url: 'https://circleci.com'
    project: 'neo/KopiRun'
    auth token: <generate a user token>

We currently integrate with Travis, Jenkins and CircleCI

## Travis CI

An authentication token is needed for integrating with Travis CI builds.

To obtain an authentication token for Travis CI, start by [generating a GitHub personal access token](https://github.com/settings/tokens) with the scopes `read:org`, `user:email`, `repo_deployment`, `repo:status` and `write:repo_hook`. Then, call the `/auth/github` GitHub authentication endpoint on Travis CI to [exchange the GitHub token for a Travis token](https://docs.travis-ci.com/api#authentication). The host used for the endpoint should be `api.travis-ci.org` for open-source projects and `api.travis-ci.com` for private projects.

Once the Travis token has been obtained, follow the instructions above to fill in the fields for setting up the Travis CI widget. For example, to set up a widget for the Sinatra project (https://travis-ci.org/sinatra/sinatra), the server URL should be entered as `https://api.travis-ci.org` and the project should be entered as `sinatra/sinatra`. The auth token entered should be the one generated above.