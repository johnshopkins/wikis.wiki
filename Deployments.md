On the day before a deployment, send an email to enterprisewebservices@jhu.edu with the subject line "[Project] deployment - [date]." In this email, describe what changes are included in the deployment. If it's just minor bugfixes, no need to go into more details than "bugfixes."

## Hub

| Deploy Date | Version | Notes |
|-------------|---------|-------|
| 10/18/16 | 2.10.1 | Submit announcement form bugfix |
| 10/20/16 | 2.10.2| Disqus comment count bugfix |
| 11/01/16 | 2.11 | Added rsync module to WP to test on production. Ready to deploy. Waiting for IT to add Gearmand and Supervisord to production |
| 11/03/16 | 2.11.1 | Bugfixes |
| 11/22/16 | 2.12 | Updated uploads sync plugin to use akamai invalidate gearman worker |
| 11/29/16 | 2.13 | Fixed image filename issue. Updated a couple plugins |
| 12/8/16  | 2.14 | Moved the majority of our repo fetching to packagist. Replaced replaced president's photo on for media downloads page and updated CSS for the new row layout. |
| 12/13/16 | 2.14.1 | Fixed GSA bug. Updated secrets with new Akamai apache account. |
| 1/10/17 | 3.0 | Refresh phase 1 (WordPress changes) |
| 1/12/17 | 3.1 | Refresh phase 2 (Front end changes) |
| 1/17/17 | 3.1.1-6 | Various bugfixes on the refresh |
| 1/31/17 | 3.2 | Securing AJAX requests, DB cleanup, twitter, bitly, event headline fix, recent content append fade in |
| 1/31/17 | 3.2.1 | Removed nonce validation -- doesn't work the majority of the time |
| 1/31/17 | 3.2.2 | Recaptcha fix |
| 2/2/17 | 3.3 | Pullquote role styles, added some analytics, removed duplicate social media API requests |
| 2/3/17 | 3.3.1 | Fixed classifieds page |
| 2/7/17 | 3.4 | Updated ACF |
| 2/8/17 | 3.5 | Added comments to end of articles, cache 404s for 10 seconds |
| 2/14/17 | 3.6 | Upgraded twig, comment button at bottom of article, slimmed down publication homepage |
| 2/23/17 | 3.7 | Upgrade to jQuery 3, pagination fix, removal of JavaScript from recent content module |
| 3/2/17 | 3.8 | Minor changes to submit event form and CSS |
| 3/2/17 | 3.9 | Added at work find it fast module in WP admin |
| 3/9/17 | 3.10 | Restored magazine templates, updated WordPress |
| 3/16/17 | 3.11 | Minor changes to accompany changes in the API |
| 3/23/17 | 3.12 | Minor changes to CSS and templates |
| 4/4/17 | 3.14 | To AWS ES |
| 4/11/17 | 3.14.1 | DB backup fix |
| 4/25/17 | 3.15 | Locked libraries to tag, spam detector script |
| 4/27/17 | 3.16 | Updated ACF |
| 4/30/17 | 4.0 | Akamai |
| 5/2/17 | 4.1| Removed lingering 'beta' stuff |
| 5/4/17 | 4.2 | Added logging to http-exchange |
| 5/4/17 | 4.2.1 | Classifieds bugfix |
| 5/8/17 | 4.3 | cURL logging, HTTP worker DI |
| 5/9/17 | 4.4 | Switch from cURL to PHP streams |
| 5/10/17 | 4.5 | Switched back to cURL, logged only requests that resulted in an error |
| 5/12/17 | 4.6 | Merged in QA stuff |
| 5/13/17 | 4.6.1 | Prevented attackers from sending malicious queries to GSA |
| 5/24/17 | 4.6.2 | Minor bugfixes |
| 5/25/17 | 4.6.3 | Shortcode bugfix |
| 5/25/17 | 4.6.4 | Hub alert bugfix |
| 5/30/17 | 4.6.5 | Send back proper headers on not found pages |
| 6/6/17 | 4.7 | New magazine department. GSA collection field |
| 6/8/17 | 4.7.1 | Added magazine dept to contents page |
| 6/13/17 | 4.7.2 | Turned email logging off |
| 6/15/17 | 4.7.3 | Added Hub At Work feed |


## Hub API

| Deploy Date | Version | Notes |
|-------------|---------|-------|
| 10/18/16 | 2.10.1 | og:url bugfix (added trailing slash to match WP) |
| 11/01/16 | 1.8 | Added rsync module to drupal to test on production. Ready to deploy. Waiting for IT to add Gearmand and Supervisord to production |
| 11/10/16 | 1.8.1 | Disallowed 'consumer' user from accessing the body field |
| 11/22/16 | 1.9 | Updated uploads sync plugin to use akamai invalidate gearman worker |
| 12/8/16 | 1.10 | All images are now synced in the background. Modification of robots.txt. Moved the majority of our repo fetching to packagist. Added google webmaster tools verification file. |
| 12/13/16 | 1.11.2 | Updated secrets with new Akamai apache account |
| 1/12/17 | 1.12 | Changes needed for refresh |
| 1/17/17 | 1.13 | Drupal core and modules update |
| 1/17/17 | 1.14 | Addition of content locking module |
| 1/26/17 | 1.15 | Addition of disable field module |
| 1/31/17 | 1.16 | Securing AJAX requests, bitly script, shorturl module |
| 1/31/17 | 1.16.1 | Added short_url to API requests payloads |
| 2/2/17 | 1.17 | Role attribute on pullquote shortcode, removed XML support, announcement email date validation |
| 2/8/17 | 1.18 | Removed duplicate anchor tags around linked image embeds, removed paragraph tags from around all embeds |
| 2/14/17 | 1.19 | Modified shortcode regex to include surrounding <a> and <p> tags |
| 3/9/17 | 1.20 | Added editor info to publication info on articles, added new magazine department |
| 3/16/17 | 1.21 | Removed Resty, misc cleanup, img_shortcode_usage module, markdown parsing of image captions |
| 4/4/17 | 1.22 | To AWS ES |
| 4/11/17 | 1.22.2 | DB backup fix |
| 4/25/17 | 1.23 | Locked libraries to tag |
| 4/30/17 | 2.0 | Akamai |
| 5/2/17 | 2.1| Removed lingering 'beta' stuff |
| 5/12/17 | 2.2 | Merged in QA stuff |
| 5/23/17 | 2.2.1 | Rendered 404 when collection endpoints return no results |
| 5/24/17 | 2.3 | Fixed shorturl module |
| 5/30/17 | 2.3.1 | Fixed bug on terms docs |
| 6/6/17 | 2.4 | Added new department. Removed auto adding atwork channel |


## jhu.edu

| Deploy Date | Version | Notes |
|-------------|---------|-------|
| 10/27/16 | 1.1 | Minor upgrade to rsync plugin. Updated shared js, scss, and fonts libraries to v1.0. Does not need to deploy immediately as the code does not add any functionality to production |
| 10/27/16 | 1.1.1 | Fixed security bug https://github.com/johnshopkins/jhu.edu/issues/41 |
| 11/03/16 | 1.1.2 | Changed ISIS to SIS https://github.com/johnshopkins/jhu.edu/issues/83 |
| 11/22/16 | 1.2 | Updated uploads sync plugin to use akamai invalidate gearman worker |
| 12/2/16 | 1.3 | Moved the majority of our repo fetching to packagist. Fixed SASS math evaluation bug |
| 12/13/16 | 1.3.1 | Updated secrets with new Akamai apache account |
| 1/25/17 | 1.4 | Swapped Resty library for Guzzle |
| 3/2/17 | 1.5 | Backend cleanup |
| 3/7/17 | 1.5.1 | Guzzle, no HTTPS on orign-beta1 bugfix |
| 3/9/17 | 1.6 | Updated WordPress |
| 3/16/17| 1.7 | Content type audit, removed elasticsearch results from search page sidebar, fixed GSA search pagination |
| 4/4/17 | 1.8 | To AWS ES |
| 4/11/17 | 1.8.3 | DB backup fix |
| 4/13/17 | 1.8.4 | Event date bugfix |
| 4/18/17 | 1.9 | Accessibility |
| 4/19/17 | 1.9.1 | Accessibility bugfix (some css missing) |
| 4/20/17 | 1.9.2 | Accessibility bugfix (missing .visuallyhidden class) |
| 4/25/17 | 1.10 | Locked libraries to tag |
| 5/1/17 | 1.10.1 | Bugfix |
| 5/4/17 | 1.11 | Added logging to http-exchange |
| 5/10/17 | 1.12 | Updated http-exchange for more detailed logging |
| 5/16/17 | 1.13 | Merged in QA stuff |
| 5/18/17 | 1.14 | Code cleanup |
| 5/18/17 | 1.14.1 | Code cleanup |
| 5/25/17 | 1.15 | Converted news & events page to ACF |
| 6/1/17 | 1.16 | Removed club explorer |
| 6/1/17 | 1.17 | Embed images instead of lazyloading them |
| 6/1/17 | 1.17.1 | Image in block in sidebar bugfix |
| 6/6/17 | 1.18 | Removed template switching via "layout" field in favor of template field |
| 6/8/17 | 1.18.1 | Embeded style bugfix. Added log for PHP warning |
| 6/8/17 | 1.19 | Updated color picker to include contrast values |
| 6/15/17 | 1.20 | Accessibility, some API refactoring |
| 6/15/17 | 1.20.1 | Bugfix |
| 6/15/17 | 1.20.2 | Removed legacy stuff from API refactoring necessary for the transition |