# Auto Resize Photos (photos-resize 3.2)

Micro.blog plug-in for wiwi.kiwi. Serves a smaller copy of each uploaded photo in posts through Micro.blog's resize endpoint. Four or more photos in a row become a gallery. Tapping a photo opens the original in a pop-up. It works on old and new posts, without editing them.

## Install

1. If an earlier "Auto Resize Photos" is installed, remove it first.
2. Put the contents of this folder in a GitHub repo, with `plugin.json` at the top level of the repo.
3. While signed in to Micro.blog, open https://micro.blog/account/themes/new?plugin=1 - the new plug-in form. Give it a title, paste the repo's URL into Clone URL, choose the site and add it.
4. Wait for the rebuild, then open a photo post and tap a photo.

## Update

Push the change to the GitHub repo, then use "Pull from GitHub" on the plug-in's page in Micro.blog. It replaces the plug-in's files with the repo's version and rebuilds the site.

## Uninstall

Remove the plug-in in Micro.blog, then check that the site rebuilds. Posts are never changed, so the site goes back to how it was.

## Settings

- Width of landscape photos in pixels - default 1024, so a 4:3 photo is 1024x768.
- Width of portrait photos in pixels - default 768, so a 3:4 photo is 768x1024.

Use whole numbers from 100 to 9999. If a setting has no usable number in it, the default is used.

These widths apply to single photos and the first photo of a gallery. Gallery tiles are always 600 wide (landscape) or 450 wide (portrait).

## Galleries

- Four or more photos with nothing between them become a gallery. The first photo shows whole at full width, and the rest are square tiles underneath, three across. To choose the big photo, put it first in Sunlit.
- Text between photos splits them up. Each group of four or more is its own gallery, and smaller groups stay as single photos.
- The arrows in the pop-up go through that gallery only, including the big photo.
- Anything else between photos also splits a group: a linked image, gif, video, photo collection, an image already using the resize endpoint, or extra HTML. If any photo in a group has its own `style`, the whole group is left as single photos.

## How it tells portrait from landscape

It reads the width and height that Sunlit puts on each photo. If height is greater than width, the photo is portrait. Square photos, and images with no size on them, use the landscape width.

## What it changes

- Changes: jpg, png and webp files under `/uploads/` in posts, on the home page, post pages and category pages.
- Leaves alone: standalone pages such as About and Reading, book covers, photo collections, gifs, images inside a link, images already using the resize endpoint, the /photos/ grid, and the RSS and JSON feeds. Titled posts cut short with `<!--more-->` or summaries show no resized photos until you open the post.

## Maintenance

The three templates are copies of Mythos 1.4.14 with `{{ .Content }}` replaced by `{{ partial "photos-resize.html" .Content }}`. `term.html.html` is a copy of `_default/list.html`. If Mythos changes `index.html`, `post/single.html` or `_default/list.html`, copy them again and make the same replacement.

They are named `.html.html` on purpose, so they win whichever order Micro.blog loads the theme and plug-ins in. That means they also win over your own edits to `index.html`, `post/single.html` and (on category pages) `_default/list.html` in a custom theme. If you edit any of those, make the same edit here.

`photos-resize-tap.html` holds the gallery's styles as well as the pop-up script. It also starts loading photos two screens before they scroll into view, because Firefox waits until they are 600px away and galleries showed gaps. It also trims the sideways overflow of the theme's header (`.site-header`), because the closed menu made pages wider than the screen on Android and pop-ups opened too big. The menu itself is unchanged.

The pop-up belongs to the Photo collections plug-in. If that is removed, tapping a photo goes straight to the original file instead.

Tested on Hugo 0.91.2 and 0.117.
