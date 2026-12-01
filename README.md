# base-devengines-off-of-nwjs

[![npm](https://img.shields.io/npm/v/base-devengines-off-of-nwjs)](https://www.npmjs.com/package/base-devengines-off-of-nwjs)

Updates the `devEngines` versions in your `package.json` so your Node.js version will match the version of Node.js built in to NW.js.


## Usage

1. Use a modern Node/npm version management tool that supports `devEngines`
   * [Proto](https://github.com/TheJaredWilcurt/blog/discussions/41)
1. In your repo run `npm pkg set scripts.postinstall="npx --yes base-devengines-off-of-nwjs@latest"`
1. Then run `npm install`
   * If it asks if you want to run `base-devengines-off-of-nwjs` press `enter` to confirm, this should only happen once

This will add a command to your npm scripts that will automatically run after any time you do an `npm install`. It will update the `devEngines` object in your `package.json` so the `node` value will match the version of Node in NW.js.


## Requirements

1. You must have `nw` listed in `dependencies` or `devDependencies`
1. `nw` must be installed in the `node_modules` folder
