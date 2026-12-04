# Pier Zero — Quest 3 VR height-fix test build

This self-contained static site was exported from checkpoint `5ea9a9ac1211b65daed80e0ae21a478a1271a3d5`.
It includes all 127 pinned assets and relative URLs for GitHub Pages.
The VR title-screen camera rig is now at floor height, rather than 9 metres above the arena.
The desktop cinematic and active-match feet-based rig positioning are unchanged.
WebXR supplies the headset eye height through `local-floor`.

## Update your existing GitHub Pages repository

1. Extract this ZIP. Copy all extracted files and folders into your existing repository's Pages root, replacing the previous build. Keep `index.html` at that root beside `assets/` and `fonts/`.
2. In GitHub Desktop, review the changes, commit them and click **Push origin**. You do not need to upload files one by one. Do not upload the ZIP itself as the website.
3. Keep **Settings → Pages → Deploy from a branch → main → /(root)** (or your existing Pages folder/branch).
4. Wait for the deployment to finish, then close the old Quest Browser tab and reopen your HTTPS GitHub Pages site to avoid loading a cached old build.
5. Choose **Enter Quest VR** and permit immersive VR. Test both the title screen and a match after selecting Onslaught or Deathmatch and letting its countdown finish.

For a new repository, commit all extracted contents, then enable GitHub Pages with the branch and folder above.
Do not double-click `index.html` to test: a web server is required. For desktop testing, run `python3 -m http.server 8080` in the extracted folder and visit `http://localhost:8080/`. Quest WebXR requires the HTTPS GitHub Pages URL.

## Controls

- Left stick: move; right stick: 30° snap turn
- Right trigger: fire; grip: aim
- X: jump; Y: grenade; A: reload; B: overdrive
- Left stick click: pause

## Validation and limits

The source candidate passed all 34 automated tests, TypeScript, a clean-checkout production build and desktop Onslaught/Deathmatch smoke checks.
This package is separately checked from a plain static server beneath a repository-style subpath before delivery.
Physical Quest 3 tracking, height and controllers have not been hardware-tested by the assistant.
If you still float after the match countdown, report whether it occurs in Onslaught, Deathmatch or both, and whether you are standing or seated.
The managed Manus Preview showed an asset-fetch failure during checking; this package uses local copies and does not depend on those CDN routes.

This is a prebuilt static test site, not the editable TypeScript repository, and it has not been uploaded to your GitHub account automatically.
