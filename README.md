# User Scripts

<p>
  <a href="https://github.com/drylikov/Greasemonkey/actions/workflows/ci.yml">
    <img src="https://github.com/drylikov/Greasemonkey/actions/workflows/ci.yml/badge.svg?branch=drylikov" alt="CI" />
  </a>
  <a href="./LICENSE">
    <img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="License: MIT" />
  </a>
  <a href="https://developer.mozilla.org/en-US/docs/Web/JavaScript">
    <img src="https://img.shields.io/badge/JavaScript-ES2020-F7DF1E.svg?logo=javascript&logoColor=black" alt="JavaScript: ES2020" />
  </a>
</p>

User scripts for sites I tend to use a lot, usually to enhance repeat visits by reducing the amount of junk I need to scroll through.

These should be compatible with all the main [user script managers](https://greasyfork.org/en#home-step-1) (Tampermonkey, Greasemonkey, Violentmonkey).

## Scripts

| File | What it does | Metadata block |
| --- | --- | --- |
| `cookdandbombdhidetags.user.js` | Hides the tags section under page sections on Cook'd and Bomb'd | Missing |
| `cookdandbombdignoretopics.user.js` | Adds ignore controls for topics and forums using `localStorage`, plus a menu toggle for showing ignored rows | Missing |
| `eurogamer.user.js` | Declutters Eurogamer, hides comments, hides clicked articles on the homepage, and adds a **Mark all as read** button | Present (`@match https://www.eurogamer.net/*`) |
| `rllmukdeembedtwitter.user.js` | Replaces embedded Twitter iframes with direct links on rllmuk | Missing |
| `rllmukputeditlinksunderyourownposts.user.js` | Replaces the quote link with an edit link on your own posts on rllmuk | Missing |
| `rockpapershotgun.user.js` | Hides clicked posts and empty shelves on Rock Paper Shotgun and adds a **Mark all as read** button | Missing |
| `scrolltheatermodevideo.user.js` | Unpins YouTube's masthead and scrolls the page cleanly when theater mode is active | Missing |
| `vaultsavepasswordconfigurations.user.js` | Saves and autofills per-service password generator configurations using `localStorage` and a `<datalist>` | Missing |

## Validation

Run syntax checks locally with Node.js:

```bash
for file in *.user.js; do node --check "$file"; done
```

## License

[MIT](./LICENSE) © [Denis Rylikov](https://github.com/drylikov)
