# Jungle Rescue

[![Jungle Rescue title card: Jungle Man swings on a vine at sunset above a caged frog and princess. Play free in your browser.](assets/social-preview.jpg)](https://imamhossain94.github.io/jungle-rescue/)

A one-button vine-swinging game for the browser. Swing from vine to vine, smash the cages, and bring every animal and princess home to the treehouse.

**[▶ Play it online](https://imamhossain94.github.io/jungle-rescue/)**. There is nothing to install, and it plays with a mouse, a touchscreen or a keyboard.

![Level 4 at sunset: Jungle Man smashes the elephant's cage while the freed tiger floats home in a bubble. A frog, a princess and a parrot are still waiting in their cages.](assets/screenshot.jpg)

## How to play

One button does everything: **tap**, **click**, or press **Space**.

- On the ledge, it makes Jungle Man jump for the nearest vine.
- On a vine, it makes him let go.

Everything else follows from that:

- **Vines catch him.** When he flies within reach of a vine he grabs it by himself. A vine's ring glows when a tap would hand him straight to it.
- **Aim with the dots.** While he swings, a dotted arc shows where he would fly if you let go right now. A green ring at the end of the arc means a vine will catch him.
- **Break the cages.** Touch a cage to smash it. The freed friend floats to the treehouse in a bubble.
- **Get home.** When every friend is free, land on the treehouse deck on the right to finish the level.
- **Mind the river.** Falling in costs one of three hearts, and so does touching a bat. He comes back on the last vine he held. The hearts you have left at the end are your stars.
- **Use the mushrooms.** They bounce him back up to the high vines. Purple ones bounce higher.

### Keys

| Key | Action |
| --- | --- |
| Space, ↑, W or Enter | Jump / let go |
| P or Esc | Pause and resume |
| R | Restart the level |
| M | Sound on or off |

## Levels

| # | Level | Time of day | Friends to free | What it adds |
| --- | --- | --- | --- | --- |
| 1 | First Swing | Morning mist | 3 | Passing from vine to vine |
| 2 | Leap of Faith | Emerald noon | 4 | Flying across a gap |
| 3 | Bouncy Caps | Golden hour | 4 | A low vine by the river and a mushroom to bounce back up |
| 4 | High and Low | Sunset | 5 | Two tiers of vines and a purple super-mushroom |
| 5 | Bat Hour | Twilight | 5 | Bats patrolling the air between the vines |
| 6 | The Great Rescue | First light | 6 | Everything at once, with two princesses |

Levels unlock in order. A level that beats you three times in a row offers a skip.

## Features

- Rope physics with real momentum: the rope goes slack and snaps taut, and he flies off with whatever speed he had when you let go.
- Six levels, each set at a different time of day.
- An original cast: Jungle Man, five kinds of animal (monkey, parrot, tiger, elephant, frog) and three princesses.
- Everything you see is drawn in code on a canvas. There are no image files.
- Music and sound effects are synthesised in the browser. There are no audio files.
- Plays with mouse, touch or keyboard.
- Always landscape. On a phone held upright the stage turns on its side, so you just rotate the phone.
- Stars, best times, unlocked levels and the sound setting are remembered in your browser.
- Pauses by itself when you switch tabs.
- Respects the "reduce motion" setting: no screen shake, camera sway, slow motion or somersaults.
- Lowers its own drawing resolution if a device struggles to keep up.

## Run it

The whole game is one file. Download `index.html` and open it in a browser. There is nothing to install and no build step. The `assets` folder only holds the two pictures used by this README and by link previews; the game doesn't need it.

The only thing it loads from the internet is two fonts from Google Fonts (Shrikhand and Grandstander). Offline it falls back to system fonts and plays the same.

### Hosting on GitHub Pages

The live copy at https://imamhossain94.github.io/jungle-rescue/ is served by GitHub Pages from the `gh-pages` branch. On every push to `main`, the [publish workflow](.github/workflows/publish.yml) moves `gh-pages` to the same commit, and the site updates a minute or so later. Don't commit to `gh-pages` directly, because the next push to `main` replaces it.

To host your own copy:

1. Put `index.html` in the root of a repository.
2. In the repository, open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, pick the `main` branch and the `/ (root)` folder, and save.
4. A minute or so later the game is live at `https://<your-username>.github.io/<repo-name>/`.

## Under the hood

Plain HTML, CSS and JavaScript in a single file of about 160 KB, with no frameworks or libraries.

- **Physics.** Jungle Man is a point mass on a rope that can go slack. The simulation advances in steps of at most 1/240 of a second, so a swing behaves the same at any frame rate. He keeps his own swing going to about 62° either side, which leaves you one decision: when to let go.
- **Vines.** Each vine is a chain of linked points (verlet integration). That is what makes it whip toward him when he grabs it and sway after he lets go.
- **Drawing.** Canvas 2D. The jungle is three layers painted once per level (far background, mid trees, and the near branches, platforms and treehouse), each with a soft shadow like cut paper. Water, vines, characters, particles and fireflies are drawn live on top. Friends, cages and mushrooms are cached as small sprites.
- **Sound.** Web Audio oscillators and filtered noise. It starts on your first tap or click, as browsers require.
- **Level checking.** While the levels were being built, a tap-only bot played each one through the same physics to confirm it can be finished without losing a heart. The tightest tap it needs has a window of about 130 ms.

## How it was made

This game was built in one conversation with [Claude](https://claude.ai), Anthropic's AI assistant, from the prompt below. The prompt set the goal and the feel. The one-button controls, the level layouts, the art style and the sound were choices Claude made while building it.

```text
Create a jungle-themed game in landscape orientation.
The jungle man’s mission is to rescue animals and princesses.
Gameplay Concept

* The game should be played in landscape mode.
* Use a beautiful, immersive jungle environment.
* The Jungle Man should be positioned on the left side of the screen.
* Princesses and animals should be placed at different locations throughout the screen.
* The Jungle Man should move using tree ropes, with swinging mechanics similar to the Cut the Rope game.
* The player must use the ropes and physics-based movements to reach and rescue the princesses and animals.
* After rescuing them, the Jungle Man must make his way to the right side of the screen to complete the level.

Game Feel & Visuals

* Implement smooth, realistic physics and rope-swinging mechanics.
* Create beautiful jungle environments with vibrant visuals.
* Make the gameplay energetic, exciting, and engaging.
* Ensure fluid animations, responsive controls, and satisfying rescue interactions.
```
