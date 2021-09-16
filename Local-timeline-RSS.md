Smalltown provides an RSS feed for a site's local timeline.

## Why

On Mastodon, you can access an RSS feed for individual accounts. Adding an RSS feed for a site's local timeline can enable staff, users, and potential users to view and display content from a site more easily.

## How

The RSS feed is available at the URL: `example.social/public.rss`. If the feed is only available to site staff, staff have to pass an access token like this: `example.social/public.rss?access_token=ACCESS_TOKEN`. Staff can obtain an access token by creating an application on the `example.social/settings/applications` page. It's recommended that you create a dedicated "RSS" application with read-only access.

The RSS feed is available to site staff only by default. To make it available to anyone, toggle the box in "Site settings".

<img width="689" alt="Screen Shot 2021-07-08 at 4 30 52 PM" src="https://user-images.githubusercontent.com/25374112/124986657-dd79b300-e009-11eb-9372-392f47cf7f50.png">