#### Hub Content
```
[hub feed="articles]
[hub articles="123,432"]
```

Displays content from the Hub. Either use `feed` to pull in a collection of content or use `articles`, `announcements`, or `events` to pull in specific items. Use only one option per shortcode.

* **`feed`**: _String_. Display a particular feed from the Hub. Use API syntax; for example: `tags/123/articles` or `events`
* **`announcements`**: _String_. Comma-separated list of announcements IDs
* **`articles`**: _String_. Comma-separated list of article IDs
* **`events`**: _String_. Comma-separated list of event IDs

Additional parameters available when using pulling in feeds:

* **`count`**: _Integer_. Number of items to display


#### Image
`[image id="1234" size="{size}" align="{align}"]`

Displays an image object based on parameters:

* **`size`**: _String_. Image size to display. Available sizes are `thumbnail`, `medium` or `large`
* **`align`**: _String_. How to align the image when inline with text. Available alignments are `left`, `right` and `center`.


#### Quote
`[quote id=1234]`

Displays a quote object.


#### Teaser
`[teaser id="{id}"]` or `[teaser ids="{ids}"]`

Display a teaser or group or teasers.

* **`id`**: _Number_. ID of teaser
* **`ids`**: _String_. Comma-separated list of IDs


#### YouTube Video
`[youtube id=1234]`

Displays a YouTube video.