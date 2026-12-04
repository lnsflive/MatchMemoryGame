# MEMORY MATCH GAME

### `High Score Game - With working leaderboard`

Complete matching game done with native support in mind. Built with Quasar and can be exported for Mobile, Web, PWA or Desktop.

Visit official game at: [Memory Match Game](https://jaimegonzalezjr.com/games/memory/).

<!-- original-version -->
## Original version

<img src="src/assets/ss1.png" alt="Original Memory interface" width="320" />

Earlier screenshots are preserved here; current screenshots remain below.

<details>
<summary>More original screenshots</summary>

<img src="src/assets/ss2.png" alt="Original Memory screenshot 2" width="320" />

</details>
<!-- /original-version -->

## Built With
* Quasar (Front-End/Styling)
* Strapi Headless CMS (Back-End)

## Current screenshots

![Desktop game with matched pairs, a revealed card, and game statistics](docs/screenshots/desktop.png)

<img src="docs/screenshots/phone.png" alt="Phone gameplay with four columns of cards" width="320" />
<img src="docs/screenshots/leaderboard.png" alt="Leaderboard with the current player's personal best" width="420" />

[Tablet gameplay](docs/screenshots/tablet.png) · [Phone landscape gameplay](docs/screenshots/landscape.png)

These captures use sample accounts and scores. Regenerate them from the current UI with
`npm run screenshots`, or `npm run screenshots:docker` on hosts without Chromium's system libraries.

## Build Setup

```bash
# install dependencies
$ npm install

# serve with hot reload at localhost:8080
$ npm run webDebug
```

## Tests

The test tools require Node.js 22.12 or newer.

```bash
# Vitest unit tests and the existing auth checks
npm test

# Playwright browser test
npx playwright install chromium
npm run test:e2e

# Linux fallback when browser system libraries are unavailable
npm run test:e2e:docker
```

Linux hosts also need Chromium's system libraries. On supported distributions,
install them with `npx playwright install-deps chromium`.

## Google account login and Web Station deployment

The browser uses native Strapi REST with a shared strapi_jwt local-storage bearer token. Google returns to this app's own `/games/memory/` callback. The reusable account client and form are served from `https://api.jaimegonzalezjr.com/auth/client.v1.js` and maintained in the Strapi repository. Native game collections enforce account ownership on the server. Existing anonymous names require administrator migration. API_BASE_URL defaults to https://api.jaimegonzalezjr.com.


Account controls mount inside this app's own layout. Strapi Content Manager → OAuth Applications configures callback/return URLs, Google/password options, registration, and shared/separate sessions. Current configuration is Google with shared login. No provider secrets belong in frontend environment files.

## Local configuration and publishing

Normal builds use `/` as their base path. Set `APP_BASE_PATH` in the build environment to host under a subdirectory; unset or empty leaves the default. Set `API_BASE_URL` for the compatible shared-account backend. Environment values are embedded during the build. Private `.env` overrides are ignored by Git; only `.env.example` is tracked.

Build the application using its normal npm build/generate command, then publish the completed static output with your own hosting tools. Personal paths and settings belong in the ignored repo-local `.env`, outside version control. Configure the backend OAuth application registry with this deployment's own callback and return URLs. Browser route guards do not replace backend ownership checks.

### Output directory override

The ignored repo-local `.env` can set `BUILD_OUTPUT` to a directory. Unset or empty keeps the framework's normal output folder. The framework cleans that output during generation/build, so obsolete files do not accumulate.

A local installation can point `BUILD_OUTPUT` directly at its hosted app directory and use the normal npm build/generate command without a deployment script. A failed build can leave that directory incomplete until the next successful build. Keep persistent data outside the build output. Personal paths and environment overrides remain untracked.

## Cover artwork

[Project cover artwork and provenance](docs/cover-art/README.md). Gameplay and application screenshots remain separate from the illustrated cover.
