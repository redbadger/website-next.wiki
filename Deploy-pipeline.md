The idea is to eventually standardise release pipelines of `website-next`, `badger brain` and `react.london`.

1. Commits on branches are always built on CI, tests are run and Docker image is created (but not deployed).
2. Branches can have Heroku preview apps enabled for easy review
3. Once PR is merged into `master`, CI build is run, Docker image is created, uploaded to ECR and deployed to EB staging.
4. Deploy to live should use exactly the same Docker image that is currently deployed on staging.
5. In order to track live deploys we will [generate](https://github.com/skywinder/github-changelog-generator) changelog and push it to `master`.
6. We could have a Slack bot command or a Big Red Button (tm) to deploy current staging to live.