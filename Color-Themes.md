On Smalltown, admins can easily give their site a new color theme, applying a custom color to buttons, widgets, and more!

## Why

People want to make their site feel unique—applying a custom color is a fast and easy way to do so.

## How

**Admins** add these lines to the `Custom CSS` field under "Site Settings":

```
:root { 
  --ui-highlight-color: #fd639e; 
  --ui-highlight-dark-color: #fd639e;
  --ui-highlight-light-color: #fd639e;
}
```
* `#fd639e` is the hex value of the custom color. Replace it with your custom color.
* `--ui-highlight-color` is required. It's the main color that will be applied to buttons, widgets, etc.
* `--ui-highlight-dark-color` is required. It's for details like hover effects. Unless you want to be really fancy, you can just set it to the same value as `--ui-highlight-color`.
* `--ui-highlight-light-color` is required. It's for details like hover effects. Unless you want to be really fancy, you can just set it to the same value as `--ui-highlight-color`.

## Screenshots

Here's a screenshot of what a custom color looks like on the timeline page:

![Screen Shot 2023-04-19 at 12 07 24 PM](https://user-images.githubusercontent.com/25374112/233149110-4bd897c1-87d7-47fc-b40c-eacfe91a7456.png)



Here's a screenshot of what a custom color looks like on the landing page:

![Screen Shot 2023-04-14 at 4 19 14 PM](https://user-images.githubusercontent.com/25374112/232156763-02b7cfcf-9cd5-46a5-8bd4-24f5d2576a86.png)
