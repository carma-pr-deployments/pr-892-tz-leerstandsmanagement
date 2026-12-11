# carma PR preview

This repository holds the preview build of one app from one pull request in [cismet/carma](https://github.com/cismet/carma). Its name says which: `pr-<number>-<app>`.

- Preview: `https://carma-pr-deployments.github.io/pr-<number>-<app>/`, also in the website field of this repository
- All open pull requests and their previews: https://carma-pr-deployments.github.io/

## How it works

- A pull request asks for previews with a line in its description, for example `deploy: ["geoportal"]` or `deploy: ["geoportal","stories"]`.
- On the first deploy, `pr-deployment.yml` in cismet/carma creates this repository from [deployment_template](https://github.com/carma-pr-deployments/deployment_template) and turns on GitHub Pages. Every new commit on the pull request replaces the `gh-pages` branch with a fresh build.
- When the pull request is closed, `pr-deployment-cleanup.yml` deletes this repository. `pr-deployment-sweep.yml` removes leftovers every night.

Nothing here is edited by hand; the source code is in cismet/carma. This file comes from deployment_template, the template every preview repository is created from.

## License

MIT, see `LICENSE`.
