### Location of local WordPress instances

| Location on computer  | Local URL                                                                | Location of WordPress | WordPress Login                                                   |
|-----------------------|--------------------------------------------------------------------------|-----------------------|-------------------------------------------------------------------|
| ~/www/10x2020progress | [local.10x2020progress.jhu.edu](http://local.10x2020progress.jhu.edu)    | public_html           | [/wp-admin](http://local.10x2020progress.jhu.edu/wp-admin)        |
| ~/www/accessibility   | [local.accessibility.jhu.edu](http://local.accessibility.jhu.edu)        | public_html/wp        | [/wp/wp-admin](http://local.accessibility.jhu.edu/wp/wp-admin)    |
| ~/www/brand           | [local.brand.jhu.edu](http://local.brand.jhu.edu)                        | public_html/wp        | [/wp/wp-admin](http://local.brand.jhu.edu/wp/wp-admin)            |
| ~/www/community       | [local.community.jhu.edu](http://local.community.jhu.edu)                | public_html           | [/wp-admin](http://local.community.jhu.edu/wp-admin)              |
| ~/www/diversity       | [local.diversity.jhu.edu](http://local.diversity.jhu.edu)                | public_html           | [/wp-admin](http://local.diversity.jhu.edu/wp-admin)              |
| ~/www/gazette         | [local.archive.gazette.jhu.edu](http://local.archive.gazette.jhu.edu)    | public_html           | [/wp-admin](http://local.archive.gazette.jhu.edu/wp-admin)        |
| ~/www/hopkinslocal    | [local.hopkinslocal.jhu.edu](http://local.hopkinslocal.jhu.edu)          | public_html/wp        | [/wp/wp-admin](http://local.hopkinslocal.jhu.edu/wp/wp-admin)     |
| ~/www/magazine        | [local.archive.magazine.jhu.edu](http://local.archive.magazine.jhu.edu)  | public_html           | [/wp-admin](http://local.archive.magazine.jhu.edu/wp-admin)       |
| ~/www/president       | [local.president.jhu.edu](http://local.president.jhu.edu)                | public_html           | [/wp-admin](http://local.president.jhu.edu/wp-admin)              |
| ~/www/releases        | [local.releases.jhu.edu](http://local.releases.jhu.edu)                  | public_html           | [/wp-admin](http://local.releases.jhu.edu/wp-admin)               |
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