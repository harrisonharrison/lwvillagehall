# Long Wittenham Village Hall website

A single-page static website for Long Wittenham Village Hall, built for GitHub Pages. It uses plain HTML and CSS, with a few lines of JavaScript for the mobile menu and the photo viewer. There is no build step, framework or database.

## Files

| File | What it does |
|---|---|
| `index.html` | All the page content: about, gallery, regular users, facilities, booking and contact |
| `style.css` | Colours, fonts, layout and the mobile/tablet styles |
| `img/` | Photos |

## Adding a photo to the gallery

1. Put the photo in the `img` folder (ideally around 1400px wide, as a .jpg).
2. In `index.html`, find the `PHOTO GALLERY` note and copy one of the blocks below it:

   ```html
   <a class="gallery-item" href="img/my-photo.jpg">
     <img src="img/my-photo.jpg" alt="A short description of the photo" loading="lazy">
   </a>
   ```
3. Change the file name in both places and write a short description.

The gallery lays itself out automatically however many photos there are.

## Adding a regular user

In `index.html`, find the `REGULAR USERS` note and copy one of the card blocks:

```html
<article class="card">
  <h3>Group name</h3>
  <p>When it meets (optional).</p>
  <a class="card-link" href="https://example.com/" target="_blank" rel="noopener">Find out more</a>
</article>
```

## Making other changes

1. Edit `index.html` (for wording) or `style.css` (for appearance).
2. Open `index.html` in a browser to check it.
3. Commit and push to the `main` branch. The live site updates within a minute or two.

The colours are set at the top of `style.css` (`--brick`, `--green` and so on), so they can be changed in one place.

## Hosting

Hosted with GitHub Pages, deployed from the `main` branch, root folder.

## Credits

Fonts: DM Serif Display and DM Sans, from Google Fonts.
