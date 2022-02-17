This wiki documents the custom Gutenberg blocks built for JHU WordPress themes. Documentation on core WordPress blocks (such as paragraph, list, heading, etc...) can be found here: https://wordpress.org/support/article/blocks/.

_Note: This documentation applies to the generic and jhu.edu themes._

## Contents

* [Homepage Blocks](#homepage-blocks)
  * [Featured Content](#featured-content-block)
  * [Featured FAQ](#featured-faq-block)
  * [Open Text](#open-text-block)
  * [Quote](#quote-block)
* [Custom Inner Page Blocks](#custom-inner-page-blocks)
  * [FAQ](#faq-block)
  * [Hub Content](#hub-content-block)
  * [Group](#group-block)
  * [Person](#person-block)
  * [Teaser](#teaser-block)
  * [Section break](#section-break-block)


***

# Homepage Blocks

## Featured Content block

Displays a group of Hub content and/or teasers. Available in the generic and jhu.edu themes.

#### Settings

* __Section title__: Title of the section to display in a level-2 heading element.
* __Section description__: A description of the content in this section. Used for screen readers and will not be displayed to non-screen reader users.
* __Importance__: Primary or secondary. Gives a way for the section to be styled according to its importance level. Generally, the first group of teasers is given _primary_ importance, while the second group is given _secondary_. Default: primary.
* __Call to action__: A link where users can find more information.
* __Content__: Featured content. Can be either Hub content or teaser content items.

## Featured FAQ block

Displays a group of featured FAQ with shortened questions and answers that can be clicked through to reveal the longer version. Available in the generic theme.

#### Settings

* __Section title__: Title of the section to display in a level-2 heading element.
* __Section description__: A description of the content in this section. Used for screen readers and will not be displayed to non-screen reader users.
* __FAQ Page__: The page on which the featured FAQ can be found in their long form.
* __Call to action__: A link where users can find more information.
* __FAQs__: A searchable list of all FAQs in the system. Select FAQs to display.

## Open Text block

A block that acts as mini block editor, allowing you to add paragraphs, lists, headings, etc... inside a 1-2 column layout. Available in the generic and jhu.edu themes.

#### Settings

* __Section title__: Title of the section to display in a level-2 heading element.
* __Section description__: A description of the content in this section. Used for screen readers and will not be displayed to non-screen reader users.

#### Adding content

To add content to an open text block column, click on the `+` button inside a column. Now you are inside a "inner block" of the open text block. Use the settings panel to configure the inner block content.

#### Selecting the open text block vs an inner block

To select the open text block, click on the gray border that surrounds all the inner blocks. To select an inner block, click on the inner block's content.


## Quote block

Displays a quote. Available in the generic and jhu.edu themes.

#### Settings

* __Quote__: Quote text. Do not enter quotation marks.
* __Name__: Name of the person whom the quote is attributed.
* __Title__: The person's title.
* __Image__: An image of the person, to be displayed alongside the quote.



***

# Custom Inner Page Blocks

## FAQ block

Displays a FAQ content item. Available in the generic theme.

#### Settings

* __FAQ__: a searchable list of all FAQs in the system. Select one to display.
* __Show last modified date__: Yes or no. Whether or not to display the last time the FAQ was modified. Default: no.
* __Presentation__: Minimal or stylized. Minimal presentation is best used when multiple FAQ are being displayed together. Stylized presentation is best used when a FAQ is being displayed on its own. Default: minimal.
* __Version__: Long or short. Which question/answer version to use. Default: long.

## Hub Content block

Displays a single item or feed of items from the Hub (announcements, articles, or events). _Note: display of feeds is not available when the Hub Content block is used in a [Group block](#group-block)._ Available in the generic and jhu.edu themes.

#### Settings

* __Add item(s) via...__: ID or API endpoint. Default: ID
  * Via ID
    * __Collection__: Announcements, articles, or events. Default: articles.
    * __ID__: ID of announcement, article, or event to display.
  * Via API endpoint
    * __Title__: Title of the section. Default: ''
    * __Endpoint__: Announcement, article, or event API endpoint. Default: ''
    * __Importance__: Primary or secondary. Controls the size of the group. Groups of primary importance will display larger than groups of secondary importance. Default: primary.
    * __Layout__: Rows of columns. Controls the layout of the group. Default: rows.
    * __Query string parameters__: List of key/value pairs to add to the API request. Used to modify content returned from API endpoint. Default: none
  

## Group block

Displays a group of Hub content or teasers. Available in the generic theme.

#### Settings

* __Group type__: Hub content or teaser. The type of content this group will contain. Default: teaser.
* __Importance__: Primary or secondary. Controls the size of the group. Groups of primary importance will display larger than groups of secondary importance. Default: primary.
* __Layout__: Rows of columns. Controls the layout of the group. Default: rows.

#### Adding content

To add content to a group block, click on the `+` button inside the block. Now you are inside an "inner block" of the group block. Use the settings panel to configure the inner block content.

#### Selecting the group block vs an inner block

To select the group block, click on the gray border that surrounds all the inner blocks. To select an inner block, click on the inner block's content.


## Person block

Displays a person content item. Available in the generic and jhu.edu themes.

#### Settings

* __Person__: a searchable list of all people in the system. Select one to display.


## Teaser block

Inserts a teaser content item. Available in the generic and jhu.edu themes.

#### Settings

* __Teaser__: a searchable list of all teasers in the system. Select one to display.


## Section break block

Creates a section break. Available in the generic and jhu.edu themes.

#### Settings

* __Size__: the size of the section break - small or large. Default: small
* __Color__: the color of the section break.
