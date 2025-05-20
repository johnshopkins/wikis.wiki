## Dropcap

Add a dropcap to the first letter of a paragraph.

```html
[dropcap]A[/dropcap]
```

#### Example usage

```html
[dropcap]L[/dropcap]orem ipsum dolor sit amet, consectetur adipiscing elit. Integer fermentum, est non malesuada dapibus, nisi enim mollis risus, sit amet aliquet tellus mi id erat. Suspendisse finibus ante id odio sagittis, a posuere ligula sollicitudin. Quisque congue tellus libero, laoreet rutrum leo vehicula eu. Praesent rutrum ante et tempus suscipit.
```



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

* **`id`** : _String_. __Required.__ Gallery ID

#### Examples
* [Pluto's planet status](https://hub.jhu.edu/2017/03/16/make-pluto-a-planet-again/)
* [President's Day of Service](https://hub.jhu.edu/2016/09/26/presidents-day-of-service-2016-fall/)




## Image

Add an image within bodycopy.

_Note: Keep in mind that the `caption` and `credit` options of this shortcode should only be used if you need to override the caption and credit information set on the image itself. Caption and credit information can be set on images in the [Media Library](http://api.hub.jhu.edu/factory/admin/content/media)._

```html
<!-- ideal usage -->
[img id="{id}" size="{size}" align="{align}" enlarge="{enlarge}"][/img]

<!-- caption and credit override -->
[img id="{id}" size="{size}" align="{align}" enlarge="{enlarge}" credit="{credit_override}"]
  {caption_override}
[/img]
```

#### Example usage

```html
<!-- ideal usage -->
[img id="1234" size="medium" align="left" enlarge="true"][/img]

<!-- caption and credit override -->
[img id="1234" size="medium" align="left" enlarge="true" credit="This credit will overwrite any captions set on the image in the Media Library."]
  This caption will overwrite any captions set on the image in the Media Library.
[/img]
```

#### Parameters

* **`id`** : __Required.__ ID of the image file to display.
* **`size`** : Size of image to display. Options available: small, medium, large, xlarge, xxlarge. _Default: medium_
* **`align`**: Alignment setting. Options available: left, center, right. _Default: left_
* **`enlarge`**: Enable image enlargement. _Default: false_
* **`credit_override`**: Image credit. Use _only_ if you need to override the credit on the image object.
* **`caption_override`**: Image caption. Use _only_ if you need to override the caption on the image object.

#### Sizing

* Note that images aligned to the right are slightly smaller than images aligned to the left
* Regular articles
  * `large` images span the full width of the bodycopy
  * `xlarge` and `xxlarge` images bump out into the left margin
  * [See all size and alignment variations](https://hub.jhu.edu/2025/05/20/example-image-embed/preview/)
* Feature articles
  * `large` images span the full width of the bodycopy
  * `xlarge` images bump out into the left margin
  * `xxlarge` image span the width of the entire article (like the impact image)
  * [See all size and alignment variations](https://hub.jhu.edu/2025/05/20/example-image-embed-feature/preview/)



## New Section

Add a section delimiter within bodycopy.

```html
[newsection]
```

#### Examples

* [Staging a Revival](https://hub.jhu.edu/magazine/2012/summer/staging-a-revival/)
* [Hey kid, what do you know?](https://hub.jhu.edu/magazine/2013/summer/child-development-research/)




## Pullquote

Display a pullquote within bodycopy.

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
* [With role](https://hub.jhu.edu/2017/02/16/understanding-american-muslims/)
* [Without role](https://hub.jhu.edu/magazine/2012/spring/fine-print/)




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

* **`id`** : _Number_. __Required.__ Teaser ID.

#### Examples
* [Ebola](https://hub.jhu.edu/2014/09/05/ethics-and-ebola-panel/)
* [Redlining Baltimore](https://hub.jhu.edu/2016/04/07/redlining-baltimore-21cc/)




## External links

Display external links defined in the "Related content" area within bodycopy.

```html
[external_links]
```

#### Examples
* [In The Long Sixties, student curators create exhibition of Danish artist's prolific work](https://hub.jhu.edu/2017/04/20/students-curate-jorn-cobra-exhibition/)
* [Bloomberg School launches '100 Objects That Shaped Public Health' project](https://hub.jhu.edu/2016/09/13/100-objects-public-health-centennial/)




## Key points

Display key points defined in the "Key points" field within bodycopy.

```html
[key_points]
```

#### Examples




## YouTube

Add an embedded YouTube player within bodycopy.

```html
[youtube id="{id}" align="{align}" size="{size}" credit="{credit}"]
  {caption}
[/youtube]
```

_Example usage_

```html
[youtube id="4IP_E7efGWE" align="left" size="medium" credit="Video credit"]
  Video caption
[/youtube]
```

#### Parameters

* **`id`** : _String_. __Required.__ YouTube video ID
* **`align`**: _String_. Alignment setting. Options available: left, right, center. _Default: center_
* **`size`** : Size to display video. Options available: small, medium, large, xlarge, xxlarge. _Default:large_
* **`credit`**: _String_. Video credit.
* **`caption`**: Video caption.

#### Examples

* [Full width](https://hub.jhu.edu/2017/03/09/bernadette-wegenstein-good-breast-screenings/)
* [Left-aligned](https://hub.jhu.edu/2017/03/31/johns-hopkins-light-city/)




## Video

Add a video within bodycopy.

_Note: Keep in mind that the `caption` and `credit` options of this shortcode should only be used if you need to override the caption and credit information set on the video itself. Caption and credit information can be set on videos in the [Media Library](http://api.hub.jhu.edu/factory/admin/content/media)._

```html
<!-- ideal usage -->
[video id="{id}" size="{size}" align="{align}"][/video]

<!-- caption and credit override -->
[video id="{id}" credit="{credit_override}"]
  {caption_override}
[/video]
```

#### Example usage

```html
<!-- ideal usage -->
[video id="1234" size="medium" align="left"][/video]

<!-- caption and credit override -->
[video id="1234" credit="This credit will overwrite any captions set on the video in the Media Library."]
  This caption will overwrite any captions set on the video in the Media Library.
[/video]
```

#### Parameters

* **`id`** : __Required.__ ID of the remotely hosted video to display.
* **`size`** : Size of video to display. Options available: small, medium, large, xlarge, xxlarge. _Default: large_
* **`align`**: Alignment setting. Options available: left, center, right. _Default: center_
* **`credit_override`**: Video credit. Use _only_ if you need to override the credit on the video object.
* **`caption_override`**: Video caption. Use _only_ if you need to override the caption on the * **`credit_override`**: Video credit. Use _only_ if you need to override the credit on the video object.
 object.

#### Sizing

* Note that videos aligned to the right are slightly smaller than videos aligned to the left
* Regular articles
  * `large` video span the full width of the bodycopy
  * `xlarge` and `xxlarge` videos bump out into the left margin
  * [See all size and alignment variations](https://hub.jhu.edu/2025/05/20/example-video-embed/preview/)
* Feature articles
  * `large` videos span the full width of the bodycopy
  * `xlarge` videos bump out into the left margin
  * `xxlarge` videos span the width of the entire article (like the impact video)
  * [See all size and alignment variations](https://hub.jhu.edu/2025/05/20/example-video-embed-feature/preview/)