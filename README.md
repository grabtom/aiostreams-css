# aiostreams-css

Small CSS mods for the AIOStreams apps (web, Android TV, desktop). One file = one feature, so each can be switched on and off on its own.

## Use

Settings → Theme → CSS → **CSS from the community or an address**: paste the raw address of a file and press add. Each file is a separate item with its own switch. The app checks the file's hash and offers **Update** when the file changes.

Selectors checked against AIOStreams upstream `d5becebe9` (2026-12-07).

## Files

| File | What it does | Raw address |
|---|---|---|
| `fix/tv-rail-collapsed.css` | Collapsed TV rail: show the real buttons, so menu items hidden by hide/*.css stay hidden there. | https://raw.githubusercontent.com/grabtom/aiostreams-css/main/fix/tv-rail-collapsed.css |
| `hide/age-rating.css` | Hide the age rating (TV-G, PG-13, ...) on the title page and in the card preview, with its separator dot. | https://raw.githubusercontent.com/grabtom/aiostreams-css/main/hide/age-rating.css |
| `hide/imdb-score.css` | Hide the IMDb score. | https://raw.githubusercontent.com/grabtom/aiostreams-css/main/hide/imdb-score.css |
| `hide/picture-in-picture.css` | Hide the Picture-in-picture button in the player (the TV app has none; the browser keyboard shortcut stays). | https://raw.githubusercontent.com/grabtom/aiostreams-css/main/hide/picture-in-picture.css |
| `hide/player-speed.css` | Hide the playback speed button in the player. | https://raw.githubusercontent.com/grabtom/aiostreams-css/main/hide/player-speed.css |
| `hide/playlists.css` | Hide Playlists everywhere: main menu (all nav kinds), "Add to playlist" in title actions and item menu. With a TV rail, add fix/tv-rail-collapsed.css. | https://raw.githubusercontent.com/grabtom/aiostreams-css/main/hide/playlists.css |
| `hide/random-episode.css` | Hide "Random episode" in title actions and item menu. | https://raw.githubusercontent.com/grabtom/aiostreams-css/main/hide/random-episode.css |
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
| `style/filmweb-score-icon.css` | Filmweb score: the Filmweb logo in place of the yellow star. Only for a custom rating source named "Filmweb"; no effect in a build that already draws the source's own icon. | https://raw.githubusercontent.com/grabtom/aiostreams-css/main/style/filmweb-score-icon.css |
| `style/title-glass-panel.css` | Title page (not collections): title, scores and overview on a dimmed frosted-glass panel. On TV: no blur, darker. | https://raw.githubusercontent.com/grabtom/aiostreams-css/main/style/title-glass-panel.css |

`perf/` rules apply only on TV (`[data-tv]`).
