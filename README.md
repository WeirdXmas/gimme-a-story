# gimme-a-story

The "Gimme a story!" button on https://weirdchristmas.com/conthology-stories/ points here.
`index.html` picks one of the Weird Christmas Flash Fiction ConThology stories at random
(never the same one twice in a row) and redirects straight to it on weirdchristmas.com.

- `index.html`: the picker. The story list is the `STORIES` array inside it: `[url, title, author]`.
- `stories.json`: the same list as plain data, for reference.

To add a new year: append its stories to `STORIES` (and `stories.json`), commit, push.
GitHub Pages serves `main` at https://weirdxmas.github.io/gimme-a-story/
