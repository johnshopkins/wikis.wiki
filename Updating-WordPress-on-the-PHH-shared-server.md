### Location of local WordPress instances

| Location on computer  | Local URL                                                                | Location of WordPress | WordPress Login                                                   |
|-----------------------|--------------------------------------------------------------------------|-----------------------|-------------------------------------------------------------------|
| ~/www/10x2020progress | [http://local.10x2020progress.jhu.edu](local.10x2020progress.jhu.edu)    | public_html           | [/wp-admin](http://local.10x2020progress.jhu.edu/wp-admin)        |
| ~/www/accessibility   | [http://local.accessibility.jhu.edu](local.accessibility.jhu.edu)        | public_html/wp        | [/wp/wp-admin](http://local.accessibility.jhu.edu/wp/wp-admin)    |
| ~/www/brand           | [http://local.brand.jhu.edu](local.brand.jhu.edu)                        | public_html/wp        | [/wp/wp-admin](http://local.brand.jhu.edu/wp/wp-admin)            |
| ~/www/gazette         | [http://local.archive.gazette.jhu.edu](local.archive.gazette.jhu.edu)    | public_html           | [/wp-admin](http://local.archive.gazette.jhu.edu/wp-admin)        |
| ~/www/hopkinslocal    | [http://local.hopkinslocal.jhu.edu](local.hopkinslocal.jhu.edu)          | public_html/wp        | [/wp/wp-admin](http://local.hopkinslocal.jhu.edu/wp/wp-admin)     |
| ~/www/magazine        | [http://local.archive.magazine.jhu.edu](local.archive.magazine.jhu.edu)  | public_html           | [/wp-admin](http://local.archive.magazine.jhu.edu/wp-admin)       |
| ~/www/president       | [http://local.president.jhu.edu](local.president.jhu.edu)                | public_html           | [/wp-admin](http://local.president.jhu.edu/wp-admin)              |
| ~/www/releases        | [http://local.releases.jhu.edu](ocal.releases.jhu.edu)                   | public_html           | [/wp-admin](http://local.releases.jhu.edu/wp-admin)               |
| ~/www/umagazinology   | [http://local.umagazinology.jhu.edu](local.umagazinology.jhu.edu)        | public_html           | [/wp-admin](http://local.umagazinology.jhu.edu/wp-admin)          |

### How to upgrade WordPress

#### Upgrade on local

1. Download that latest version of Wordpress from [wordpress.org/download](http://www.wordpress.org/download).
1. Unzip wordpress.zip and delete `wp-content`.
1. Copy all files from the wordpress folder into the local copy of the website's WordPress instance. See above table for location of the WordPress instance.

#### Check for issues on local

1. Log into the back-end of WordPress. See above table for location of the WordPress admin.
1. You may be prompted to update the database.
1. In the admin dashboard, make sure the the WordPress version is the one you expect. Make sure there are no errors.
1. Browse around the website and make there there are no errors.

#### Upgrade on production

1. Copy all WordPress files from the wordpress folder into the production copy of the website's WordPress instance. The location of WordPress will be the same on production as it is on local.

#### Check for issues on production

1. Log into the back-end of WordPress. See above table for location of the WordPress admin.
1. You may be prompted to update the database.
1. In the admin dashboard, make sure the the WordPress version is the one you expect. Make sure there are no errors.
1. Browse around the website and make there there are no errors.