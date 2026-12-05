# esteemworks.github.io

The website of EsteemWorks, a small family of free apps: StartQueue and DynaTones for Windows, Andito Launcher, Laterna
and EsteemWorks for Android TV (the app manager) for the TV.

Plain static HTML in English and German, one stylesheet, no JavaScript. It makes no requests to other hosts: the font
(Bricolage Grotesque, SIL Open Font License, in `assets/fonts`) and all images are part of the site. Light and dark
follow the color mode of the device.

| Path | Page |
| --- | --- |
| `index.html`, `de/index.html` | Home |
| `startqueue/`, `de/startqueue/` | StartQueue |
| `dynatones/`, `de/dynatones/` | DynaTones |
| `andito/`, `de/andito/` | Andito Launcher |
| `laterna/`, `de/laterna/` | Laterna |
| `android-tv/`, `de/android-tv/` | EsteemWorks for Android TV, the app manager |
| `imprint/`, `de/impressum/` | Imprint (draft) |
| `privacy/`, `de/datenschutz/` | Privacy (draft) |
| `catalog/` | The family catalog for the app managers: `android.json`, `windows.json`, `index.json`. Written by the workflow `Catalog`, not by hand |

## Preview

Open `index.html` in a browser. All links are relative, so the site works straight from the folder.

## Before it goes live

- Have the imprint and privacy pages checked (both languages); name, address and email are filled in
- The screenshots in `assets/img` (`startqueue-light.png`, `startqueue-dark.png`, `dynatones-light.png`,
  `dynatones-dark.png`) come from the apps' `docs/images`; replace them under the same names when they are taken again
- Versions and setup sizes on the app pages are written in the HTML; update them with each release
- The TV pages name no version: their buttons lead to each app's latest release. Their pictures come from the apps'
  own banner art, and the TV screens carry no third-party content: Andito's favorites show family and neutral tiles,
  Laterna's video pictures are blurred. Keep it that way when they are taken again
- The privacy pages (`privacy/`, `de/datenschutz/`), section "The apps", still describe StartQueue and DynaTones only;
  the TV apps need their part there, Laterna with the services it inherits from SmartTube

## Publishing

The site goes live through GitHub Pages at https://esteemworks.github.io/ only once this repository is made public and
Pages is switched on for the `main` branch. `.nojekyll` makes Pages serve the files as they are.

## The family catalog

`.github/workflows/catalog.yml` runs every hour (and by hand under Actions). It reads the public repositories of
`esteemworks`, takes each newest release that carries `esteemworks-app.json`, checks it with `tools/build_catalog.py`
and commits `catalog/` when an app changed. The rules are in EsteemWorks.Kit, `STANDARD.md`, section 11; the
builder's source, its format and a test without the network are in `esteemworks/app-manager`, folder `catalog/`.
The catalog holds only what the releases publish anyway; it adds no requests to the site's pages.
