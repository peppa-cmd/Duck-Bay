# Duck Bay · Tiny tug, big trouble

A cartoon 3D arcade game for phone and desktop. Steer a tiny tug around the bay, collect rubber ducks into a towline and bring them home to the green harbour ring before the clock runs out. Speedboats cut your line and whirlpools drag you off course.

**Play:** https://peppa-cmd.github.io/Duck-Bay/ (once GitHub Pages is switched on, see below)

## Modes

- **Voyages:** six levels, each with a rescue target and two- and three-star scores.
- **Daily dash:** the same bay for everyone each day, 100 seconds. Finish a run to challenge a friend to race your ghost.
- **Free sail:** no clock and no speedboats.
- **Harbour Cup:** pass-and-play for 2 to 4 players on one device, 45 seconds each.
- **Boatyard:** stars unlock new paint for the tug.

## Controls

- Drag anywhere to steer and release to brake, or use WASD or the arrow keys.
- Tap the lightning button or press Space to boost.
- Press Esc or P to pause.

## Scoring

Yellow ducks score 100 and pink ducks 300. Every pair of ducks in the same tow adds 50, so five yellows together score 1,000. Bank five or more at once and every delivery in the next 10 seconds scores double.

## Ghost races

On a normally hosted copy (such as GitHub Pages), **Challenge a friend** copies a link that opens the same daily bay with your ghost. Where links can't carry the race, for example inside an embedded viewer or when the file is opened locally, it copies a race code instead. Your friend pastes it under **Daily dash → Race a friend's code**.

## Running it

It's a single self-contained `index.html` with no build step and no network requests. Open it in a current browser that supports WebGL 2. Progress is saved in that browser's local storage.

### GitHub Pages

Settings → Pages → Build and deployment → Source: **Deploy from a branch**, Branch: **main**, folder **/ (root)**. The game appears at the address above a minute or two later.

## Credits

- [three.js](https://threejs.org) r180, MIT licence (bundled; licence text at the end of `index.html`)
- [Nunito](https://github.com/googlefonts/nunito), SIL Open Font License 1.1 (embedded; licence text at the end of `index.html`)
