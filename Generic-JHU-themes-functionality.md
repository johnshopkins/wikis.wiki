_Note: This documentation applies to the generic and jhu.edu themes._

# Contents

* [Section navigation](#section-navigation)
* [Text treatments](#text-treatments)
  * [Update](#update)
* [Tracking clicks in post body copy](#tracking-clicks-in-post-body-copy)



## Section navigation

### Add section navigation to a section

1. Edit the top-level page in a section.
1. In the document panel under Page Layout > Section Menu, select the menu to use for the section navigation. Generally, the site tree or header navigation is used.
1. Ensure that all pages that fall under the top-level page have "Inherit Parent Menu" selected under Page Layout > Section Menu. This is the default setting, so it should work automatically _unless_ the pages were created before the section navigation feature was added. If this is the case, all subpages need to be resaved.


***


## Text treatments

### Update

The "update" text treatment can be added to any selection of text in a rich text enabled block. Examples of rich text blocks are the paragraph, list, and details blocks. Available in the generic theme. Example: ![new](https://user-images.githubusercontent.com/1202305/83057119-788d1480-a024-11ea-834e-69fc6a2dbefc.png)

1. In a rich-text block, highlight the text to apply the update formatting to.
2. Click on the downward arrow icon (![down](https://user-images.githubusercontent.com/1202305/83057092-6f9c4300-a024-11ea-8c10-cbcfd4a329c5.png)) to gain access to more rich text options.
3. Click on the "Update" option to apply the update text treatment. 


***


## Tracking clicks in post body copy

### Add tracking to a button

1. Create a button block or click into an existing button block to edit it.
2. In the sidebar, make sure "Block" is selected at the top.
3. Scroll down to "Advanced" and click the arrow to expand the settings, if they are not already expanded
4. Enter `gtm-track` in the Additional CSS class(es) field, making sure to separate it from any already existing classes with a space.
5. Update the post.

### Add tracking to a link

__NOTE: TRACKING CLASS IS REMOVED ONCE TEXT IS EDITED IN VISUAL MODE. NOT RELIABLE__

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

### Find the events in Google Analytics

1. Login to the analytics dashboard of the site.
2. Go to Behavior > Events > Top Events
3. Click on the 'Content Area' category, which contains events that originated from the body copy area of a post.
4. Click on the 'Click' event action.
5. Events in a post's body copy will have a label of `{page path} - {link/button text}` in Google Analytics. For example, the following link that can be found on the admissions page will have a label of '/admissions/ - Peabody Institute admissions' in Google Analytics:
  ```html
  <a href="http://peabody.jhu.edu/audition-apply/" class="gtm-track">Peabody Institute admissions</a>
  ```
  