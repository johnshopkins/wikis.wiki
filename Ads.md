# Designing ads

## Sizes

For each ad you want to run on the Hub, two sizes must be created to accommodate different layouts:

- **Cube**: 1400x1400px at 144ppi
    - Runs in the sidebar of non-feature-formatted articles and galleries.
    - Examples: [[Article](https://hub.jhu.edu/2017/03/16/make-pluto-a-planet-again/)](https://hub.jhu.edu/2017/03/16/make-pluto-a-planet-again/), [[Gallery](https://hub.jhu.edu/gallery/2024/11/18/center-for-staff-life-design-is-officially-open/)](https://hub.jhu.edu/gallery/2024/11/18/center-for-staff-life-design-is-officially-open/)
- **Rectangle**: 1900x536px at 144ppi
    - Runs on feature-formatted articles and galleries just after the bodycopy.
    - Examples: [[Article](https://hub.jhu.edu/2025/03/05/engineering-genes-to-grow-bigger-tomatoes-and-eggplants/)](https://hub.jhu.edu/2025/03/05/engineering-genes-to-grow-bigger-tomatoes-and-eggplants/), [[Gallery](https://hub.jhu.edu/gallery/2025/02/20/engineers-tower-of-power-spaghetti-structures/)](https://hub.jhu.edu/gallery/2025/02/20/engineers-tower-of-power-spaghetti-structures/)

## Accessibility

Ads display at different sizes depending on the size of the user’s device. To ensure the text in an ad is legible to all users, ensure that text does not render smaller than 11pt when the ad is 310 pixels wide, which is the smallest size an ad will display.

# Creating the promo

1. Log into the Hub API CMS (Drupal): [https://dpadmin.api.hub.jhu.edu/factory/](https://local.dpadmin.api.hub.jhu.edu/factory/)
2. Under the “Manage” tab, click on the “Content” tab.
3. Click the “Add Content” button, then select “Promo.”
4. Fill out the fields on the Promo content type:
    1. **Title**: a descriptive name that represents the ad. This title will be used in the *Content* tab as well as the analytics reports.
    2. **Display locations**: specify which sections of the Hub this ad can appear on.
    3. **Link**: the clickthrough destination of the promotion
    4. **Cube**: upload the cube image. Make sure to provide informative and accurate alternative text for users that utilize screen readers.
    5. **Rectangle**: upload the cube image. Make sure to provide informative and accurate alternative text for users that utilize screen readers.
    6. **Campaign(s)**: assign a campaign, if any, to the promo.

# Activating ads on the Hub

1. Log into the Hub Website CMS (WordPress): https://wpadmin.hub.jhu.edu/wp-admin/
2. In side sidebar, hover over “Settings”, then select “Promos.”
3. **Display ads? field group**
    1. **Global**: To turn on ads across the Hub, turn this setting to *Yes.*
    2. **Section overrides**: To use a setting different from the global setting in a section on the Hub, turn on the “Override?” option on that section and adjust the “Display ads?” setting to the desired configuration for that section.
4. **Active campaign(s) field group**
    1. **Global**: To pull ads from a specific campaign or campaigns across the Hub, add the campaign(s) by ID.
        1. Collection: campaign
        2. ID: campaign ID
    2. **Section overrides**: To use a setting different from the global setting in a section on the Hub, turn on the “Override?” option on that section and adjust the “Campaign(s)” setting to the desired configuration for that section.
        1. Collection: campaign
        2. ID: campaign ID

# Display strategy

## At Work Homepage

Display promos from the first of these methods that contains promos:

- Promos contained in a campaign assigned to the At Work section AND are set to display in At Work
- Promos contained in a globally set campaign AND are set to display in At Work
- Promos set to display in the At Work section (could have any or no campaign assigned)

## Articles and Galleries

Display a promo from the first of these methods that contains a promo:

- Promo contained in the same campaign as the article or gallery AND is set to display in the section
- Promo contained in a campaign assigned to the section (hub, magazine, at work) AND is set to display in the section
- Promo contained in a globally set campaign AND is set to display in the section
- Promos set to display in the current section (could have any or no campaign assigned)