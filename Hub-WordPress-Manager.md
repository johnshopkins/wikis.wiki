# Content types

## Media

An image, document, video, etc...

### Fields

* __Title__: Searchable name of the image
* __Caption__: caption text that displays below the image
* __Alt Text__: alternative text for accessibility
* __Description__: image credit


## Pages

Used to create pages that are not dynamically created from content in the Hub Factory. Pages that are created dynamically are:

* all announcements
* all articles
* all events
* taxonomy archives (ex: /tags/politics/articles)
* publication table of contents (/magazine/2016/spring)
* RSS feeds

Everything else is a _page_ in WordPress. Examples include the homepage, topic front pages, publication homepages, the about page, etc...

### Shared fields

Most of the fields on a page are directly determined by the layout assigned to that page; however the following fields appear on all pages, regardless of their layout.

* __Title__: page title
* __Masthead__: which header should this page use? Options are hub, events, gazette, and magazine
* __Layout__: which layout should this page use? (see below)
* __Subtitle__: page subtitle
* __Subnavigation__: links to other pages
* __Flexible content__: Currently only works on the "default" template. Gives editors the ability to add different types of content (like collections of articles, twitter feeds, teasers, etc...) to a page in a specific order.

### Layout-specific fields

#### default

Used for pages that do not need additional functionality defined in other templates. Pages that fall under this layout include static text pages, the ebola page, and publication archives. _Use this template unless the page you want to create has criteria that matches another layout._


#### archive
Used for pages that consist of paginated content from a single API endpoint. The announcements homepage is the only page that currently uses this layout.

##### fields

* __Content collection__: collection object that defines the group of content that makes up the archive.


#### at work homepage
Used only for the At Work homepage.

##### fields

* __Features__: collection object that defines the items in the features area
* __News feed__: collection object that defines the items in the more news area
* __Facts__: collection object that defines the API endpoint from which to retrieve facts



### hub homepage
Used only for the Hub homepage.

##### fields

* __Features__: collection object that defines the items in the features area
* __Rails__: Multiple items consisting of title, a features collection and a content collection. The features collection is displayed in a rail's first view and usually consists of three explicitly set items. The content collection defines the API endpoint to retrieve recent and trending items.


### latest
Similar to the archive layout, except the first page of the latest layout is the latest installation of the API endpoint defined in the content collection. Browsing through the pagination returns pages similar to the archive template.

##### fields

* Content collection: collection object that defines the group of content that makes up the arhchive.


### listings
Renders content from an API endpoint and provides filters for limiting the view of the content. Used for the events and classifieds pages.

##### fields

* Content collection: collection object that defines the group of content that makes up the listings page.
* Introduction: introductory text
* Filters: Multiple items consisting of filters. Options:
  * Title: title of the filter
  * Type:
    * Taxonomy: include an entire taxonomy worth of terms as a filter (ex: event categories)
    * Terms: specifiy individual terms to include as filters (ex: locations/67)
    * Field value: filter based on an API key/value (ex: free = true)


### sotrable content
Renders content from an API endpoint and provides taxonomy term filters for limiting the view of the content. Used for topic front pages.

##### fields

* Content collection: collection object that defines the group of content that makes up the sortable content page.
* Term filters: specifiy individual terms to include as filters (ex: event locations)


### publication homepage
Renders the homepage of a publication.

##### fields

* Publication: Gazette or Magazine



## Collections

Defines a group of content from the Hub database. These collections are then used on certain types of page layouts.

### Explaination of fields

* __Usage__: For internal usage. Describes what the collection is used for.
* __Type__: The type of collection. Options:
  * __recent__: returns items from the selected API endpoint in their default order
  * __explicit__: specify items from the datanase. Defined by item type (articles, announcements, events) and ID.
  * __featured__: returns only featured items from the selected API endpoint. Limited to event endpoints
  * __popular__: returns items from the selected API endpoint in order of popularity. Limited to article and event endpoints
  * __related__: returns items from the selected API endpoint that are related to the context in which they are placed. For exmaple, related articles on an article page would find other articles related to the article on the article page by topic and tag. This type of collection is currently only available for use in the "See more" section of articles.
* __Items__: field that shows when "explicit" is the chosen type. Allows individual items from the API to be added to the collection
* __API Endpoint__: field that shows when the chosen type is anything except "explicit." Allows an API endpoint to be specified.


## Sidebars

Used to create sidebars to attach to pages.

### Fields

* __Flexible content__: Gives editors the ability to add different types of content (like collections of articles, twitter feeds, teasers, etc...) to a page in a specific order.

## Teasers

Used to create links to content with an accompanying thumbnail and summary. Teasers should be used only when linking to content that is not in the Hub API; for example, an external website or YouTube video.

### Fields

* __Type__: story or video.
* __Headline__: headline of the story or video
* __Image__: thumbnail image
* __Summary__: summary of the story

#### Story-specific fields

* __Link__: absolute URL to link the story to


#### Video-specific fields

* __Video ID__: YouTube video ID
* __Playlist ID__: YouTube playlist ID, if applicable




# Setting the "see more" section

* Go to Settings > See more and set the collection for each content type