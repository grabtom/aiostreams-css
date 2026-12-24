# aiostreams-css

Small CSS mods for the AIOStreams apps (web, Android TV, desktop). One file = one feature, so each can be switched on and off on its own.

## Use

Settings → Theme → CSS → **CSS from the community or an address**: paste the raw address of a file and press add. Each file is a separate item with its own switch. The app checks the file's hash and offers **Update** when the file changes.

Selectors checked against AIOStreams upstream `d5becebe9` (2026-12-07).

## Files

| File | What it does | Raw address |
|---|---|---|
| `fix/score-alignment.css` | Scores in line with the year and genres beside them on the title page, in the hero and in the card preview, where they sit about 2 px too high. | https://raw.githubusercontent.com/grabtom/aiostreams-css/main/fix/score-alignment.css |
| `fix/tv-rail-collapsed.css` | Collapsed TV rail: show the real buttons, so menu items hidden by hide/*.css stay hidden there. | https://raw.githubusercontent.com/grabtom/aiostreams-css/main/fix/tv-rail-collapsed.css |
| `hide/age-rating.css` | Hide the age rating (TV-G, PG-13, ...) on the title page and in the card preview, with its separator dot. | https://raw.githubusercontent.com/grabtom/aiostreams-css/main/hide/age-rating.css |
| `hide/imdb-score.css` | Hide the IMDb score. | https://raw.githubusercontent.com/grabtom/aiostreams-css/main/hide/imdb-score.css |
| `hide/player-buttons.css` | Player buttons: hide playback speed and chapters. Bottom bar: audio, subtitles and versions on the left, playback in the middle, the rest on the right. | https://raw.githubusercontent.com/grabtom/aiostreams-css/main/hide/player-buttons.css |
| `hide/playlists.css` | Hide Playlists everywhere: main menu (all nav kinds), "Add to playlist" in title actions and item menu. With a TV rail, add fix/tv-rail-collapsed.css. | https://raw.githubusercontent.com/grabtom/aiostreams-css/main/hide/playlists.css |
| `hide/random-episode.css` | Hide "Random episode" in title actions and item menu. | https://raw.githubusercontent.com/grabtom/aiostreams-css/main/hide/random-episode.css |
| `hide/upcoming.css` | Hide the Upcoming row (episodes not aired yet) on the home page; the Calendar page still lists them. | https://raw.githubusercontent.com/grabtom/aiostreams-css/main/hide/upcoming.css |
| `hide/watch-party.css` | Hide Watch party everywhere: main menu (all nav kinds), title actions, player button. With a TV rail, add fix/tv-rail-collapsed.css. | https://raw.githubusercontent.com/grabtom/aiostreams-css/main/hide/watch-party.css |
| `perf/tv-bundle-glass-settings.css` | TV performance bundle: glass blur + the three settings mods in one file. Do not enable together with those single files. | https://raw.githubusercontent.com/grabtom/aiostreams-css/main/perf/tv-bundle-glass-settings.css |
| `perf/tv-bundle-player.css` | TV player bundle: no play flash, no player button transition, no pause screen fade, plus a pause/play circle in the middle of the screen. Do not enable together with those single files. | https://raw.githubusercontent.com/grabtom/aiostreams-css/main/perf/tv-bundle-player.css |
| `perf/tv-no-glass-blur.css` | TV: glass bars without backdrop blur (blur(24px) is expensive on a weak GPU). No effect when Theme -> Glass surface = Solid. | https://raw.githubusercontent.com/grabtom/aiostreams-css/main/perf/tv-no-glass-blur.css |
| `perf/tv-no-pause-screen-fade.css` | TV: pause screen shows at once, without the 700 ms opacity fade. | https://raw.githubusercontent.com/grabtom/aiostreams-css/main/perf/tv-no-pause-screen-fade.css |
| `perf/tv-no-play-flash.css` | TV: no full-screen flash on Play/Pause (motion.div scale animated in JS, features/player/feedback.tsx). | https://raw.githubusercontent.com/grabtom/aiostreams-css/main/perf/tv-no-play-flash.css |
| `perf/tv-no-player-button-transition.css` | TV: player buttons change focus/hover style at once, without a CSS transition. | https://raw.githubusercontent.com/grabtom/aiostreams-css/main/perf/tv-no-player-button-transition.css |
| `perf/tv-no-settings-panel-animation.css` | TV: settings panels show at once, without fade-in/slide-in. | https://raw.githubusercontent.com/grabtom/aiostreams-css/main/perf/tv-no-settings-panel-animation.css |
| `perf/tv-no-settings-tab-marker-motion.css` | TV: the active-tab marker (motion.span with layoutId spring) jumps instead of sliding. | https://raw.githubusercontent.com/grabtom/aiostreams-css/main/perf/tv-no-settings-tab-marker-motion.css |
| `perf/tv-no-settings-tab-transition.css` | TV: settings tabs change style at once, without a CSS transition. | https://raw.githubusercontent.com/grabtom/aiostreams-css/main/perf/tv-no-settings-tab-transition.css |
| `perf/tv-no-tooltips.css` | TV: no Radix tooltips (player and bar buttons); they are of no use with a remote. Already in `style/tv-netflix.css`. | https://raw.githubusercontent.com/grabtom/aiostreams-css/main/perf/tv-no-tooltips.css |
| `style/desktop-netflix-home.css` | Netflix-like home page and collections in the browser and desktop app, from 1024 px wide. [Needs two settings](#netflix-layout). | https://raw.githubusercontent.com/grabtom/aiostreams-css/main/style/desktop-netflix-home.css |
| `style/filmweb-score-icon.css` | Filmweb score: the Filmweb logo in place of the yellow star. Only for a custom rating source named "Filmweb"; no effect in a build that already draws the source's own icon. | https://raw.githubusercontent.com/grabtom/aiostreams-css/main/style/filmweb-score-icon.css |
| `style/title-glass-panel.css` | Title page (not collections): title, scores and overview on a dimmed frosted-glass panel. On TV: no blur, darker. | https://raw.githubusercontent.com/grabtom/aiostreams-css/main/style/title-glass-panel.css |
| `style/tv-netflix.css` | Netflix-like home page, collections and title page on TV, without tooltips. [Needs two settings](#netflix-layout). | https://raw.githubusercontent.com/grabtom/aiostreams-css/main/style/tv-netflix.css |
| `style/version-badges.css` | Version list: quality and source badges before the name, the description dimmed, language and cache badges at the bottom. Made for [the badge pack](#version-badges). | https://raw.githubusercontent.com/grabtom/aiostreams-css/main/style/version-badges.css |

`perf/` rules and `style/tv-netflix.css` apply only on TV (`[data-tv]`).

## Netflix layout

For `style/tv-netflix.css` and `style/desktop-netflix-home.css`:

- Set Hero = Rotates and turn on "Preview the card you rest on" (per device).
- Do not enable `style/tv-netflix.css` together with `style/title-glass-panel.css`.
- TV: while a trailer plays behind a title page, Up opens it. Press Back to return, or turn those trailers off in Settings → Trailers.

## Version badges

`badges/pl.json` is a badge pack for the version list: resolution, source (debrid, PL Streams, TB7, XT7), Polish and English audio and subtitles, cached or not. Add its address in Settings → Playback → Versions → Badges:

https://raw.githubusercontent.com/grabtom/aiostreams-css/main/badges/pl.json

- Resolution and source badges work with any formatter. The others read invisible marks in the description, so they need a formatter that writes them:

| Mark | Badge |
|---|---|
| U+2060 U+2061 | Polish audio |
| U+2060 U+2062 | English audio |
| U+2060 U+2063 | Polish subtitles |
| U+2060 U+2064 | English subtitles |
| U+200B U+2061 | Cached |
| U+200B U+2062 | Uncached |

- Use `style/version-badges.css` with it: without that file the app draws the images at most 16 px high.
- Images load from jsDelivr, which keeps a file for up to 7 days. For a changed image, use a new file name.
