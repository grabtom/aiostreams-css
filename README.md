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
| `hide/player-buttons.css` | Player buttons: hide playback speed, Picture-in-picture (the TV app has none; the browser keyboard shortcut stays) and chapters; move Versions to the end of the row. | https://raw.githubusercontent.com/grabtom/aiostreams-css/main/hide/player-buttons.css |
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
| `perf/tv-no-tooltips.css` | TV: no Radix tooltips (player and bar buttons); they are of no use with a remote. | https://raw.githubusercontent.com/grabtom/aiostreams-css/main/perf/tv-no-tooltips.css |
| `style/desktop-netflix-home.css` | Browser and desktop app, windows from 1024 px wide: the home page and the rows inside a collection like `style/tv-netflix.css`: hero in a rounded box, tall posters without captions, Continue watching in 16:9, smaller tiles for collections, the preview under the pointer with its details below the picture, the same sizes in grids and rows of titles on other pages. Needs Hero = Rotates and "Preview the card you rest on" (per device) on. | https://raw.githubusercontent.com/grabtom/aiostreams-css/main/style/desktop-netflix-home.css |
| `style/filmweb-score-icon.css` | Filmweb score: the Filmweb logo in place of the yellow star. Only for a custom rating source named "Filmweb"; no effect in a build that already draws the source's own icon. | https://raw.githubusercontent.com/grabtom/aiostreams-css/main/style/filmweb-score-icon.css |
| `style/title-glass-panel.css` | Title page (not collections): title, scores and overview on a dimmed frosted-glass panel. On TV: no blur, darker. | https://raw.githubusercontent.com/grabtom/aiostreams-css/main/style/title-glass-panel.css |
| `style/tv-netflix.css` | TV laid out like Netflix (checked against upstream `ed9d6355d`). Home page and the rows inside a collection: hero in a large rounded box, the focused row always at the top of the screen, posters half the screen high without captions, the focused one opened to 16:9 with its details below while the rows under it move down, Continue watching in 16:9, small tiles for collections; the same sizes in grids and rows of titles on other pages (Discover, favourites, search, people, More like this). Title page (not collections): art over the whole screen and no poster, details on the left, Play / Play from the start / Trailer one under another, the other actions as icons that show their name with focus, large episodes, seasons with posters as pills; hides the tagline, the show's status and genres after the third. Needs Hero = Rotates and "Preview the card you rest on" (per device) on. While a trailer plays behind a title page, Up from any of its actions opens the trailer, so Play may take a press of Back first; Settings → Trailers can turn those off. Do not enable together with `style/title-glass-panel.css`. | https://raw.githubusercontent.com/grabtom/aiostreams-css/main/style/tv-netflix.css |

`perf/` rules and `style/tv-netflix.css` apply only on TV (`[data-tv]`).
