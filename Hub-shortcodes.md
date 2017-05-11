## Gallery

Add an image gallery within bodycopy.

```html
[gallery id="{id}"]
```

#### Example usage

```html
[gallery id="12345"]
```

#### Parameters

* **`id`** : _String_. Required. Gallery ID

#### Examples
* [Make Pluto a Planet Ago](https://hub.jhu.edu/2017/03/16/make-pluto-a-planet-again/)
* [President's Day of Service](https://hub.jhu.edu/2016/09/26/presidents-day-of-service-2016-fall/)



## Image

Add an image within bodycopy.

_Note: Keep in mind that the `caption` and `credit` options of this shortcode should only be used if you need to override the caption and credit information set on the image itself. Caption and credit information can be set on images in the [Media Library](http://api.hub.jhu.edu/factory/admin/content/media)._

```html
<!-- ideal usage -->
[img id="{id}" size="{size}" align="{align}"][/img]

<!-- caption and credit override -->
[img id="{id}" size="{size}" align="{align}" credit="{credit_override}"]
  {caption_override}
[/img]
```

#### Example usage

```html
<!-- ideal usage -->
[img id="1234" size="square" align="left"][/img]

<!-- caption and credit override -->
[img id="1234" size="square" align="left" credit="This credit will overwrite any captions set on the image in the Media Library."]
  This caption will overwrite any captions set on the image in the Media Library.
[/img]
```

#### Parameters

* **`id`** : __Required.__ ID of the image file to display.
* **`size`** : Size of image to display. Options available: square, medium, and full_width. _Default: medium_
* **`align`**: Alignment setting. Options available: left, full. _Default: left_
* **`credit_override`**: Image credit. Use _only_ if you need to override the credit on the image object.
* **`caption_override`**: Image caption. Use _only_ if you need to override the caption on the image object.

#### Examples
* [Class Notes](https://hub.jhu.edu/magazine/2012/fall/class-notes/)
* [Suddenly, a dodgeball game breaks out](https://hub.jhu.edu/2013/01/09/wrestling-dodgeball/)

## New Section

Adds a new section within bodycopy.

```html
[newsection]
```

#### Examples

* [Staging a Revival](https://hub.jhu.edu/magazine/2012/summer/staging-a-revival/)


## Pullquote

Displays a pullquote within bodycopy.

```html
[pullquote cite="{cite}" role="{role}"]
  {text}
[/pullquote]
```

#### Example usage

```html
[pullquote cite="John Doe" role="Johns Hopkins School of Medicine"]
  Text in the pullquote
[/pullquote]
```

#### Parameters
* **`cite`** : Attribute the quote to this person.
* **`role`** : Title/role of the person.
* **`text`** : __Required.__ Quote text.

#### Examples
* [Make Pluto a Planet Ago](https://hub.jhu.edu/2017/03/16/make-pluto-a-planet-again/)



## Teaser

Display a teaser.

```html
[teaser id="{id}"]
```

#### Example usage

```html
[teaser id="123"]
```

#### Parameters

* **`id`** : _Number_. Teaser ID.

#### Examples
* [Make Pluto a Planet Ago](https://hub.jhu.edu/2017/03/16/make-pluto-a-planet-again/)



## External links

Display external links defined in the "Related content" area within bodycopy.

```html
[external_links]
```

#### Examples
* [In The Long Sixties, student curators create exhibition of Danish artist's prolific work](https://hub.jhu.edu/2017/04/20/students-curate-jorn-cobra-exhibition/)


## YouTube

Add an embedded YouTube player within bodycopy.

```html
[youtube id="{id}" align="{align}" credit="{credit}"]
```

_Example usage_

```html
[youtube id="4IP_E7efGWE" align="left" credit="Video credit"]
```

#### Parameters

* **`id`** : _String_. Required. YouTube video ID
* **`align`**: _String_. Alignment setting. Options available: left, full. _Default: full_
* **`credit`**: _String_. Video credit.

#### Examples

* [Staging a Revival](https://hub.jhu.edu/magazine/2012/summer/staging-a-revival/)