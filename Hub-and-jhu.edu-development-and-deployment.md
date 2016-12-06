## New strategy?

- Creating issues
    - Issues are action items
    - Bugs should automatically go into GitHub
    - For less defined issues (like new features, redesigns, etc…), these should be posting in the “Q.” When the issue is more ironed out and specific, those issues can be put into GitHub.
- Planning
    - Plan out each release using GitHub milestones and issues
- Development
    - __master__ — what is on production
    - __develop__ — new code that has been thoroughly tested on staging and is ready for merge into master and deployment. This is the staging area for the next deploy.
    - __individual change branches__ — can be named whatever a developer wants. This is where a developer develops the new feature.
- Validation
    - Ensure that the code works as expected
    - Validation should not be performed by the person who coded it
- Deployment
    - Tuesday and Thursday
    - Deploy in the morning
    - Tag the release and publish a summary of changes in each release.



## Development

1. Pull all changes from the develop branch and create a new branch for your changes. If you are working on a bugfix, base your branch off the master branch.

  ```bash
  # regular development
  git checkout develop
  git pull --tags origin develop
  git checkout -b new-feature

  # bugfix
  git checkout master
  git pull --tags origin master
  git checkout -b bugfix
  ```

1. Deploy code to staging for testing.

  `cap staging deploy`

1. When your changes are ready and tested, merge your changes into develop.

  ```bash
  git checkout develop
  git pull origin develop
  git merge --no-ff new-feature
  git push origin develop
  ```


## Deployment

1. Checkout master, pull any changes and merge develop in.

  ```
  git checkout master
  git pull origin master
  git merge --no-ff develop
  ```

1. Create tag for release.

  ```
  git tag -a v1.1.1 -m "Version 1.1.1"
  ```

1. Push tag to GitHub.

  ```
  git push --tags origin master
  ```

1. Deploy code to production.

  ```
  cap production deploy
  ```

1. Check production for errors.

1. Update release info on GitHub, if necessary. For example, if you want to give the release a meaningful name.

