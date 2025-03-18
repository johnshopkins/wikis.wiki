# Designing promotions

## Sizes

For each promotion that runs on the Hub, two sizes must be created to accommodate different layouts.

- **Cube**: 1400x1400px at 144ppi
    - Runs in the sidebar of non-feature-formatted articles and galleries.
    - Examples: [[Article](https://hub.jhu.edu/2017/03/16/make-pluto-a-planet-again/)](https://hub.jhu.edu/2017/03/16/make-pluto-a-planet-again/), [[Gallery](https://hub.jhu.edu/gallery/2024/11/18/center-for-staff-life-design-is-officially-open/)](https://hub.jhu.edu/gallery/2024/11/18/center-for-staff-life-design-is-officially-open/)
- **Rectangle**: 1900x536px at 144ppi
    - Runs on feature-formatted articles and galleries just after the bodycopy.
    - Examples: [[Article](https://hub.jhu.edu/2025/03/05/engineering-genes-to-grow-bigger-tomatoes-and-eggplants/)](https://hub.jhu.edu/2025/03/05/engineering-genes-to-grow-bigger-tomatoes-and-eggplants/), [[Gallery](https://hub.jhu.edu/gallery/2025/02/20/engineers-tower-of-power-spaghetti-structures/)](https://hub.jhu.edu/gallery/2025/02/20/engineers-tower-of-power-spaghetti-structures/)

## Ensuring accessibility

Promotions display at different sizes depending on the size of the user’s device. To ensure the text in a promotion is legible to all users, **ensure that text does not render smaller than 11pt when the ad is 310 pixels wide**, which is the smallest size a promotion will display.

# Adding promotions to the CMS

Promotions are served on the Hub from the Hub API. To add a promotion to the API, follow these instructions:

1. Log into the Hub API CMS (Drupal): https://dpadmin.api.hub.jhu.edu/factory/
2. Under the “Manage” tab, click on the “Content” tab.
3. Click the “Add Content” button, then select “Promo.”
4. Fill out the fields on the Promo content type:
    1. **Title**: a descriptive name that represents the promotion. This title will be used in the "Content" tab as well as the analytics report.
    2. **Display locations**: specify which sections of the Hub this ad can appear within.
    3. **Link**: the clickthrough destination of the promotion.
    4. **Cube**: upload the cube image. Make sure to provide informative and accurate alternative text for users that utilize screen readers.
    5. **Rectangle**: upload the cube image. Make sure to provide informative and accurate alternative text for users that utilize screen readers.
    6. **Campaign(s)**: assign a campaign, if any.
5. When ready, publish the promotion by checking the "Published" checkbox in the sidebar and saving.

## Can I upload more than one image to each image field?

The short answer is: yes. The long answer is: you probably shouldn’t.

Impressions and clickthroughs are tied to the promotion’s content ID, which is unique per promotion object in the API. If you assign multiple cube and multiple rectangle images to a single promotion, there isn’t a way to tell which of the cube and which of the rectangle images performed the best.

To get a thorough understanding of which images performed the best, upload one cube and one rectangle image per promotion.

# Activating promotions on the Hub website

To customize how promotions display on the Hub, follow these instructions:

1. Log into the Hub Website CMS (WordPress): https://wpadmin.hub.jhu.edu/wp-admin/
2. In side sidebar, hover over “Settings”, then select “Promos.”
3. **Display ads? field group**
    1. **Global**: To turn on ads across the Hub, turn this setting to *Yes.*
    2. **Section overrides**: To use a setting different from the global setting in a section on the Hub, turn on the “Override?” option on that section and adjust the “Display ads?” setting to the desired configuration for that section.
4. **Active campaign(s) field group**
    1. **Global**: To pull ads from a specific campaign or campaigns across the Hub, add the campaign(s) by ID. Set the “collection” as “campaigns” and the ID as the campaign ID, which can be found in the [[Hub API CMS](https://dpadmin.api.hub.jhu.edu/factory/)](https://dpadmin.api.hub.jhu.edu/factory/).
    2. **Section overrides**: To use a setting different from the global setting in a section on the Hub, turn on the “Override?” option on that section and adjust the “Campaign(s)” setting to the desired configuration for that section.

# Logic behind promotion display

Promotions are chosen for display according to a procedural flow. The process ends once the desired number of promotions is reached.

## Articles and Galleries

Articles and galleries have one promotional spot to fill. In this example, we assume that we are viewing an article in the Magazine section.

1. **If a campaign(s) is set on the Magazine article:** a random promotion from the campaign(s) set on the Magazine article is requested from the API.
2. **If a campaign is set on the Magazine section:** a random promotion assigned to the Magazine section campaign that can also display in the Magazine section is requested from the API.
3. **If there is a globally set campaign**, a random promotion assigned to the globally set campaign that can also display in the Magazine section is requested from the API.
4. **Otherwise**, a promotion that can display in the Magazine section, regardless of campaign, is requested from the API.

## At Work Homepage

On the At Work homepage, there are two promotional spots to fill.

1. **If a campaign is set on the At Work section**, random promotions assigned to the At Work section campaign that can also display in the At Work section are requested from the API.
2. **If there is a globally set campaign**, random promotions assigned to the globally set campaign that can also display in the At Work section are requested from the API
3. **Otherwise**, promotions that can display in the At work section, regardless of campaign, are requested from the API.

# Analytics

[[Looker Studio Report](https://lookerstudio.google.com/u/0/reporting/3a4f626d-f880-491e-8dcc-44bd9de19da4/page/bU9CF)](https://lookerstudio.google.com/u/0/reporting/3a4f626d-f880-491e-8dcc-44bd9de19da4/page/bU9CF)