# Compare Achievements

> This project helps compare achievements on different platforms [WIP] <br/>
> [Live - Compare Achievements](https://compare-achievements.ryan-brock.com/)

---

## Table of Contents

- [What's My Purpose?](#whats-my-purpose)
- [Technologies](#technologies)
- [Getting Started (Local Setup)](#getting-started-local-setup)
  - [Run Locally](#run-locally)
  - [Test](#test)
  - [GitHub Actions](#github-actions)
  - [Build](#build)
  - [Deploy](#deploy)
- [How to Contribute](#how-to-contribute)

---

## What's My Purpose?

This is a client side single-page Angular frontend created to help compare multiple friends' achievements on different platforms [WIP]. Steam only allows comparison of 1 user at a time and I found the refresh feature to not work as expected

---

## Technologies

- Framework: `Angular 22`
- Language: `TypeScript 6`
- Styles: `Tailwind CSS 4`
- Testing: `Karma 6`
- Runtime: `Node 24`
- Deployment: `GitHub Pages`

---

## Getting Started (Local Setup)

- Install [Node](https://nodejs.org/en) 24 (pinned in `.nvmrc`)
- Clone the [repo](https://github.com/rbrock44/compare-achievements)

### Run Locally

```
npm install
npm start
```

Opens at `http://localhost:4200`.

### Test

```
npm test
```

Unit tests run with Karma.

### GitHub Actions

- `deploy.yml`
    - Trigger: push to `master`
    - Steps: installs dependencies, runs unit tests (`ng test --watch=false --browsers=ChromeHeadless`), writes `.env` with the Steam key, builds with `npm run deploy`, adds the `CNAME`, publishes `dist/compare-achievements/browser` to GitHub Pages
    - Required secrets:
        - `STEAM_API_KEY`: Steam Web API key read by the server code

### Build

```
npm run build
```

Output goes to `dist/compare-achievements/`.

### Deploy

Pushing to `master` deploys through GitHub Actions. `npm run prod` builds and publishes from your machine with `gh-pages`, but CI is the normal path.

---

## How to Contribute

Found a typo or a small, obvious fix? Open a PR directly.
Want to change behavior or add something bigger? Open an issue first so we can talk it through before you put in the work.
