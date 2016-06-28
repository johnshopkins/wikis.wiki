## Collections

Defines a group of content from the Hub database. These collections are then used on certain types of page layouts.

### Explanation of fields

* __Usage__: For internal usage. Describes what the collection is used for.
* __Type__: The type of collection. Options:
  * __recent__: returns items from the selected API endpoint in their default order
  * __explicit__: specify items from the database. Defined by item type (articles, announcements, events) and ID.
  * __featured__: returns only featured items from the selected API endpoint. Limited to event endpoints
  * __popular__: returns items from the selected API endpoint in order of popularity. Limited to article and event endpoints
  * __related__: returns items from the selected API endpoint that are related to the context in which they are placed. For example, related articles on an article page would find other articles related to the article on the article page by topic and tag. This type of collection is currently only available for use in the "See more" section of articles.
* __Items__: field that shows when "explicit" is the chosen type. Allows individual items from the API to be added to the collection
* __API Endpoint__: field that shows when the chosen type is anything except "explicit." Allows an API endpoint to be specified.