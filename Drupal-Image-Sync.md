When an image is uploaded to Drupal, 30 crop sizes are created from that single image and then synced up to Akamai via a background server job. Every once in a while, one of these crop sizes will fail to sync. Previously, there was not a way to rerun a failed job, but now there is!

On the [files content page](https://dpadmin.api.hub.jhu.edu/factory/admin/content/file), each uploaded file has a Synced status (last column):

<img width="1101" alt="files" src="https://user-images.githubusercontent.com/1202305/83657022-4a608500-a58e-11ea-9c18-342c49bcd586.png">

There are three potential statuses:

* ![throbber-active](https://user-images.githubusercontent.com/1202305/83657280-a62b0e00-a58e-11ea-9a74-0a164bfa60f5.gif) this image is actively syncing to Akamai
* ![message-16-warning](https://user-images.githubusercontent.com/1202305/83657281-a62b0e00-a58e-11ea-9b6b-aa2678e58a20.png) at least one image encountered an error while syncing
* ![message-16-ok](https://user-images.githubusercontent.com/1202305/83657291-a75c3b00-a58e-11ea-8a7b-4398b106e98b.png) all crop sizes successfully synced

When presented with the warning icon ![message-16-warning](https://user-images.githubusercontent.com/1202305/83657281-a62b0e00-a58e-11ea-9b6b-aa2678e58a20.png), click on the icon to see the status of each crop size belonging to that image. Scroll down the table until you find the warning icon again:

<img width="1083" alt="rerun" src="https://user-images.githubusercontent.com/1202305/83657633-18035780-a58f-11ea-8755-c45e2842083e.png">

From the data in the table, we can tell that the soft_crop_2000 crop size failed to sync to Akamai. From here, we can rerun the sync job by clicking on the "Rerun" button. The button will change to a loading icon, but you will need to refresh the page to check up on the status. _Note: auto-refreshing will come in a later version of this module._

When the new job is complete, you will see the new job listed and the old job grayed out:

<img width="1084" alt="rerun-success" src="https://user-images.githubusercontent.com/1202305/83657950-8e07be80-a58f-11ea-8d0f-46da1348d714.png">

If the new job also failed, there may be a more serious problem. If you have access to Sentry, you can click on "View in Sentry" for more detailed error logging.
