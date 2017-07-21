### Newly uploaded images to the Hub are rending as 404s
A server process called _gearmand_ runs a program that syncs images to Akamai, which then allows them to be displayed on the Hub. If this process stops working, images will no longer be synced to Akamai and therefore be rendered as 404s. Follow these steps to fix/troubleshoot:

* Ask editors to temporarily stop uploading images until the problem is solved.
* Sync all images from the production server by running `npm run sync-uploads` from the hub repo.
  * Figure out which images are rendering as 404s:
    * SSH into MTW1: `sshwebuserjhu1`
    * Open the gearman log: `vi /var/www/sites/hubapi/shared/logs/gearman.log`
    * Press `shift + g` to go to the bottom of the log
    * Make a note of the last image successfully synced to Akamai
    * To get out of vi, type `:q + enter`
    * Log into Drupal. Go to Content > Media and find the image that was the last to be successfully synced. Copy the filenames of every image that was uploaded after that image.
  * Sync the images to Akamai:
    * Switch to the hubapi repo and go into the scripts directory: `cd public/factory/scripts/jhu`
    * Open `missed-akamai-files.php`
    * Remove the comment from line 3 (`/*`)
    * Change the user variable on like 5 to your computer user. If you don't know your username, run `echo "$USER"` in the terminal.
    * Remove the files currently in the `$files` array (starts on line 7) and replace them with the files that are currenlty rendering as 404s
    * Save the file and return to terminal.
    * Sync the image with the following command: `php missed-akamai-files.php`. The script will give you feedback as the images are synced.
    * Check the website and make sure images are syncing properly.
    * Remove your changes from the file by running `git checkout -- missed-akamai-files.php`
* Fix the problem
  * Try restarting gearmand and supervisord
    * SSH into MTW1: `sshwebuserjhu1`
    * Run `sudo gearmand restart && sudo service supervisord restart`
    * Watch the gearman log file: `tail -f /var/www/sites/hubapi/shared/logs/gearman.log`
    * Log into Drupal. Go to Content > Media and try to upload a file.
    * Look in the log file -- did the image get synced to Akamai? If so, hooray! If not, I know this sounds weird, but restart gearmand and supervisord another time, wait a couple minutes and then try to upload an image again. Sometimes it take a few minutes for gearman to get back up and running.
    * If images still aren't logging to the gearman file, send a request to webhosting@jhu.edu and let them know gearmand doesn't seem to be working.


### A collection on a page is blank
If a collection on a page is blank (example, the homepage features), it is probabl due to the API timeout issue I have been working on with Akamai. The solution is to clear the cache of that page in Akamai. The fastest way to do this is through Akamai.

1. [Log into Akamai](https://control.akamai.com/homeng/view/main)
2. Go to Publish > Fast Purge
3. Enter the URL of the page you want to clear in the textarea
4. Click "Submit Purge"
5. Wait about 5 seconds and then check out the page on the Hub


### The Hub is redirecting to a weird MailChimp URL
We need to gather data on why this is happening so we can fix it. If this happens, open terminal and run the following command:

```bash
curl -v -L http://hub.jhu.edu > /dev/null
```

Copy and output you receive and send it to webhosting@jhu.edu. Let them know the command you ran and the specific URL to which the Hub is redirecting.