# Auto Resize Photos (photos-resize 3.4)

Micro.blog plug-in for wiwi.kiwi. Serves a smaller copy of each uploaded photo in posts through Micro.blog's resize endpoint. Four or more photos in a row become a gallery. Tapping a photo opens the original in a pop-up. It works on old and new posts, without editing them.

## What you need

- A Micro.blog blog using the [Mythos theme](https://github.com/MattSLangford/Mythos-Theme), version 1.4.14. The plug-in contains copies of three Mythos templates, so other themes would end up looking wrong.
- The [Photo collections](https://github.com/microdotblog/plugin-collections) plug-in, from Micro.blog's plug-in directory. It provides the pop-up. Without it, tapping a photo goes straight to the original file.

## Install

Do this on Micro.blog's website.

1. If an earlier version was added by hand, or from a different repo, remove it first.
2. Sign in to Micro.blog, then open https://micro.blog/account/themes/new?plugin=1 - the new plug-in form. Use the link, as there may be no button for it on the Design or Plug-ins pages.
3. Fill in the form:
   - **Title:** Auto Resize Photos
   - **Clone URL:** https://github.com/iswanz/photos-resize
   - **Site:** choose your blog, if you have more than one.
4. Press **Add plug-in**, then give the blog a few minutes to rebuild.
5. Reload your blog without the browser's saved copy: Ctrl+Shift+R, or Cmd+Shift+R on a Mac.

To use your own copy, put these files in a public GitHub repo, with `plugin.json` at the top level, and use that repo's address as the Clone URL.

### Check it is working

- Open a post with four or more photos in a row. The first should be large, with the rest as square tiles underneath.
- Point at a photo. The pointer should change to a hand, and "Open original photo" should appear after a moment.
- Tap a photo in a post with two or more. The pop-up should open, and its arrows should go through that post's photos only.
- Open a post with an older photo collection. It should work as it did before.

## Update

Micro.blog doesn't pick up changes from GitHub by itself, so there are two halves: push the new files, then pull them into Micro.blog.

### 1. Push the new version to GitHub

If the new version came as a zip, unzip it. The `-o` overwrites the last version without asking, which matters in editors such as Emacs that can't answer the prompt:

```bash
cd ~/Downloads
unzip -o photos-resize.zip
```

Copy the files into your local copy of the repo, and see what changed. Change the paths to match your computer:

```bash
cd ~/path/to/photos-resize
cp -R ~/Downloads/photos-resize/. .
git status --short
```

If the list looks right, commit and push:

```bash
git add -A
git commit -m "Auto Resize Photos: describe the change"
git push origin master
```

### 2. Pull it into Micro.blog

1. Sign in to Micro.blog, then open https://micro.blog/account/themes - the list of your themes and plug-ins. Use the link, as the Design page may not have a button for it.
2. Click this plug-in's title in the list. Bookmark the page that opens, to come straight here next time.
3. Press **Pull from GitHub**, then OK. The message says it replaces local templates and removes files that aren't in the repo. That only means this plug-in's own files. Your posts, photos, custom CSS and footer aren't touched.
4. Give the blog a few minutes to rebuild, then reload it with Ctrl+Shift+R, or Cmd+Shift+R on a Mac.

### Undo an update

```bash
git revert --no-edit HEAD
git push origin master
```

Then pull from GitHub in Micro.blog again, as above.

## Uninstall

Remove the plug-in in Micro.blog, then check that the site rebuilds. Posts are never changed, so the site goes back to how it was.

## If something looks wrong

- **The home page still shows the old layout, or photos have no hand pointer:** the browser is showing a saved copy. Reload with Ctrl+Shift+R, or Cmd+Shift+R on a Mac.
- **There's no Pull from GitHub button:** you may be in the wrong place. The Open Theme button on the Design page opens your own theme, which may list only Custom CSS and Custom Footer. Open https://micro.blog/account/themes and click this plug-in's title instead.
- **Photos in a new post are slow the first time:** Micro.blog makes each small copy when someone first asks for it, which can take a second or two per photo. After that they load quickly.
- **Tapping a photo opens the file instead of the pop-up:** check that the Photo collections plug-in is still installed.
- **A group of photos hasn't become a gallery:** it needs at least four photos with nothing between them. See Galleries below.

## Settings

- Width of landscape photos in pixels - default 1024, so a 4:3 photo is 1024x768.
- Width of portrait photos in pixels - default 768, so a 3:4 photo is 768x1024.

Use whole numbers from 100 to 9999. If a setting has no usable number in it, the default is used.

These widths apply to single photos and the first photo of a gallery. Gallery tiles are always 600 wide (landscape) or 450 wide (portrait).

## Galleries

- Four or more photos with nothing between them become a gallery. The first photo shows whole at full width, and the rest are square tiles underneath, three across. To choose the big photo, put it first in Sunlit.
- Text between photos splits them up. Each group of four or more is its own gallery, and smaller groups stay as single photos.
- The arrows in the pop-up go through every photo in the post, whether or not it is in a gallery. A post with one photo has no arrows.
- A theme can use the pop-up for photos from several posts. If a photo's link has a `data-post` address, and a `data-date` if you like, the pop-up shows a line under the photo that goes to that post. The words are the photo's description. The wiwi.kiwi theme's year galleries use this.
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
