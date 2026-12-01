# Game privacy policies

A plain GitHub Pages site that hosts the privacy policy of each phone game, plus the `app-ads.txt`
file AdMob checks. Everything here is public on purpose: the policies and the `app-ads.txt` line
only. Never put game files, art, keys or passwords in this folder.

```
index.html            list of the games, with links
app-ads.txt           AdMob publisher line (pub-8162538062047273)
.nojekyll             tells GitHub to serve the files as they are
come-by/index.html    Come By! policy
deep-haul/index.html  Deep Haul policy
echo/index.html       Echo: Flappy Bat policy
getaway-driver/index.html
snoozle/index.html
starclump/index.html
vatborn/index.html
```

Each `index.html` in a game folder is an exact copy of that game's `store/privacy_policy.html`.

## Putting it online (GitHub website only, no git needed)

Your GitHub username is `billingtonbuster-droid`, so the site is `https://billingtonbuster-droid.github.io`.

1. **Create the repository.** On github.com, top right **+** › **New repository**. Name it exactly
   `billingtonbuster-droid.github.io` (all lower case), set it to **Public**, leave "Add a README" unticked, and
   click **Create repository**. It must be this name: only this "user site" is served at the root
   of `https://billingtonbuster-droid.github.io`, and AdMob only looks for `app-ads.txt` at the root.
2. **Upload the files.** On the new repository's page click **uploading an existing file**. Open
   this folder in File Explorer, select everything inside it (Ctrl+A: the game folders,
   `index.html`, `app-ads.txt`, `.nojekyll` and this README) and drag it onto the page. Wait for
   the list to finish, then click **Commit changes**. Check that the game folders show up in the
   repository. (If `.nojekyll` didn't come along, that's fine: the site works without it.)
3. **Turn on Pages.** In the repository: **Settings** › **Pages**. Under "Build and deployment",
   Source: **Deploy from a branch**; Branch: **main**, folder **/ (root)**; click **Save**. After a
   minute or two the page shows "Your site is live at `https://billingtonbuster-droid.github.io/`". (The
   **Actions** tab shows the deploy if you want to watch it.)
4. **Use the links.**
   - Each game's **Privacy policy URL** (Play Console › Policy › App content › Privacy policy, and
     AdMob's consent message): `https://billingtonbuster-droid.github.io/<game>/`, for example
     `https://billingtonbuster-droid.github.io/getaway-driver/`.
   - The **developer website** for every game (Play Console › Grow users › Store presence ›
     Store settings › Store listing contact details › Website): `https://billingtonbuster-droid.github.io`.
     AdMob reads `https://billingtonbuster-droid.github.io/app-ads.txt` from there. It can take a day or so
     after the app is live before AdMob shows app-ads.txt as found (AdMob › Apps › View all apps ›
     app-ads.txt tab).

Then open each link once in your browser to check it loads.

## The links

| Game | Privacy policy URL |
|---|---|
| Come By! | `https://billingtonbuster-droid.github.io/come-by/` |
| Deep Haul | `https://billingtonbuster-droid.github.io/deep-haul/` |
| Echo: Flappy Bat | `https://billingtonbuster-droid.github.io/echo/` |
| Getaway Driver | `https://billingtonbuster-droid.github.io/getaway-driver/` |
| Snoozle | `https://billingtonbuster-droid.github.io/snoozle/` |
| Starclump | `https://billingtonbuster-droid.github.io/starclump/` |
| Vatborn | `https://billingtonbuster-droid.github.io/vatborn/` |

Developer website (all games): `https://billingtonbuster-droid.github.io`
app-ads.txt: `https://billingtonbuster-droid.github.io/app-ads.txt`

## Changing a policy later

Edit the game's `store/privacy_policy.html`, copy it over that game's `index.html` here, then on
GitHub open the game's folder › `index.html` › the pencil (Edit), paste the new text and
**Commit changes** (or upload the new file into that folder with **Add file › Upload files**).
The site updates by itself within a few minutes. The address never changes, so nothing in Play
Console needs touching.

## Adding a new game

Make a folder here named after the game in lower case with dashes (for example `hailbreak`), put
the game's policy in it as `index.html`, add a line for it to the list in the top `index.html`,
and upload both on GitHub (**Add file › Upload files**, drag the new folder and the changed
`index.html` in, **Commit changes**). Its link is `https://billingtonbuster-droid.github.io/hailbreak/`.
