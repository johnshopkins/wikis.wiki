#### Iframe
`[iframe width="{width}" height="{height}" src="{url}"]`

Displays an iFrame. Parameters can be [any valid iFrame parameter](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/iframe).


#### Image
`[img id="1234" size="{size}" align="{align}"]`

Displays an image object based on parameters:

* **`size`**: _String_. Image size to display. Available sizes are `thumbnail`, `medium`, `large`
* **`align`**: _String_. How to align the image when inline with text. Available alignments are `left` and `right`.


#### Publication archives
`[pubarchives publication="{publication}"]`

Display the archives of either the gazette or magazine.

* **`publication`**: _String_. `gazette` or `magazine`


#### Searchbox
`[searchbox collection="{collection}"]`

Display a searchbox to search a given facet.

* **`collection`**: _String_. `atwork`, `events`, `faculty_experts`, `gazette`, or `johns_hopkins_magazine`


#### Subscribe
`[subscribe to="{to}"]`

Display a subscribe form.

* **`to`**: _String_. `digitalmagazine` or `hubemail`


#### Teaser
`[teaser id="{id}"]` or `[teaser ids="{ids}"]`

Display a teaser or group or teasers. These pull from the WP teaser content type and not directly from the Hub article ID. 

* **`id`**: _Number_. ID of teaser
* **`ids`**: _String_. Comma-separated list of IDs