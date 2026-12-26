# The Birthday Room

How many people until two share a birthday? People guess 183. The answer is 23, and you can watch it happen.

**Live site:** https://vadym-rogynskyi.github.io/birthday-room/

![Screenshot of The Birthday Room](cover.jpg)

## What it does

- Fill a room one guest at a time on a ring calendar
- Run ten thousand parties and compare with theory
- Count the pairs, which is the real secret
- Test your own guess
- Why the same math worries cryptographers

## How it is built

Plain HTML, CSS and JavaScript with no framework, no build step and no tracking. Fonts are open source and hosted in this repository. To run it locally, serve the folder (for example `python3 -m http.server`) and open `index.html`.

| File | Purpose |
| --- | --- |
| `index.html` | Page structure and text |
| `style.css` | Layout, type and color |
| `app.js` | All the behaviour specific to this site |
| `kit.js` | Small helper functions |

Built by Vadym Rogynskyi with Claude.
