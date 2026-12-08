# Custom layer

This repository is a fork of `LynanBreeze/hexo-theme-linen` with personal
customizations. Keep personal behavior in the paths below so future upstream
merges only need to reconcile a small number of hooks.

## Custom modules

- `scripts/custom/helpers.js`: `getAssetPath` and `getCoverRatioStyle`
- `layout/partials/custom/`: badges, repost notice, quotes/poem TOC
- `source/linen-theme/css/custom.scss`: personal CSS loaded as `custom.css`
- `source/linen-theme/custom/img/`: custom favicon and header logo
- `source/linen-theme/custom/js/`: custom PhotoSwipe dynamic-caption plugin
- Custom page layouts: `layout/poem.ejs`, `layout/quotes.ejs`, `layout/travel.ejs`
- Standalone scripts: `scripts/asset-path-fix.js`, `scripts/live-photo.js`,
  `scripts/timeline.js`

## Upstream-owned files with small hooks

Keep these edits as small as possible:

- `layout/layout.ejs`: custom TOC partial and quotes/poem TOC visibility
- `layout/post.ejs`: cover ratio helper, asset path helper, custom partials
- `layout/series.ejs`: cover ratio helper
- `layout/partials/post-item.ejs`: asset path helper and badge partial
- `layout/partials/top-posts.ejs`: asset path helper and badge partial
- `layout/partials/related-posts.ejs`: asset path helper
- `_config.yml`: custom stylesheet, icon/logo/footer-logo config
- `assets/vendor/photoswipe/photoswipe-init.js`: forces caption type to
  `below` and imports the custom caption plugin

## Front matter contract

The custom templates and badges understand these fields:

- `coverRatio`: e.g. `16:9`, used by posts and series
- `repost`, `repost_author`, `repost_url`
- `travel_status`: `准备晃` or `已晃完`
- `layout: poem`, `layout: quotes`, `layout: travel`
- poem fields: `author`, `work`, `type`, `tags`
