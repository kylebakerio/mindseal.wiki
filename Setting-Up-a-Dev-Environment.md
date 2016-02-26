    fork this repo.
    git clone <your fork of the repo>
    npm install
    nodemon server.js

You can now access the site on localhost:6060

There is no local db instance; for now, local sites interface directly with the production mongolabs db. (eventually, we'd like a staging db as well. It's on the waffle.)

To connect to it, you will need a db connection string. You'll need to request access from finetype. If approved, you will get a connection string, which you will paste into a file you create in the `mindseal/server/models` folder with the name `mongolabCredentials.js`. This file is listed in your `.gitignore`, so it will not be committed. **MAKE SURE IT STAYS THAT WAY**.

The process for contributing is to fork this repo, clone it locally, and then to create a feature branch, following the name convention `githubusername_MM-DD-YYYY_feature-description`. 

When you're ready to contribute it you should:
* Pull THIS repo's develop branch into your local develop branch to make sure it is up to date
* then, `git checkout develop`
* then, `git merge <feature-branch>` into your develop branch.
* handle merge conflicts, if any.
* then submit your pull request.