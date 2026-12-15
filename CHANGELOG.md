# Change Log
All notable changes to the OpenWebIcons project will be documented in this file.
This project adheres to [Semantic Versioning](http://semver.org/).

## [Unreleased]

## [2.1.0] - 2026-12-15
### Added
- Bluesky, Standard.site, AT Protocol, Tangled and Leaflet icons in a new ATmosphere group
- Blue colored variant of the Bluesky icon
- ShareOpenly icon in the Sharing & Feeds group

### Changed
- Updated the wordpress.org banner to a light background and made the icon background transparent
- Updated build and development dependencies, like Sass 1.109.0, @wordpress/env 12.3.0 and svgpath 2.7.2
- Releases are published to npm by the release workflow

### Fixed
- Fediverse symbol links now point to its website and source repository
- Formatted the WordPress readme's PHP example as a multiline code block
- Changelog validation now allows an Unreleased section above the latest numbered release

## [2.0.0] - 2026-09-16
### Added
- WordPress plugin that registers the icons with the icon library added in WordPress 7.1
- `label` for every entry in `icons.json`, used as the name in the icon picker
- `url` and `source` for the icons, linked on the docs page
- `npm run normalize:svg` to flatten newly added icons
- `scripts/fit-svgs.mjs` to fit a glyph into the shared icon box, and a check in `npm run validate` that catches glyphs outside the viewBox
- Banner, icon and screenshots for wordpress.org, rendered with `npm run build:wporg-assets`

### Changed
- Flattened the transforms in `svg/` into the path data, every icon is now a plain `<svg><path/></svg>`. The rendering is unchanged, verified against every icon and every font glyph
- The npm package now ships only `css/`, `font/` and `sass/`
- The font, the CSS and the SVGs are licensed under the OFL 1.1, the plugin under the GPL 2 or later. See `LICENSE.md`

### Fixed
- `npm run build` was broken since the fantasticon 4 update
- Akkoma, Castopod, Epicyon, GoToSocial, Indie, Lemmy, Misskey, Sharkey and WriteFreely were drawn partly outside the viewBox and got clipped in the Icon block

## [1.7.0] - 2026-02-19
### Added
- Added 40+ Fediverse project icons: Lemmy, PeerTube, Misskey, Akkoma, BookWyrm, Funkwhale, GoToSocial, Forgejo, Gitea, Owncast, Mobilizon, Castopod, Kbin, Firefish, Iceshrimp, Sharkey, Plume, Discourse, Nextcloud, Loops, Bonfire, Hometown, WriteFreely, Gancio, Glitch-soc, Soapbox, Snac, Honk, Epicyon, Drupal, SocialHome, Keyoxide, Streams, Takahē, Hubzilla Simple, Guppe, Ecko, Fedibird, ForgeFed, Gath.io, Ktistec, Relatica, Shuttlecraft, Flohmarkt, Inventaire, Disroot, Fedimarks, Fediverse Symbol, Seppo
- Icon sources: [JoinFediverse Wiki](https://joinfediverse.wiki/Category:Fediverse_projects_logos), [Fediverse Symbol](https://symbol.fediverse.info/en), [Fediverse Logo](https://gitlab.digitalcourage.de/twinkelicious/fediverse-logo)
- Added icon group system for organized browsing
- Added colored icon variants with brand colors
- Added trademark disclaimer to demo page

### Changed
- Reworked build system: replaced Grunt with npm scripts + fantasticon + dart-sass
- `svg/` is now the single source of truth for all icons
- `icons.json` is the authoritative icon metadata registry
- Auto-generated `sass/_vars.scss` from `icons.json`
- Auto-generated demo page at `docs/index.html`
- Migrated docs from gh-pages branch to `docs/` in main branch
- Fixed typo: renamed `hcard-sownload.svg` to `hcard-download.svg`
- Extracted missing `freesoftware.svg` from font

### Removed
- Grunt build system and all Grunt dependencies
- Bower and Component.js package manifests
- Font Squirrel generator config
- KSS-based styleguide
- Manual `source/` SVG font (fonts now generated from individual SVGs)
- Removed WebPlattform icon

## [1.6.2] - 2020-02-14
### Added
- Pleroma Icon
- Pixelfed Icon
- Movim Icon

## [1.6.1] - 2019-07-20
### Added
- ID4me Icon

## [1.6.0] - 2018-11-20
### Added
- JSONFeed Icon
- Fediverse Icon
- HubZilla Icon
- Pump.io Icon
- Friendi.ca Icon

## [1.4.3] - 2017-08-25
### Changed
- Added Mastodon Icons

## [1.4.2] - 2016-11-19
### Changed
- Updated IndieWeb Icons

## [1.4.1] - 2016-06-01
### Changed
- Updated remote-storage icon

## [1.4.0] - 2016-02-22
### Changed
- Added `openwebicons-*` prefix to the standard CSS files, to be able deprecate the `icon-*` prefix in the near future

## [1.3.3] - 2016-01-19
### Added
- WebPlattform icon
- DesignOpen icon
- OpenSourceDesign icon
- GNU Social icon

## [1.3.2] - 2015-05-18
### Added
- Ghost icon
- Diaspora icon
- Ind.ie icon

## [1.3.1] - 2014-11-28
### Added
- Unhosted icon

## [1.3.0] - 2014-11-28
### Added
- WordPress icon
- ownCloud icon
- Known icon
- BarCamp icon,
- IndieHosters icon
- C3S icon
- Mozilla icon

## [1.2.3] - 2014-09-21
### Added
- SIL OFL icon
- WebMention icon
- JavaScript (Community) icon
- WTFPL icon

## Chronological

* **2013-12-16**: Added Copyleft und GNU icons
* **2014-09-21**: Added SIL OFL icon
* **2014-06-02**: Added WebMention, JavaScript (Community) and WTFPL icon
* **2013-12-16**: Added Copyleft und GNU icons
* **2013-10-29**: Added SIL OFL icons
* **2013-08-22**: And added Tent icon
* **2013-08-14**: Optimized Webfinger icon and added JSON-LD and SVG icon
* **2013-08-06**: Added PubSubHubbub icon
* **2013-07-16**: Added Bitcoin icon
* **2013-06-29**: Added Webfinger icon
* **2013-03-20**: Added *Open Source Initiative* and RDF icons
* **2013-03-19**: More HTML5 icons, the git icon and the webhooks icon
* **2013-02-17**: IndieWebIcons icons
* **2013-01-30**: Microformats icons
* **2012-10-03**: Added markdown and ToS;DR icon
* **2012-09-29**: Added OData icon and made a nicer DataPortability icon
* **2012-09-28**: Added Persona icon, resized "simple" icons and fixed some page issues
* **2012-06-09**: Changed the FOAF and QR-Code icon
* **2012-06-09**: Added Information-Card and BrowserID icon
* **2012-06-04**: Added ePub, QR-Code, FOAF and OpenGraph icon
* **2012-05-30**: Added semantics and connectivity icon
* **2012-05-29**: Added XMPP, HTML5 and CSS3 icon
* **2012-05-29**: Changed from letters to the private unicode range
* **2012-05-23**: Added *Web Intents* Icon
* **2012-05-05**: Added *federated social web*, *DataPortability* and *Open Web Foundation* Icon
* **2012-05-03**: Initial Release

[Unreleased]: https://github.com/pfefferle/openwebicons/compare/2.1.0...HEAD
[2.1.0]: https://github.com/pfefferle/openwebicons/compare/2.0.0...2.1.0
[2.0.0]: https://github.com/pfefferle/openwebicons/releases/tag/2.0.0
[1.7.0]: https://github.com/pfefferle/openwebicons/compare/1.6.2...1.7.0
[1.6.2]: https://github.com/pfefferle/openwebicons/compare/1.6.1...1.6.2
[1.6.1]: https://github.com/pfefferle/openwebicons/compare/1.6.0...1.6.1
[1.6.0]: https://github.com/pfefferle/openwebicons/compare/1.4.3...1.6.0
[1.4.3]: https://github.com/pfefferle/openwebicons/compare/1.4.2...1.4.3
[1.4.2]: https://github.com/pfefferle/openwebicons/compare/1.4.1...1.4.2
[1.4.1]: https://github.com/pfefferle/openwebicons/compare/1.4.0...1.4.1
[1.4.0]: https://github.com/pfefferle/openwebicons/compare/1.3.3...1.4.0
[1.3.3]: https://github.com/pfefferle/openwebicons/compare/1.3.2...1.3.3
[1.3.2]: https://github.com/pfefferle/openwebicons/compare/1.3.1...1.3.2
[1.3.1]: https://github.com/pfefferle/openwebicons/compare/1.3.0...1.3.1
[1.3.0]: https://github.com/pfefferle/openwebicons/compare/1.2.3...1.3.0
[1.2.3]: https://github.com/pfefferle/openwebicons/compare/1.2.1...1.2.3
