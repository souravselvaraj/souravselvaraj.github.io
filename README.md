# souravselvaraj.github.io

Source for [souravselvaraj.github.io](https://souravselvaraj.github.io).

- `index.html` and `stylesheet.css`: the home page, built on [Jon Barron's template](https://github.com/jonbarron/jonbarron.github.io).
- `projects/*.md`: project pages, rendered through `_layouts/project.html`.
- `projects/scrub.html`, `projects/cadence.html`: paper pages, built on the [Nerfies](https://nerfies.github.io/) template (CC BY-SA 4.0).
- `redirects/`: forwards old URLs (`/cv/`, `/publications/`, `/blog/`, …) to their new homes.

Build locally with Jekyll 4.4 (no plugins): `jekyll build`. Pushing to `main` runs `.github/workflows/deploy.yml`, which publishes `_site` to the `gh-pages` branch.
