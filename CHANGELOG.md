# Changelog

All notable changes to Stux.Group's status page (status.stux.group) are documented here. Since
v26.10.23 it uses [Date Versioning](https://datevers.ing) (`YY.MM.DD`, the UTC release date, with
`-1`, `-2`… for later releases the same day); earlier releases used Semantic Versioning.

## v26.12.11

### Added

- **ICO registration.** The legal pages say Stux Group Ltd is registered with the UK Information Commissioner's
  Office as a data controller, registration number ZC302579 (`legal.company` in `.githup.yml`, effective
  11 December 2026)

## v26.11.21

### Fixed

- The deploy no longer fails when GitHub briefly can't find the page it just uploaded ("Fetching artifact metadata failed", then "No artifacts named github-pages were found"). This happened in short bursts on GitHub's side across every brand's status page on 20 and 21 November 2026. If the first deploy attempt fails, the workflow now waits 30 seconds and tries once more, and fails only if the retry fails too.

## v26.11.15-1

### Changed

- **Three-branch flow: `test` → `staging` → `main`.** Work and releases stay on `test`; `staging` only changes
  through a pull request from `test`, and `main` (live) only through one from `staging`. `commit.sh` /
  `commit.bat` refuse to run on `staging` or `main`, and print the push command and both `gh pr create` commands.
  CI also runs on `staging` pushes and on pull requests into `staging`; deploys still come only from `main`.
  CONTRIBUTING's "Branches and going live" and the README describe it
- The status workflow's `*/5` schedule comment says GitHub runs it best-effort and often less often, instead of
  "a little late". The schedule itself is unchanged

## v26.11.15

### Added

- `dev-server.sh`/`.bat` accept `--lan`: the dev server listens on `0.0.0.0` so phones and other
  devices on the local network can open it, and prints the addresses to open (one per IPv4 address, minus
  loopback). Without it, the server stays on `127.0.0.1` only

## v26.11.13-1

### Fixed

- The registered office ends "England, United Kingdom": 124 City Road, London, EC1V 2NX, England,
  United Kingdom

## v26.11.13

### Changed

- The Imprint shows Stux Group Ltd's new registered office, 124 City Road, London, EC1V 2NX, England
  (`legal.company` in `.githup.yml`); the legal pages' effective date is 13 November 2026

## v26.11.08

### Changed

- The page description and README say "checked regularly" instead of "checked every 5 minutes": GitHub runs
  the 5-minute schedule best-effort, often less often, and the page now shows the real check rhythm. The
  `.githup.yml` comment says so too; the schedule itself is unchanged

## v26.11.07

### Changed

- The StuxAPIs Status monitor's description names FlashView

## v26.11.06-4

### Added

- A **Branches** section in `CONTRIBUTING.md`: work on `test`, reach `main` only through a pull request that needs CI to pass and is merged by Leo, with release commits and tags made on `test`
- A CI workflow (`.github/workflows/ci.yml`) that runs the tests on pushes to `main` and `test` and on pull requests
- Monitors for every live Stux.Group site: Date Versioning under Services & tools, and a new Templates & redirects group with Stux.Group Soonpage, Maintenancepage and Servicepage and stuxgroup.github.io

### Changed

- `README.md`'s Versioning section says releases are tagged on `test` and go live when the pull request into `main` is merged

## v26.11.06-3

### Changed

- `CONTRIBUTING.md` and `README.md` describe the branch flow: work and release tags on `test`, reaching `main` (and
  the live page) through a pull request
- `README.md` explains where the page's logo and favicon come from (the badge icon on services.stux.group)

## v26.11.06-2

### Changed

- **Stuxedo has one link, Stuxedo Status** (status.stuxedo.com), Stuxedo's status landing page. It replaces the
  two links straight to its server status (status.stuxedo.net) and its web hosting status (stuxedostatus.com),
  which the landing page leads to.

## v26.11.06-1

### Added

- **Stux.Cloud Status** (status.stux.cloud) is linked under Elsewhere, after Stux.Dev Status.

### Changed

- The Stuxedo link is now **Stuxedo Server Status**, its new name: status.stuxedo.net covers Stuxedo's servers.

### Removed

- The Brands group and its Stux.Cloud monitor: Stux.Cloud has its own status page now, so every brand is linked
  under Elsewhere instead of being checked here.

## v26.11.06

### Changed

- **The page's logo and favicon are Stux.Group Status's own badge icon** (the Stux.Group mark with a heartbeat
  badge, as on services.stux.group) instead of the plain Stux.Group icon. The README's header shows it too, under
  the full name, Stux.Group Status.
- `commit.sh` and `commit.bat`'s push hints name the `test` branch: releases reach `main` through a pull request.

## v26.10.23

### Added

- `tests/run.sh`, a dependency-free test runner, with a test that `VERSION.md` is a valid Date Version, a real calendar date, and matches the newest `CHANGELOG.md` heading

### Changed

- **Status now uses [Date Versioning](https://datevers.ing) instead of Semantic Versioning.** Versions are the UTC release date as `YY.MM.DD`, with `-1`, `-2`… for further releases the same day, so this release follows v1.9.0 as v26.10.23. `commit.sh` / `commit.bat` refuse a `VERSION.md` that isn't a valid Date Version or is dated in the future (UTC), and warn when it's dated before today
- `CONTRIBUTING.md` no longer mentions a hand-made `site/` folder: GitHup generates the legal pages and 404 page from `.githup.yml`

## v1.9.0

### Added

- Elsewhere links every brand's own status page, in the Stux.Group website's order: Stuxedo Status (new, status.stuxedo.net) and Stuxedo's web hosting status (stuxedostatus.com), Stux.Dev, StuxAPIs, Stux.Music, Stux.Digital, Stux.Design and Stux.Games Status, then Ream.st Status

### Changed

- The logos and icons in the Markdown docs follow GitHub's light or dark theme, using each brand's `-light`/`-dark` files
- Brands only checks brands without a status page of their own yet (now just Stux.Cloud); Stux.Dev, Stuxedo and Stux.Music are checked on their own status pages

### Removed

- The Servers group (robo1, tiny1, kitt1, mixr1, down1 and their certificate checks) and the Stuxedo site monitor: they're hosted by Stuxedo and now checked on Stuxedo Status, which took their history and slugs, so the Stuxedo and Stux.Cloud region pages keep their live status. Their data, and the Stux.Dev and Stux.Music monitors' data, is removed from `data/`

## v1.8.1

### Changed

- The Servers group checks every server under its new `stuxedo.net` name (e.g. `down1.servers.us.stuxedo.net`) instead of `stux.cloud`, for both its instance page and its certificate check. The monitor names, and so their slugs and uptime history, are unchanged, so the Stux.Cloud and Stuxedo region pages keep working

## v1.8.0

### Added

- down1 (United States) in the Servers group: an up/down monitor for its instance page and its certificate check, now that it runs a web server like the other Stux.Cloud servers

## v1.7.0

### Added

- Up/down monitors for the Stux.Cloud servers robo1, tiny1, kitt1 and mixr1 (their instance pages), which the Stux.Cloud and Stuxedo region pages read for live status

### Changed

- The "Server certificates" group is now "Servers", holding each server's monitor and its certificate monitor (history is kept)

## v1.6.0

### Added

- A "Server certificates" group with a monitor for each Stux.Cloud server (robo1, tiny1, kitt1 and mixr1). Each server checks daily that every certificate it uses has more than 21 days left and publishes `certificates-ok.txt` while it does, so an expiring certificate shows as down and opens an incident Issue

## v1.5.1

### Changed

- `max_response_time` raised to 15 seconds (GitHup's new default), so a slow but working site is no longer shown as degraded

## v1.5.0

### Added

- A Ream.st Status link in the Elsewhere section

### Removed

- The Ream.st, Multi.st Twitch and Multi.st YouTube monitors: moved to Ream.st's own status page, status.ream.st

## v1.4.9

### Added

- An "Elsewhere" link section pointing to Stux.Dev Status, StuxAPIs Status and Stux.Music Status, for the services checked on their own brand's page

### Changed

- The Services group is now "Services & tools", matching services.stux.group, and holds GitHup, Multi.st Twitch and Multi.st YouTube
- Ream.st moved to Brands, and the Streaming group is gone (monitor history is kept)

## v1.4.8

### Changed

- GitHup moved from the Brands group to a new Services group, since it is a service, not a brand (its history is kept)

## v1.4.7

### Added

- A Stux.Cloud monitor (stux.cloud) in the Brands group, so its card on services.stux.group can show a live badge

## v1.4.6

### Removed

- The StuxAPIs group (SeasonalOverlaysLibrary, Kittens and SecretGen): moved to status.stuxapis.net

## v1.4.5

### Added

- A "StuxAPIs" group monitoring SeasonalOverlaysLibrary, Kittens and SecretGen (Lunar Calendar is not monitored because its site does not serve yet)

## v1.4.4

### Fixed

- A double blank line in `CHANGELOG.md`, so the Markdown files pass markdownlint

## v1.4.3

### Changed

- Opted in to GitHup v1.8.0's `fill-gaps` option (`repeat: 4`, `repeat-interval: 300`): when GitHub runs the 5-minute schedule late, a run now checks up to 4 times, 5 minutes apart, instead of once. A run that is on time still checks once. GitHub often runs the 5-minute schedule only every few hours. The check job's timeout is now 25 minutes

## v1.4.2

### Removed

- The copyright line in the status page footer: `site.copyright` is no longer set, as status pages don't need one

## v1.4.1

### Added

- A copyright line in the footer (Copyright © START–CURRENT HOLDER), from the new `site.copyright` setting in `.githup.yml`; it needs GitHup 1.7.0 or later

## v1.4.0

### Added

- A `legal:` block in `.githup.yml` (operator, company, contact, host, effective date): GitHup generates the **Boring Legal Stuff** hub at `/legal/` and its six sub-pages, a themed 404 page, `sitemap.xml`, `robots.txt` and `/sitemap/`, all in the status page's own template (needs GitHup v1.6.0, picked up through `StuxGroup/GitHup@v1`)
- The sitemap's base URL comes from `site.url: https://status.stux.group/`

### Changed

- The status page comes entirely from GitHup's template, with one version and one changelog: the footer shows only **Powered by GitHup vX.Y.Z**, linking to GitHup's changelog
- `dev-server.sh`/`.bat` and the workflow no longer copy `site/`, `CHANGELOG.md` or `VERSION.md` into the page; the dev server still builds with the local GitHup checkout, so the new pages show locally

### Removed

- The hand-made `site/` folder: the legal hub and sub-pages, the `/changelogs/` page (and `/changelog/` redirect), the 404 page and their shared assets. This repo keeps its own `CHANGELOG.md`, `VERSION.md` and tags
- `site.changelog` (and `site.legal`) from `.githup.yml`; `site.changelog` is deprecated in GitHup v1.6.0

## v1.3.0

### Added

- A **Created with** line in the footer of the hand-made pages (`/legal/`, `/changelogs/`, the 404 page): a heart, code brackets and a coffee mug, by Stux.Group

### Changed

- The dev-mode banner on the hand-made pages is the shared Stux site banner: a muted strip in the page's colours with a label chip and a faint icon pattern, replacing the yellow hazard stripes. It stays at the top and pushes the page down by its exact height, so it never covers anything, including on phones. In dev mode, `?banner=soon,maintenance,site` previews the other banner styles
- The dev banner is switched on by `dev-server.sh`/`.bat` (they write `assets/dev-mode.js` into the local build) instead of by looking at the hostname, so `--no-dev-mode` now hides it everywhere; the old `?nodev=1` is gone
- The footer's **Powered by GitHup** and service links are muted until hovered or focused, and footer logos are 28px and fade in without the hover glitch (the same filter functions in every state)
- `dev-server.sh`/`.bat` use a local GitHup checkout (`../GitHup` or `../../Stux.Group/GitHup`) when there is one, so local previews show the newest GitHup
- Needs GitHup v1.5.0 for the status page's own new banner and muted footer (it's picked up through `StuxGroup/GitHup@v1`)

## v1.2.0

### Added

- A **Changelogs** page at `/changelogs/` with two tabs: this status page's own changelog (with its version) and GitHup's (read live from its `v1` release), with each release's sections sorted into a fixed order and coloured type badges; `/changelogs/#githup` opens the GitHup tab, and `/changelog/` redirects to `/changelogs/`, keeping the `#tab`
- `CHANGELOG.md` and `VERSION.md` are now published with the site (the workflow and both dev servers copy them in), and pushes that change them rebuild the page

### Changed

- Monitors are grouped on the status page and in the README table, using GitHup v1.4.0's `groups`: **Stux.Group** (Stux.Group, Stux.Group Services, the media CDN), **Brands** (Stux.Dev, Stuxedo, Stux.Music, GitHup) and **Streaming** (Ream.st, Multi.st Twitch, Multi.st YouTube); slugs are unchanged, so every monitor keeps its history
- The status page footer now shows the GitHup version that built it (from GitHup v1.4.0)
- The status page footer's first link is now this page's version (`v1.2.0`), linking to `/changelogs/` (GitHup v1.4.0's `site.changelog`), replacing the **Stux.Group** link
- The `/legal` and 404 pages' footers match the status page: the version link to `/changelogs/`, Status, Report a problem and Boring Legal Stuff, then **Powered by GitHup | A Stux.Group Service** in place of the Stux.Group logo

### Fixed

- The README table's "Live status page" link pointed at `https://stuxgroup.github.io/Status/`; the workflow now passes GitHup's new `site-url` input so it links to `https://status.stux.group/`

### Removed

- The **All services** footer link, from the status page and the static pages; the footer's **A Stux.Group Service** link already goes there

## v1.1.0

### Added

- A **Current status** table in the README, kept up to date by GitHup's `readme` mode on every status page build: each service's status, 24 h / 7 d / 30 d uptime and 24 h response time, with a link to status.stux.group

## v1.0.0

### Added

- status.stux.group, a GitHup status page for Stux.Group's websites and services: Stux.Group, Stux.Group Services, the Stux.Group media CDN, Stux.Dev, Stuxedo, Stux.Music, Ream.st, Multi.st Twitch, Multi.st YouTube and GitHup, checked every 5 minutes
- `.github/workflows/status.yml`: a GitHup `check` every 5 minutes with incident Issues, then a build into `_site` with GitHup's `site-dir` input, deployed with `actions/deploy-pages` when a status changes, hourly and on pushes
- The **Boring Legal Stuff** hub at `/legal/` with Privacy Policy, Terms and Ethics, Cookies Policy, Imprint, Disclaimer and Opt-Out Preferences, and a `404.html`, styled to match the status page in light and dark themes
- A live status badge in the README, read from `data/summary.json`
- `dev-server.sh`/`dev-server.bat` that build the page from generated example data into `.dev/public` and serve it locally with `DEV_MODE` on by default (`--no-dev-mode` to opt out)
- `commit.sh`/`commit.bat` release scripts that read `VERSION.md` and tag `vX.Y.Z`
