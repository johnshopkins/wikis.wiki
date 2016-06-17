#### Button
`[button id=1234]`

Displays a button object.

#### Feed

`[feed url="{feed_url}" empty="{empty_text}"]`

Displays an RSS feed.

* **`feed_url`**: _String_. Full URL of the RSS feed.
* **`empty_text`**: _String. Text to display if the feed is empty.

#### Image
`[image id="1234" size="{size}" align="{align}"]`

Displays an image object based on parameters:

* **`size`**: _String_. Image size to display. Available sizes are `small`, `medium` or `large`
* **`align`**: _String. How to align the image when inline with text. Available alignments are `left` and `right`.

#### Map
`[map id=1234 modal=true linkText="click here to open the map"]`

Displays a map object based on parameters:

* **`id`** : _Number_. ID of map to display.
* **`modal`** : _Boolean_. If true, displays a link (see linkText or linkImage) that triggers a modal containing the map.
* **`linkText`** : _String_. Text to display as link to modal.
* **`linkImage `** : _String_. ID of image to display as link to modal.
* **`size`**: _String_. Image size to display. Available sizes are `small`, `medium`, and `large`

#### Quote
`[quote id=1234]`

Displays a quote obejct.

#### Searchbox
`[searchbox type="{type}"]`

Displays a searchbox. Note: since a searchbox is not a content type, the only way to get a searchbox in a related content area (ex: aside) is to include the shortcode in a block and assign the block to the related content area.

* **`type`** : Options are: `gsa`, `club`, `field_of_study`, and `people`.

#### Teaser
`[teaser id=1234]`

Displays a teaser object.

#### YouTube Video
`[youtube id=1234]`

Displays a YouTube video. Cannot be displayed in the aside.