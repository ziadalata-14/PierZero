# Pier Zero — Quest 3 playable VR update

Build: `a9d87ff670012c3d446b01bd47c50049255016e5`. This ZIP is a static GitHub Pages site with 127 pinned local assets. It does not upload or publish itself.

## Replace the previous build

Extract everything into the folder your existing GitHub Pages site serves. Replace matching files, not just `index.html`; keep the new `index.html` next to `assets/` and `fonts/`. In GitHub Desktop, commit the changes and select **Push origin**. Wait for Pages to deploy, then close the old tab and reopen your HTTPS game URL in Quest Browser. No need to upload files one by one. For a new repository, use Settings → Pages → Deploy from a branch and choose the branch and folder containing `index.html`.

If the old single-click VR entry still appears, check `BUILD_VERSION.txt` next to `index.html` on the deployed site; its contents should match the build above. Try reloading the page or opening a new tab after the deployment has finished.

## Choose a mode and enter

Open the game's **HTTPS** address in Quest Browser, not `index.html` as a local file. Select **Enter Quest VR** on the flat title screen, choose **Onslaught** (survive waves) or **Deathmatch** (compete against bots), then select **Start Onslaught in Quest VR** or **Start Deathmatch in Quest VR** and allow the headset session. Both modes use **Kestrel Terminal**; there is no separate map to unlock or select. Choosing a mode alone does not enter VR. Desktop play uses the title screen's ordinary mode buttons.

In a VR match, leave both sticks centered first. You should be standing at a spawn point with your starting rifle, without the title demo moving you. After the countdown, use the **left stick** to walk, release it to stop, and flick the **right stick** to snap-turn. **Look to aim** using the aiming dot and use the **right trigger** to fire; aiming in this build follows the headset, not the orientation of the hand controller. Click the **left stick** to return to the flat pause menu. **Resume Quest VR** continues the same run. Dynamic shadows are turned off in immersive mode without changing your desktop quality preference.

If you feel dizzy, remove the headset rather than trying to finish the test. Only try again when you feel well; end the session if discomfort returns. Desktop simulation cannot verify comfort, tracking quality, controller feel, or frame rate on a physical Quest.

## Test scope

The site is packaged only after desktop checks of both modes on a plain static server under a repository-style subpath. Development checks also exercise simulated XR behavior; these are not headset tests. No physical Quest 3 or measured headset frame rate is available here. Do not keep testing if you are dizzy.

For a desktop test, serve the extracted directory (for example `python3 -m http.server 8080`) and open `http://localhost:8080/`. Do not double-click the HTML file. Quest WebXR needs an HTTPS site.
