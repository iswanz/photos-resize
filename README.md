# Auto Resize Photos (photos-resize 3.0)

Micro.blog plug-in for wiwi.kiwi. Serves a smaller copy of each uploaded photo in posts through Micro.blog's resize endpoint. Tapping a photo opens the original in the same pop-up as before. It works on old and new posts, without editing them.

## Install

1. If an earlier "Auto Resize Photos" is installed, remove it first.
2. Put the contents of this folder in a GitHub repo, with `plugin.json` at the top level of the repo.
3. In Micro.blog: Design → Edit Custom Themes → New Plug-in, and paste in the repo's URL.
4. Wait for the rebuild, then open a photo post and tap a photo.

## Uninstall

Remove the plug-in in Micro.blog, then check that the site rebuilds. Posts are never changed, so the site goes back to how it was.

## Settings

- Width of landscape photos in pixels - default 1024, so a 4:3 photo is 1024x768.
- Width of portrait photos in pixels - default 768, so a 3:4 photo is 768x1024.

Use whole numbers from 100 to 9999. If a setting has no usable number in it, the default is used.

## How it tells portrait from landscape

It reads the width and height that Sunlit puts on each photo. If height is greater than width, the photo is portrait. Square photos, and images with no size on them, use the landscape width.

## What it changes

- Changes: jpg, png and webp files under `/uploads/` in posts, on the home page, post pages and category pages.
- Leaves alone: standalone pages such as About and Reading, book covers, photo collections, gifs, images inside a link, images already using the resize endpoint, the /photos/ grid, and the RSS and JSON feeds. Titled posts cut short with `<!--more-->` or summaries show no resized photos until you open the post.

## Maintenance

The three templates are copies of Mythos 1.4.14 with `{{ .Content }}` replaced by `{{ partial "photos-resize.html" .Content }}`. `term.html.html` is a copy of `_default/list.html`. If Mythos changes `index.html`, `post/single.html` or `_default/list.html`, copy them again and make the same replacement.

They are named `.html.html` on purpose, so they win whichever order Micro.blog loads the theme and plug-ins in. That means they also win over your own edits to `index.html`, `post/single.html` and (on category pages) `_default/list.html` in a custom theme. If you edit any of those, make the same edit here.

The pop-up belongs to the Photo collections plug-in. If that is removed, tapping a photo goes straight to the original file instead.

Tested on Hugo 0.91.2 and 0.117.
