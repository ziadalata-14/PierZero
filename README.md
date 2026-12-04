# Pier Zero — Quest 3 GitHub Pages test build

This is a prebuilt static site from checkpoint `616cf6ae247111f9b882dab0dd05e2a2815b551d`. It includes the game's runtime media and uses relative asset URLs, so it can be hosted beneath a GitHub Pages repository path. The original Manus project was not changed.

## Deploy with GitHub Pages

1. Create an empty GitHub repository.
2. Extract **all** ZIP contents into the repository root. `index.html` should be at the root beside the `assets/` and `fonts/` folders.
3. Commit and push the files to the repository's `main` branch.
4. In the repository, open **Settings → Pages**. Choose **Deploy from a branch**, select `main` and `/(root)`, then save. Wait for GitHub Pages to finish deploying.
5. On Meta Quest 3, open Quest Browser and visit `https://<your-user>.github.io/<repository>/`. GitHub Pages serves HTTPS, which WebXR requires. Press **Enter Quest VR** and allow the browser's VR permission prompt.

The package is a static test build, not the editable TypeScript source repository. It does not deploy itself or create a GitHub repository. Physical Quest 3/controller behavior has not been hardware-verified by the author of this package.

## Controls

- Left stick: move; right stick: 30° snap turn
- Right trigger: fire; grip: aim
- X: jump; Y: grenade; A: reload; B: overdrive
- Left stick click: pause

Desktop Onslaught and Deathmatch remain available for comparison.
