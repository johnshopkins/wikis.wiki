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

1. In the WordPress theme repo ([machado](https://github.com/johnshopkins/machado) or [wphub](https://github.com/johnshopkins/wphub)), pull all changes from the master branch and create a new branch for your changes (I am using `bugfix` for this example).

  ```bash
  # switch to master branch
  git checkout master
  
  # pull all updates
  git pull origin master

  # create a new branch
  git checkout -b bugfix

  # push this branch to GitHub
  git push origin bugfix
  ```

1. In the base website repo ([jhu.edu](https://github.com/johnshopkins/jhu.edu) or [hub](https://github.com/johnshopkins/hub)), pull all changes from the master branch and create a new branch for your changes. To keep things simple, make it the same name as the branch you just created in the WordPress repo.

  ```bash
  # switch to master branch
  git checkout master
  
  # pull all updates
  git pull --tags origin master

  # create a new branch
  git checkout -b bugfix
  ```

1. Open `composer.json` and find the line where the version of the WordPress theme is defined. For example, in the Hub's composer.json, this is the correct line:

  ```bash
   "johnshopkins/wphub": "dev-master"
  ```

1. Update the branch alias from `dev-master` to `dev-[yourbranch]`. In the case of our example, the line would change to:

  ```bash
  "johnshopkins/wphub": "dev-bugfix"
  ```

1. Update the Wordpress theme package on the main website repo.

  ```bash
  # update the wordpress package
  composer update johnshopkins/[wptheme]

  # add file to the index
  git add .

  # commit the change
  git commit -m "Updated theme"

  # push the new branch
  git push origin [yourbranch]
  ```

1. Switch back to your WordPress theme and start working.


## Deployment

1. Checkout master and pull and changes.

  `git checkout master && git pull --tags origin master`

1. Checkout your branch and merge master into your branch.

  `git checkout [yourbranch] && git merge --no-ff master`

1. Deploy code to staging.

  `cap staging deploy`

1. Check staging for any errors.

1. Checkout master and merge your branch in.

  `git checkout master && git merge --no-ff [yourbranch]`

1. Create tag for release.

  `git tag -a v1.1.1 -m "Version 1.1.1"`

1. Push tag to GitHub.

  `git push --tags origin master`

1. Deploy code to production.

  `cap production deploy`

1. Check production for errors.

1. Update release info on GitHub, if necessary. For example, if you want to give the release a meaningful name.

