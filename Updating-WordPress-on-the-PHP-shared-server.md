### Location of local WordPress instances

| Location on computer  | Local URL                                                                | Location of WordPress | WordPress Login                                                   |
|-----------------------|--------------------------------------------------------------------------|-----------------------|-------------------------------------------------------------------|
| ~/www/magazine        | [local.archive.magazine.jhu.edu](http://local.archive.magazine.jhu.edu)  | public_html           | [/wp-admin](http://local.archive.magazine.jhu.edu/wp-admin)       |
| ~/www/umagazinology   | [local.umagazinology.jhu.edu](http://local.umagazinology.jhu.edu)        | public_html           | [/wp-admin](http://local.umagazinology.jhu.edu/wp-admin)          |

### How to upgrade WordPress

### Sync changes from GitHub

1. Open GitHub Desktop and select the appropriate repository.
1. Click "sync." Any changes that have been pushed to GitHub since you last synced will be downloaded to your computer.

#### Upgrade on local

1. Download that latest version of Wordpress from [wordpress.org/download](http://www.wordpress.org/download).
1. Unzip wordpress.zip and delete `wp-content`.
1. Copy all files from the wordpress folder into the local copy of the website's WordPress instance. See above table for location of the WordPress instance.

#### Check for issues on local

1. Browse around the website and make there there are no errors.
1. Log into the back-end of WordPress. See above table for location of the WordPress admin.
1. You may be prompted to update the database.
1. In the admin dashboard, make sure the the WordPress version is the one you expect. Make sure there are no errors.

#### Upgrade on production

1. Copy all WordPress files from the wordpress folder into the production copy of the website's WordPress instance. The location of WordPress will be relatively the same on production as it is on local.

#### Check for issues on production

1. Browse around the website and make there there are no errors.
1. Log into the back-end of WordPress. See above table for location of the WordPress admin.
1. You may be prompted to update the database.
1. In the admin dashboard, make sure the the WordPress version is the one you expect. Make sure there are no errors.

### Sync changes to GitHub

1. Open GitHub Desktop and select the appropriate repository.
1. Enter a commit message in the "summary" field that says something like "Updated WordPress."
1. Click "Commit to master."
1. Click "sync." This will push your changes to GitHub.