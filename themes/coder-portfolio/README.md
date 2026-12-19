# coder-portfolio

Minimal portfolio theme for Hugo, originally based on
[hugo-coder-portfolio](https://github.com/naro143/hugo-coder-portfolio) by Yusuke
Ishimi, which itself derives from [hugo-coder](https://github.com/luizdepra/hugo-coder)
by Luiz F. A. de Prá (MIT, see LICENSE.md). This copy has been rewritten: plain
HTML templates and one hand-written CSS file, no JavaScript, no CDN assets.

## Layouts

- `home.html` - hero, latest writing and projects
- `page.html` - prose pages (about, contact)
- `section.html` - list pages with pagination
- `projects/page.html` - projects index rendered from `data/projects.toml`
- `_partials/post-list-item.html`, `_partials/project-item.html` - list rows
- `rss.xml` - feed limited to the posts section

## Build

The site this theme ships with builds with any Hugo 0.163 or newer:

    hugo

## Config keys used

- `params.author`, `params.info`, `params.description`, `params.avatarurl`
- `params.social` (`name`, `url`, `weight`)
- `menu.main`
