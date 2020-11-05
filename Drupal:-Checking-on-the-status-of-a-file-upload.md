## Background

When files are uploaded to Drupal, the file is first uploaded to our server. If the file you uploaded happens to be an image, Drupal then creates a little over 30 different crop sizes based on that image. When Drupal completes its process, the original file and its derived crops, if any, are uploaded to our content delivery network (CDN), called Akamai. This process can be time-consuming; therefore, the process of uploading files to Akamai is handled by a background job on the server, which allows you to do other things while the files are being uploaded.

__Until a file and its associated crops, if any, are uploaded to Akamai, you should not use that file in production.__ To help you understand when it is safe to use a file, each file has a sync status you can check.

## Media library

When you go to the [Media Library in Drupal](https://dpadmin.api.hub.jhu.edu/factory/admin/content/file), you can either view the uploads in list or thumbnail view. When checking on the sync status of files, please use the list view.

### List view

![Screen Shot 2020-11-05 at 3 07 03 PM](https://user-images.githubusercontent.com/1202305/98291089-91f19f80-1f78-11eb-8f8b-b65d26fd8736.png)
 
In the list view, you will see a column called “Synced,” which lets you know if all files associated with that individual file have been uploaded to Akamai. The meaning of each status icon is as follows:

* ![Screen Shot 2020-11-05 at 3 04 28 PM](https://user-images.githubusercontent.com/1202305/98290991-6ec6f000-1f78-11eb-9f91-d67a69e243dc.png) All files successfully uploaded
* ![Screen Shot 2020-11-05 at 3 05 58 PM](https://user-images.githubusercontent.com/1202305/98290995-6f5f8680-1f78-11eb-92ca-56a016fe626c.png) There are files still in the process of being uploaded
* ![Screen Shot 2020-11-05 at 3 05 42 PM](https://user-images.githubusercontent.com/1202305/98290993-6f5f8680-1f78-11eb-9084-6af1d234174f.png) Something went wrong with one or more uploads

To address an error or to see the details of all upload jobs associated with a single file, click on the icon, which will take you to the [individual file page](#individual-file-page).

_Note: the status of each file will not update automatically. Refresh the page to get an update._

## Individual file page

The individual file page can be viewed by clicking on "Edit" in the Operations column in the Media library. From this page, click on the "Sync Staus" tab to see a table displaying the status of each file upload:

![Screen Shot 2020-11-05 at 3 18 28 PM](https://user-images.githubusercontent.com/1202305/98292106-2a3c5400-1f7a-11eb-8b54-30c501096e35.png)


The status icons here are the same as those on Media Library page.

### Handling errors

If you upload an image and notice that a certain crop size failed to upload to Akamai, the row in the table that represents that crop will look similar to this:

![Screen Shot 2020-11-05 at 3 30 05 PM](https://user-images.githubusercontent.com/1202305/98293119-c9158000-1f7b-11eb-9454-c4e247f50ee1.png)

In a case like this, click the “Rerun” button to try running the job again. 99% of the time, this second job will succeed. After a minute or so, refresh the page to see how the second job performed. If successful, you will see the original job grayed out and the second job completely successfully:

![Screen Shot 2020-11-05 at 3 30 51 PM](https://user-images.githubusercontent.com/1202305/98293185-e4808b00-1f7b-11eb-9345-fc5d0177e94d.png)

However, if the second job fails, it likely means either Akamai’s upload service is down or there is a bug in the code. __Please let the web team know if a reran job job fails.__

_Note: the status of each crop will not update automatically, so refresh the page to see if the rerunning of the job worked._




