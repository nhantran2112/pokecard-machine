# GitHub Pages Legal Site

This folder is a ready-to-publish static site for App Store review links:

- `privacy-policy.html`
- `terms.html`
- `app-ads.txt`
- `index.html`

## Required replacements

Before publishing, replace these placeholders in the files:

- App name: `PokeCard Machine`
- Developer name: `Nhan Tran`
- Support email: `ttnhan211202@gmail.com`
- AdMob publisher ID: `pub-4899854671466611`

Also update the Privacy Policy third-party services section to match your app's actual SDKs, for example AdMob, Firebase, RevenueCat, analytics, crash reporting, subscriptions, or none.

## Publish with GitHub Pages

1. Create a new public GitHub repository, for example `pokecard-machine`.
2. Upload all files from this folder to the repository root.
3. In GitHub, open `Settings` > `Pages`.
4. Under `Build and deployment`, choose `Deploy from a branch`.
5. Select branch `main` and folder `/root`, then save.
6. Wait for GitHub to publish the site.

Your URLs will look like:

- `https://YOUR_GITHUB_USERNAME.github.io/pokecard-machine/privacy-policy.html`
- `https://YOUR_GITHUB_USERNAME.github.io/pokecard-machine/terms.html`
- `https://YOUR_GITHUB_USERNAME.github.io/pokecard-machine/app-ads.txt`

For AdMob app-ads.txt, use the root URL of this site as your developer website in App Store Connect so AdMob can crawl:

`https://YOUR_GITHUB_USERNAME.github.io/pokecard-machine/app-ads.txt`
