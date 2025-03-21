The blog feature is enabled on all themes, except the Hub.

# URL structure

## Default structure

By default, blog posts and archive pages have the following URL structure:

- Blog posts: `/2025/01/29/post-name/`
- Yearly archive: `/2025/`
- Category archive: `/category/category-name`

These URL structures make sense for a website that is primarily a blog, but not so much for a website where the blog is only one component of the website. In a case such as this, it is common to isolate the blog in a subdirectory of the website such as `blog`. 

## Custom structure

If it makes sense for your website to isolate the blog in a subdirectory, such as `blog`, doing so will create the following structure for blog posts and archive pages:

- Blog posts: `/blog/2025/01/29/post-name/`
- Yearly archive: `/blog/2025/`

To implement a custom URL structure for blog posts and archive pages, follow these instructions, changing `blog` to the name of the subdirectory you would like to use.

1. Login to WordPress. Hover over “Settings” in the sidebar and choose “Permalinks.”
2. In the “Permalink structure” section, select “Custom Structure.”
3. Change the structure to:
    
    ```bash
    /blog/%year%/%monthnum%/%day%/%postname%/
    ```
    
4. Save your changes.

# Blog homepage

## Recent posts

If your website is a blog-based website, it makes sense for the homepage to be a list of your most recent posts. This can be accomplished by following these instructions:

1. Login to WordPress. Hover over “Settings” in the sidebar and choose “Reading.”
2. In the “Your homepage displays” section, select “Your latest posts/”
3. Save your changes.

## Custom homepage

But our websites generally are not centered around a blog and have a static page as their homepage. If this is the case for you, you will need to create the blog homepage yourself. Let’s continue with the assumption that your blog posts and archive pages have been given the `blog` prefix from the previous [[Custom Structure](https://www.notion.so/Blog-functionality-1bd70c7f162f80efacb0c0d638275810?pvs=21)](https://www.notion.so/Blog-functionality-1bd70c7f162f80efacb0c0d638275810?pvs=21) section.

In these instructions, we will create the blog homepage with a list of the most recent posts and a link to the latest yearly archive available.

1. Login to WordPress. Hover over “Pages” in the sidebar and choose “Add New Page.”
2. Give the page a title. If you do not name your page “Blog,” you will have to adjust the page’s slug:
    1. In the sidebar, click the “Page” tab and find the “Link” setting. Click on the link and modify it to be `/blog`. Click “X” in the popup to close the setting.
3. Add a “Latest Posts” block.
    1. In the sidebar, adjust the “Post display” settings to your liking.
    2. Scroll down the sidebar to the “Other” settings panel. From the “Archive Link” dropdown, select “Latest year.”
4. Save the page. You now have a blog homepage located at `/blog`!