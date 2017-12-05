# Publish a new version

Currently, there's no automation for this task. So, if a new version needs to be published, please folow these steps:

1. Update `version` field in package.json
2. `git commit` and `git push` the latest change to master
3. Add a new git tag corresponding to the `version` field in package.json, prefixed by a `v` and push that tag too.
4. Run `npm publish`
5. Run `docker build .` in the root of the repository
6. Take the resulting image id from step 5. and run the following command: `docker tag [docker image id] sitegeist/gherkin-testcafe:[version from package.json]`
7. Run `docker push`

In order to perform these tasks, you need to be logged in to the npm registry and docker hub. Run these commands to ensure your authentatication:

```sh
npm login
docker login
```
