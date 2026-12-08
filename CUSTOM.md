# Custom layer

This repository is a fork of `LynanBreeze/hexo-theme-linen` with personal
customizations. Keep personal behavior in the paths below so future upstream
merges only need to reconcile a small number of hooks.

## Custom modules

- `scripts/custom/helpers.js`: `getAssetPath` and `getCoverRatioStyle`
- `layout/partials/custom/`: badges, repost notice, quotes/poem TOC
- `source/linen-theme/css/custom.scss`: all personal CSS moved out of `linen.scss`
- `source/linen-theme/custom/`: custom branding and PhotoSwipe caption assets
- Custom page layouts: `layout/poem.ejs`, `layout/quotes.ejs`, `layout/travel.ejs`
- Standalone scripts: `scripts/asset-path-fix.js`, `scripts/live-photo.js`,
  `scripts/timeline.js`

## Upstream-owned files with small hooks

Keep these edits as small as possible:

- `layout/layout.ejs`: includes the custom quotes/poem TOC partial
- `layout/post.ejs`: cover ratio helper, asset path helper, custom partials,
  PhotoSwipe caption settings/imports
- `layout/series.ejs`: cover ratio helper
- `layout/partials/post-item.ejs`: asset path helper and badge partial
- `layout/partials/top-posts.ejs`: asset path helper and badge partial
- `layout/partials/related-posts.ejs`: asset path helper
- `layout/footer.ejs`: configurable footer logo
- `_config.yml`: custom stylesheet, icon/logo/footer-logo config

## Remaining vendor patches

These are small behavior patches against upstream implementation files. They
should be reviewed again whenever upstream changes the same area:

- `source/linen-theme/js/linen.js`: copy-to-clipboard text argument fix
- `source/linen-theme/css/lazyload.css`: loading/error asset paths and placeholder behavior

PhotoSwipe caption behavior is isolated under `source/linen-theme/custom/` and
loaded from `layout/post.ejs`.

## Front matter contract

The custom templates and badges understand these fields:

- `coverRatio`: e.g. `16:9`, used by posts and series
- `repost`, `repost_author`, `repost_url`
- `travel_status`: `准备晃` or `已晃完`
- `layout: poem`, `layout: quotes`, `layout: travel`
- poem fields: `author`, `work`, `type`, `tags`
