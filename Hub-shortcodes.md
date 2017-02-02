## Gallery

Add an image gallery within bodycopy.

```html
[gallery id="{id}"]
```

_Example:_

```html
[gallery id="12345"]
```

#### Parameters

* **`id`** : _String_. Required. Gallery ID


## Image

Add an image within bodycopy.

_Note: Keep in mind that the `caption` and `credit` options of this shortcode should only be used if you need to override the caption and credit information set on the image itself. Caption and credit information can be set on images in the [Media Library](http://api.hub.jhu.edu/factory/admin/content/media)._

```html
<!-- ideal usage -->
[img name="{name}" size="{size}" align="{align}"][/img]

<!-- caption and credit override -->
[img name="{name}" size="{size}" align="{align}" credit="{credit_override}"]
  {caption_override}
[/img]
```

_Examples:_

```html
<!-- ideal usage -->
[img name="filename.jpg" size="square" align="left"][/img]

<!-- caption and credit override -->
[img name="filename.jpg" size="square" align="left" credit="This credit will overwrite any captions set on the image in the Media Library."]
  This caption will overwrite any captions set on the image in the Media Library.
[/img]
```

#### Parameters

* **`name`** : __Required.__ Name of the image file to display.
* **`size`** : Size of image to display. Options available: square, medium, and full_width. _Default: medium_
* **`align`**: Alignment setting. Options available: left, full. _Default: left_
* **`credit_override`**: Image credit. Use _only_ if you need to override the credit on the image object.
* **`caption_override`**: Image caption. Use _only_ if you need to override the caption on the image object.

## New Section

Adds a new section within bodycopy.

```html
[newsection]
```


## Pullquote

Displays a pullquote within bodycopy.

```html
[pullquote cite="{cite"}" role="{role}"]
  {text}
[/pullquote]
```

_Example:_

```html
[pullquote cite="John Doe" role="Johns Hopkins School of Medicine"]
  Text in the pullquote
[/pullquote]
```

#### Parameters
* **`cite`** : Attribute the quote to this person.
* **`role`** : Title/role of the person.
* **`text`** : __Required.__ Quote text.



## Teaser

Display a teaser.

```html
[teaser id="{id}"]
```

_Example:_

```html
[teaser id="123"]
```

#### Parameters

* **`id`** : _Number_. Teaser ID.


## External links

Display external links defined in the "Related content" area within bodycopy.

```html
[external_links]
```


## YouTube

Add an embedded YouTube player within bodycopy.

```html
[youtube id="{id}" align="{align}" credit="{credit}"]
```

_Example:_

```html
[youtube id="4IP_E7efGWE" align="left" credit="Video credit"]
```

#### Parameters

* **`id`** : _String_. Required. YouTube video ID
* **`align`**: _String_. Alignment setting. Options available: left, full. _Default: full_
* **`credit`**: _String_. Video credit.