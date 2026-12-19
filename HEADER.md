# Site header

`src/SiteHeader.tsx` is the reusable React component; `src/SiteHeader.css`
contains its responsive styles. Navigation is passed through `items`
(`id`, `label`, `href`), with `page` identifying the active item.
The app's configuration is in `src/siteNavigation.ts`.

The existing `/webx-studio.svg` replaces the text lockup, as requested.
Override `logoSrc` and `homeHref` to reuse the header elsewhere.
`onAuth` receives `login` or `signin`. Authentication is not connected.
Later, pass an avatar menu as `authenticatedActions` to replace both auth buttons.
That menu should provide its own accessible labels and keyboard behavior.

## Dimensions

- Height: 68px including the bottom border.
- Container: 1600px maximum; 32px desktop and 24px tablet/mobile padding.
- Navigation uses a grouped rail with 4px gaps and tighter link padding on tablet.
- Navigation: JetBrains Mono, 14px/500; buttons: 14px, 12px on tablet.
- Logo tile: 48 × 48px; mobile targets: at least 44px high.
- Mobile breakpoint: below 768px. Tablet: 768–1023px.
- Focus ring: 2px. The active route has a tinted fill and outline. Transitions: 180ms.

## Colors

Tokens are defined for both themes in `src/index.css`.

| Token | Light | Dark |
| --- | --- | --- |
| Panel | `#fff8ec` | `#14111f` |
| Text | `#1b1630` | `#fff8ec` |
| Muted text | `#514361` | `#c9bdd8` |
| Primary fill | `#7c3aed` | `#7c3aed` |
| Primary text | `#ffffff` | `#ffffff` |
| Accent | `#6730ca` | `#c7a8ff` |
| Separator | `#1b1630` | `#a597ba` |
| Control border | `#837791` | `#837697` |

The sticky surface is opaque with a 2px separator and a hard-shadow primary button.
`index.html` applies the saved/system theme before first paint;
the app persists toggle changes. Reduced-motion preferences disable header animation.

Run `node --test src/header-contrast.test.mjs` to verify the solid-surface
text and interactive-border contrast pairs.

## Layout and type

The workspace uses a shared 12-column grid with 16px gutters. The homepage
pairs a short introduction with an example print-studio site, followed by
5/3/4-column workflow panels. Violet and yellow frame the preview; mint and
sky mark the workflow; pink is reserved for the marquee.

Space Grotesk is used for headings, Inter for body copy, and JetBrains Mono
for navigation and technical labels. The preview illustration is inline
SVG, and Monaco loads only when the editor opens. The marquee runs once,
and reduced-motion preferences suppress it and the scroll reveals.

Run `npm install` and `npm run dev` for local development or `npm run build`
for a production build. Design pass based on [Unslop by Damir Sokolovsky](https://x.com/heydamir)
(CC BY 4.0).
