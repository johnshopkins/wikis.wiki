When you are ready to deploy to production:

1. **Checkout master and pull and changes.**

  `git checkout master && git pull --tags origin master`

1. **Checkout your branch and merge master into your branch.**

  `git checkout [yourbranch] && git merge --no-ff master`

1. **Deploy code to staging.**

  `cap staging deploy`

1. **Check staging for any errors.**

1. **Checkout master and merge your branch in.**

  `git checkout master && git merge --no-ff [yourbranch]`

1. **Create tag for release.**

  `git tag -a v1.1.1 -m "Version 1.1.1"`

1. **Push tag to GitHub.**

  `git push --tags origin master`

1. **Deploy code to production.**

  `cap production deploy`

1. **Check production for errors.**

1. **Update release info on GitHub, if necessary.** For example, if you want to give the release a meaningful name.

