# A Little Thing For You

A small, static romantic webpage. No build step or dependencies are required.

## Add your photos

The “Reasons I adore you” section has four instant-photo frames. Add an `images` folder, then replace the `PHOTO 01` span inside each `.trait-photo` frame with an image, for example:

```html
<img src="images/funny.jpg" alt="A funny moment together">
```

Use a different image path and descriptive `alt` text for each one. You can edit the traits and captions beside them directly in `index.html`. The hero background and iMessage preview image are also set there if you want to change those later.

The “Nine Months Together” section uses five selected photos from the project folder in the same layout as the traits section. To change one, edit its image `src`, heading, and caption inside the second `.traits-grid` in `index.html`.

You can also edit the text directly in `index.html` to add her name, an inside joke, or a favorite memory.

## Preview locally

Open `index.html` in a browser, or run a local static server from this folder:

```sh
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Share in iMessage

The page needs to be hosted at a public HTTPS address before it can open on her phone. One simple option is to create a Netlify account and deploy this folder as a new site. Netlify will give you a public URL; send that URL in iMessage. The Open Graph title, description, and preview image are already included for the message preview. Social preview caches can take a little while to refresh after edits.