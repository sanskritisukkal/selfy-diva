# Selfy Diva

Minimal white saree gallery. The only text on the page is the red `selfy diva` name at the top-left.

## Add photos
1. Upload all saree photos into `assets/sarees/`.
2. Open `assets/sarees.js`.
3. Add each photo's exact filename to the list, for example:

```js
window.SAREES = [
  "saree-01.jpg",
  "saree-02.png",
  "saree-03.webp",
];
```

GitHub Pages is a static host, so it cannot automatically list files inside a folder. The `assets/sarees.js` file tells the gallery which photos to display.

## Publish
Go to **Settings → Pages → Deploy from a branch → main → /(root) → Save**.

Site URL: https://sanskritisukkal.github.io/selfy-diva/
