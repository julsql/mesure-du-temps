# Editing the site

- HTML and CSS only: no build step, no backend. The only JavaScript of the site is
  `public/assets/js/album.js` (keyboard navigation in the album); page views are counted with Umami.
- The lightbox (`:target`) and the quiz (`:has` + `:checked`) are pure CSS.
- The theme reproduces the one of the original site, built with e-monsite.
- Styles are split into base, layout and components in `public/assets/css/`; fonts are self-hosted.
- The top bar, side menu and footer are duplicated in every page: change them in all HTML files.
