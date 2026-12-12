# Interactive Christmas Tree

Single-file HTML adaptation of [Hwescon/christmas-tree-v17.6](https://github.com/Hwescon/christmas-tree-v17.6), with a deep-green background, a classic pine-green tree, and larger uploaded photo cards arranged around it.

## Run

Open the GitHub Pages site after deployment, allow camera access, and upload photos using **上传照片**. Photos are stored in the browser's IndexedDB and are not uploaded to the repository.

- Pinch to bring a nearby photo card forward.
- Open your hand to return the focused photo to its original place on the tree.
- Open palm scatters the tree; make a fist to bring it together.
- Use the **散开 / 聚合** controls or `Z` / `Space` keys as alternatives.

Camera gestures require a secure context (GitHub Pages or localhost), camera permission, and a working internet connection for the Three.js and MediaPipe CDNs.

## Deployment

GitHub Pages deploys `index.html` from the default branch using the workflow in `.github/workflows/pages.yml`.
