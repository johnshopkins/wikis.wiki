### Custom variable

Custom variables allow you to create small pieces of text content that can be reused across the site. As an example, you may want to use a statistic across an entire site, but only want to update it in one place. Custom variables allow you to accomplish that goal.

##### Create a custom variable

1. In WordPress, go to Settings > Custom Variables
2. Click "Add variable." Enter a name for the variable, making sure it is different than all the other custom variables and only includes alphanumeric characters and underscores.
2. Set a value for the variable.

##### Use the shortcode

`[variable name="variableName"]`

Displays the variable's value.

* **`name`**: _String_. Name of the variable.

### Iframe
`[iframe width="{width}" height="{height}" src="{url}"]`

Displays an iFrame. Parameters can be [any valid iFrame parameter](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/iframe).