# Third Place Social Poster: releases

Built copies of the **Third Place Social Poster** WordPress plugin. The code lives in a private
repository; this one only holds the releases, so WordPress sites can download updates.

## Installing

1. Download `thirdplace-social-poster.zip` from the [latest release](https://github.com/robAttrell/social-poster-releases/releases/latest).
2. In WordPress: Plugins → Add New → Upload Plugin, choose the zip, then Activate.
3. Open it at `/social-poster/` on your site (or Social Poster in the admin menu).
4. The Plugins page then shows one line to add to `wp-config.php`, which keeps the key that protects
   saved credentials out of the database.

Needs PHP 8.1 or newer and WordPress 6.0 or newer.

## Updates

Once installed, the plugin checks this repository's latest release and offers new versions on the
Plugins page, like any other plugin.

## Making a release

Put a new build in `incoming/` on `main`: `thirdplace-social-poster.zip` (from
`php/tools/build-plugin.sh <version>` in the code repository), `version.txt` (the version, like
`0.2.0`) and `notes.md` (what's new). The Release workflow checks the zip is that version, then
publishes the release tagged `v<version>` with the zip attached. Sites see it within a few hours.
Draft and pre-release releases are never offered to sites.
