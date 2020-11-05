## Background

When files are uploaded to WordPress, the file is first uploaded to our server. If the file you uploaded happens to be an image, WordPress then creates a little over 20 different crop sizes based on that image. When WordPress completes its process, the original file and its derived crops, if any, are uploaded to our content delivery network (CDN), called Akamai. This process can be time-consuming; therefore, the process of uploading files to Akamai is handled by a background job on the server, which allows you to do other things while the files are being uploaded.

__Until a file and its associated crops, if any, are uploaded to Akamai, you should not use that file in production.__ To help you understand when it is safe to use a file, each file has a sync status you can check.

## Media library

When you go to the Media Library in WordPress, you can either view the uploads in list or thumbnail view. Let’s start with the list view, which is the best view to use when checking on the sync status of files.

### List view

![media](https://user-images.githubusercontent.com/1202305/98287094-e09c3b00-1f72-11eb-8003-ca423685015e.png)
 
In the list view, you will see a column called “Sync Status,” which lets you know if all files associated with that individual file have been uploaded to Akamai. The meaning of each status icon is as follows:

* ![Screen Shot 2020-11-05 at 2 11 42 PM](https://user-images.githubusercontent.com/1202305/98285833-1e985f80-1f71-11eb-82a6-ba9c8f79c96b.png) All files successfully uploaded
* ![Screen Shot 2020-11-05 at 2 13 30 PM](https://user-images.githubusercontent.com/1202305/98285836-1f30f600-1f71-11eb-9804-d1b3d8cfe0bf.png) There are files still in the process of being uploaded
* ![Screen Shot 2020-11-05 at 2 12 54 PM](https://user-images.githubusercontent.com/1202305/98285835-1f30f600-1f71-11eb-828e-af177255cb10.png) Something went wrong with one or more uploads

To address an error or to see the details of all upload jobs associated with a single file, click on the "See details" link, which will take you to the [individual file page](#individual-file-page).

_Note: the status of each file will not update automatically. Refresh the page to get an update._


### Thumbnail view

![Screen Shot 2020-11-05 at 1 36 27 PM](https://user-images.githubusercontent.com/1202305/98288040-3d4c2580-1f74-11eb-8b3c-e81f230f9590.png)

In the thumbnail view of the media library, while a file is uploading to our server, WordPress gives you feedback about its progress with a progress bar. After the file has uploaded to WordPress, the original and its derived crops, if any, are then uploaded to Akamai. During this process, the file thumbnail will display a message letting you know the files are currently being uploaded to Akamai.

_Note: the status of each file will not update automatically. Refresh the page to get an update._

## Individual file page

The individual file page can be viewed by:

* In list view, click on the title of the file or the "See details" link in the "Sync Status" column.
* In thumbnail view, click on the thumbnail of the file, which will open a modal. Scroll down to "File Sync Status" and click on the "See details" link.

On this page, there is a table labeled "File sync status" that will show you the status of each file upload:

![Screen Shot 2020-11-05 at 2 20 59 PM](https://user-images.githubusercontent.com/1202305/98286517-21478480-1f72-11eb-9891-132cbbf2a98e.png)

The status icons here are the same as those on Media Library page.

### Handling errors

If you upload an image and notice that a certain crop size failed to upload to Akamai, the row in the table that represents that crop will look similar to this:

![Screen Shot 2020-11-05 at 2 56 05 PM](https://user-images.githubusercontent.com/1202305/98290030-0aeff780-1f77-11eb-968c-7a51b88318f9.png)

In a case like this, click the “Rerun job” button to try running the job again. 99% of the time, this second job will succeed. After a minute or so, refresh the page to see how the second job performed. If successful, you will see the original job grayed out and the second job completely successfully:

![Screen Shot 2020-11-05 at 2 58 42 PM](https://user-images.githubusercontent.com/1202305/98290243-66ba8080-1f77-11eb-8061-9258afcdaa11.png)

However, if the second job fails, it likely means either Akamai’s upload service is down or there is a bug in the code. __Please let the web team know if a reran job job fails.__

_Note: the status of each crop will not update automatically, so refresh the page to see if the rerunning of the job worked._
