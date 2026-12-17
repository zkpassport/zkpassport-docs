# ZKPassport documentation

This site uses [Docusaurus](https://docusaurus.io/).

## Installation

Use Node.js 20 or newer and npm. Install the dependencies from the committed lockfile.

```sh
npm ci
```

## Local development

```sh
npm start
```

This starts the development server. Most changes appear in the browser as you edit.

## Build

```sh
npm run build
```

The static site is written to the `build` directory.

## GitHub Pages deployment

If you maintain a GitHub Pages deployment, first verify the target in `docusaurus.config.ts`. To deploy with SSH, run the following command.

```sh
USE_SSH=true npm run deploy
```

For HTTPS, substitute your GitHub username for `your-github-username`.

```sh
GIT_USER=your-github-username npm run deploy
```
