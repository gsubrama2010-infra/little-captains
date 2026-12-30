# Little Captains

One-page website for Little Captains, a weekly multi-sport program in Toronto for kids aged 6 to 9.

Live site: https://gsubrama2010-infra.github.io/little-captains/

## What's in it

Everything is in `index.html`: the page, its styles and its scripts. There is no build step.

- The gym scene at the top and the equipment pictures on the season cards are drawn live in the browser with [Three.js](https://threejs.org/) r128, loaded from cdnjs. If Three.js can't load, plain wall and floor colours show instead.
- The balls use a small physics simulation (gravity, bounce, friction, rolling, collisions). Visitors who turn on "reduce motion" see a still scene.

## Before launch

Open `index.html` and fill in the settings near the top of the main script:

- `SITE.endpoint`: the address of a form service (for example Formspree), so the interest-list and question forms send. Until then the forms only show a preview of the message.
- `SITE.email`: alternatively, an address that visitors' messages go to by email.
- `PHOTOS.coach`: a path to the coach's photo, for example `photos/coach.jpg` (add the file to this repo).

## Hosting

GitHub Pages serves the `main` branch from the repository root. Push to `main` and the site updates within a minute or two.
