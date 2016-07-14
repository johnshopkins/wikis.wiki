## Development

1. In the WordPress theme repo ([machado](https://github.com/johnshopkins/machado) or [wphub](https://github.com/johnshopkins/wphub)), create a new branch based on the master branch. For example, if you are working on a bug fix, create a `bugfix` branch:

  ```bash
  # switch to master branch
  git checkout master
  
  # fetch all updates
  git pull --tags origin master

  # create a new branch
  git checkout -b bugfix

  ## push this branch to GitHub
  git push origin bugfix
  ```

1. In the base website repo ([jhu.edu](https://github.com/johnshopkins/jhu.edu) or [hub](https://github.com/johnshopkins/hub)), create a new branch based on the master branch. To keep things simple, make it the same name as the new branch on the WordPress repo.

  ```bash
  # switch to master branch
  git checkout master
  
  # fetch all updates
  git pull --tags origin master

  # create a new branch
  git checkout -b bugfix
  ```

1. Open `composer.json` and find the line where the version of the WordPress theme is defined. For example, in the Hub's composer.json, this is the correct line:

  ```
   "johnshopkins/wphub": "dev-master"
  ```

1. Update the branch alias being used from `dev-master` to `dev-[yourbranch]`. In the case of our example, the line would change to:

  ```
  "johnshopkins/wphub": "dev-bugfix"
  ``

1. Update the Wordpress branch on the main website repo.

  ```
  # update the wordpress package
  composer update johnshopkins/[wptheme]

  # add file to the index
  git add composer.lock

  # commit the change
  git commit -m "Updated theme"

  # push the new branch
  git push origin [yourbranch]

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

