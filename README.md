# Project repository

This repository now tracks `node_modules` purposely per your request.

Notes and recommendations:

- Committing `node_modules` increases repository size significantly and can lead to merge conflicts. It is generally recommended to rely on `package-lock.json` or `pnpm-lock.yaml` to reproduce exact dependency trees.
- If you need to include `node_modules` for offline installs or deployment, consider committing a packaged archive (zip) instead, or using a lightweight mirror.
- To add all current `node_modules` contents to git after removing it from `.gitignore`, run:

  git add -f node_modules
  git commit -m "Add node_modules"

- If your repository isn't initialized yet, run:

  git init
  git add .
  git commit -m "Initial commit"

Use this repository with caution. If you want, I can run the git commands here to add and commit `node_modules` now (I'll run them in a terminal)."