---
title: "Navigation Styles"
description: "Customize colors for solid and transparent website navigation bars in B1 Admin, including link, hover, and active states for your church site."
---

# Navigation Styles

<div class="article-intro">

Customize your church website's navigation bar colors to match your branding. You can configure colors for both solid backgrounds and transparent overlays, giving you complete control over how your navigation looks across different pages.

</div>

<div class="prereqs">
<h4>Before You Begin</h4>

- You need permission to edit website content. See [Roles & Permissions](../settings/roles-permissions.md) for details.
- Have your brand colors ready, including hex color codes (e.g., #03A9F4).
- Understand the difference between solid and transparent navigation styles on your website.

</div>

## Understanding Navigation Modes

Your website navigation can appear in two different styles depending on the page:

- **Solid navigation** -- Navigation bar with a background color, typically used on content pages
- **Transparent navigation** -- Navigation that overlays the page content, typically used on pages with hero images or full-screen backgrounds

You can customize colors for both modes independently.

## Accessing Navigation Styles

1. In B1 Admin, open the [Jump menu](../introduction.md#getting-around-with-the-jump-menu) (the search bar at the top-left) and expand **Website**
2. Click **Appearance**
3. In the **Style Settings** list, click **Navigation**

The **Navigation Styling** editor has two cards: **Header (solid)** and **Header over hero (transparent)**. If your church has more than one website, these colors belong to the site selected in the site switcher at the top of the Appearance page.

## Configuring Solid Navigation

Solid navigation appears with a background color behind the navigation bar. These settings are in the **Header (solid)** card. Each color is optional: while its **Override** switch is off, the navigation keeps your site's normal colors. A color you turn on here takes priority over the menu styling a [website collection](./site-templates.md#website-collections) adds to your Custom CSS, including the menu icon, the logo text, and the sign-in link. You can customize:

### Background Color

1. Toggle the **Override** switch for **Background color**
2. Click the color picker
3. Choose your desired background color (the picker starts at white, #FFFFFF)

### Link Color

1. Toggle the **Override** switch for **Link color**
2. Choose the color for navigation link text
3. This affects links in their default state (the picker starts at dark gray, #555555)

### Link Hover Color

1. Toggle the **Override** switch for **Link hover color**
2. Choose the color links change to when users hover over them
3. This provides visual feedback for clickable links (the picker starts at light blue, #03A9F4)

### Active Color

1. Toggle the **Override** switch for **Active link color**
2. Choose the color for the currently active page link
3. This helps users know which page they're on (the picker starts at light blue, #03A9F4)

## Configuring Transparent Navigation

Transparent navigation overlays your page content with no background. These settings are in the **Header over hero (transparent)** card. While an **Override** switch is off, that color automatically matches the hero section's text color. You can customize:

### Link Color

1. Toggle the **Override** switch for **Link color**
2. Choose a color that contrasts well with your page background
3. Often white or light colors work best over dark backgrounds

### Link Hover Color

1. Toggle the **Override** switch for **Link hover color**
2. Choose the hover state color
3. Ensure it's visible against your page background

### Active Color

1. Toggle the **Override** switch for **Active link color**
2. Choose the active page indicator color
3. Should stand out while still fitting your design

:::info
Transparent navigation does not have a background color setting since it overlays the page content directly.
:::

## Saving Your Changes

1. After configuring your colors, click **Save Navigation**
2. Your changes apply immediately to your live website
3. Visit your website to see the navigation in both modes

## Resetting to Defaults

If you want to go back to the default colors:

1. Toggle off the **Override** switches for any custom colors
2. Click **Save Navigation**
3. The navigation goes back to your site's normal colors (and, over a hero, to the hero's text color)

Or click **Cancel** to discard all changes without saving.

## Best Practices

### Color Contrast

- **Readability** -- Ensure link colors have enough contrast with the background
- **WCAG compliance** -- Aim for at least 4.5:1 contrast ratio for accessibility
- **Test both modes** -- Preview your site with both solid and transparent navigation

### Brand Consistency

- **Use your brand colors** -- Match your logo and website theme
- **Limit your palette** -- Stick to 2-3 colors for a cohesive look
- **Consider your images** -- If using transparent navigation, test it against typical page backgrounds

### Hover and Active States

- **Clear feedback** -- Make hover states obviously different from default links
- **Distinguish active pages** -- Use a distinct color so users know where they are
- **Smooth transitions** -- The system automatically animates color changes

## Troubleshooting

### Colors Don't Look Right

- **Clear your cache** -- Browser caching may show old colors
- **Check hex codes** -- Make sure you entered valid hex color codes
- **Test on different backgrounds** -- Colors may look different depending on the page

### Navigation Not Visible

- **Transparent mode** -- If using transparent navigation over light images, dark text may be hard to see
- **Solution** -- Adjust your link colors or use darker page backgrounds
- **Alternative** -- Add a subtle shadow or background overlay to the navigation area

## Technical Details

Navigation styles are stored as JSON and applied using CSS variables:

- Changes take effect immediately without rebuilding the site
- Colors cascade to all navigation elements
- Overrides are optional; unset colors use theme defaults

## Related Articles

- [Appearance](./appearance.md) -- Customize your website's overall look and feel
- [Managing Pages](./managing-pages.md) -- Create and organize your website pages
- [Page Editor](./page-editor.md) -- Design page layouts and content
