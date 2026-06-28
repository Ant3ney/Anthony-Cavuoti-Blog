# Anthony Cavuoti Blog

New Hugo blog for `anthonycavuoti.com`, configured for deployment at:

```txt
https://blog.anthonycavuoti.com/
```

## Template Choice

This site uses a custom Hugo template in `layouts/` instead of the older CleanWhite theme. I chose a Gerold-inspired blog template because the live `anthonycavuoti.com` site currently uses the Gerold personal portfolio style: dark background, Sora/Russo typography, compact header, blue gradient accents, and rounded portfolio cards.

## Run Locally

```bash
hugo server
```

Build for production:

```bash
hugo --cleanDestinationDir --gc --minify
```

## Images

The needed images are local under `static/assets/img/`:

- `logo/logo.png`
- `favicon.png`
- `hero/me.png`

Posts can define optional card images in front matter. The current published post intentionally does not define one.

## Hidden Or Commented-Out Parts

The following parts are intentionally hidden until they are ready:

- Search menu item is commented out in `hugo.toml`.
- Newsletter menu item is commented out in `hugo.toml`.
- Newsletter signup, comments, and site search footer area is commented out in `layouts/partials/footer.html`.
- The imported starter posts and unfinished draft posts were removed per request.

## Link Notes

The live external links used in navigation were checked on June 28, 2026:

- `https://anthonycavuoti.com/`
- `https://cdn.sanity.io/files/ld8etup6/production/516d5dae7e44e2ea76fcd78573e496289c7506c3.pdf`
- `https://calendly.com/anthonycavuoti/scheduleinterview`
- `https://github.com/Ant3ney`
- `https://www.linkedin.com/in/anthony-cavuoti-developer`

Internal links are generated through Hugo menus, page permalinks, and `relURL`.
