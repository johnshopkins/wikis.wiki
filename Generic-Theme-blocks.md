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
* [Text treatments](#text-treatments)
  * [Update](#update)
* [Section navigation](#section-navigation)
* [Tracking clicks in post body copy](#tracking-clicks-in-post-body-copy)


***

# Homepage Blocks

## Featured Content block

Displays a group of Hub content and/or teasers.

#### Settings

* __Section title__: Title of the section to display in a level-2 heading element.
* __Section description__: A description of the content in this section. Used for screen readers and will not be displayed to non-screen reader users.
* __Importance__: Primary or secondary. Gives a way for the section to be styled according to its importance level. Generally, the first group of teasers is given _primary_ importance, while the second group is given _secondary_. Default: primary.
* __Call to action__: A link where users can find more information.
* __Content__: Featured content. Can be either Hub content or teaser content items.

## Featured FAQ block

Displays a group of featured FAQ with shortened questions and answers that can be clicked through to reveal the longer version.

#### Settings

* __Section title__: Title of the section to display in a level-2 heading element.
* __Section description__: A description of the content in this section. Used for screen readers and will not be displayed to non-screen reader users.
* __FAQ Page__: The page on which the featured FAQ can be found in their long form.
* __Call to action__: A link where users can find more information.
* __FAQs__: Featured FAQs.

## Open Text block

A block that acts as mini block editor, allowing you to add paragraphs, lists, headings, etc... inside a 1-2 column layout.

#### Settings

* __Section title__: Title of the section to display in a level-2 heading element.
* __Section description__: A description of the content in this section. Used for screen readers and will not be displayed to non-screen reader users.

#### Adding content

To add content to an open text block column, click on the `+` button inside a column. Now you are inside a "inner block" of the open text block. Use the settings panel to configure the inner block content.

#### Selecting the open text block vs an inner block

To select the open text block, click on the gray border that surrounds all the inner blocks. To select an inner block, click on the inner block's content.


## Quote block

Displays a quote.

#### Settings

* __Quote__: Quote text. Do not enter quotation marks.
* __Name__: Name of the person whom the quote is attributed.
* __Title__: The person's title.
* __Image__: An image of the person, to be displayed alongside the quote.



***

# Custom Inner Page Blocks

This section details the custom blocks built for the Generic theme. Documentation on core WordPress blocks (such as paragraph, list, heading, etc...) can be found here: https://wordpress.org/support/article/blocks/

## FAQ block

Displays a FAQ content item.

#### Settings

* __FAQ__: a searchable list of all FAQs in the system. Select one to display.
* __Show last modified date__: Yes or no. Whether or not to display the last time the FAQ was modified. Default: no.
* __Presentation__: Minimal or stylized. Minimal presentation is best used when multiple FAQ are being displayed together. Stylized presentation is best used when a FAQ is being displayed on its own. Default: minimal.
* __Version__: Long or short. Which question/answer version to use. Default: long.

## Hub Content block

Displays a single item or feed of items from the Hub (announcements, articles, or events). _Note: display of feeds is not available when the Hub Content block is used in a [Group block](#group-block)._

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

Displays a group of Hub content, teasers, or people.

#### Settings

* __Group type__: Hub content or teaser. The type of content this group will contain. Default: teaser.
* __Importance__: Primary or secondary. Controls the size of the group. Groups of primary importance will display larger than groups of secondary importance. Default: primary.
* __Layout__: Rows of columns. Controls the layout of the group. Default: rows.

#### Adding content

To add content to a group block, click on the `+` button inside the block. Now you are inside an "inner block" of the group block. Use the settings panel to configure the inner block content.

#### Selecting the group block vs an inner block

To select the group block, click on the gray border that surrounds all the inner blocks. To select an inner block, click on the inner block's content.


## Person block

Displays a person content item.

#### Settings

* __Person__: a searchable list of all people in the system. Select one to display.


## Teaser block

Inserts a teaser content item.

#### Settings

* __Teaser__: a searchable list of all teasers in the system. Select one to display.


## Section break block

Creates a section break.


***


# Text treatments

## Update

The "update" text treatment can be added to any selection of text in a rich text enabled block. Examples of rich text blocks are the paragraph, list, and details blocks. Example: ![new](https://user-images.githubusercontent.com/1202305/83057119-788d1480-a024-11ea-834e-69fc6a2dbefc.png)

1. In a rich-text block, highlight the text to apply the update formatting to.
2. Click on the downward arrow icon (![down](https://user-images.githubusercontent.com/1202305/83057092-6f9c4300-a024-11ea-8c10-cbcfd4a329c5.png)) to gain access to more rich text options.
3. Click on the "Update" option to apply the update text treatment. 


***


# Section navigation

## Add section navigation to a section

1. Edit the top-level page in a section.
1. In the document panel under Page Layout > Section Menu, select the menu to use for the section navigation. Generally, the site tree or header navigation is used.
1. Ensure that all pages that fall under the top-level page have "Inherit Parent Menu" selected under Page Layout > Section Menu. This is the default setting, so it should work automatically _unless_ the pages were created before the section navigation feature was added. If this is the case, all subpages need to be resaved.


***


# Tracking clicks in post body copy

## Add tracking to a button

1. Create a button block or click into an existing button block to edit it.
2. In the sidebar, make sure "Block" is selected at the top.
3. Scroll down to "Advanced" and click the arrow to expand the settings, if they are not already expanded
4. Enter `gtm-track` in the Additional CSS class(es) field, making sure to separate it from any already existing classes with a space.
5. Update the post.

## Add tracking to a link

1. Create a link.
2. Click on the More Options icon (three vertical dots) and click on "Edit as HTML."
3. In the HTML, find the link you want to add tracking to. For example:
  ```html
  <a href="http://peabody.jhu.edu/audition-apply/">Peabody Institute admissions</a>
  ```
4. Add ` class="gtm-track"` within the `<a>` element. Using our previous example, this would leave you with:
  ```html
  <a href="http://peabody.jhu.edu/audition-apply/" class="gtm-track">Peabody Institute admissions</a>
  ```
6. Click on the More Options icon (three vertical dots) and click on "Edit visually."
5. Update the post.

## Find the events in Google Analytics

1. Login to the analytics dashboard of the site.
2. Go to Behavior > Events > Top Events
3. Click on the 'Content Area' category, which contains events that originated from the body copy area of a post.
4. Click on the 'Click' event action.
5. Events in a post's body copy will have a label of `{page path} - {link/button text}` in Google Analytics. For example, the following link that can be found on the admissions page will have a label of '/admissions/ - Peabody Institute admissions' in Google Analytics:
  ```html
  <a href="http://peabody.jhu.edu/audition-apply/" class="gtm-track">Peabody Institute admissions</a>
  ```
  