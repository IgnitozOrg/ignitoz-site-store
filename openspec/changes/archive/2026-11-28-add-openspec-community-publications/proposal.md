# Proposal

## Why

Visitors can watch recent Ignitoz videos on the home page, but cannot yet discover the OpenSpec community publications already available through the public news API. [IGZ-18](https://linear.app/ignitias/issue/IGZ-18/hu-consultar-publicaciones-de-la-comunidad-sobre-openspec) brings those publications to the home page and links readers to their original sources.

## What Changes

- Add “Se habla de OpenSpec” immediately after “Últimos videos,” following the [desktop reference](https://www.figma.com/design/346TNHhLDHplba26BTHDT2/VideoPortfolio--Community-?node-id=713-26&m=dev) and [mobile reference](https://www.figma.com/design/346TNHhLDHplba26BTHDT2/VideoPortfolio--Community-?node-id=770-26&m=dev).
- Show up to three eligible publications, newest first. Each card shows the title, date, source domain, and extract when available. “Leer artículo” opens the original publication in a new tab.
- Show the last successful query date, including when the API serves cached data. Provide loading, empty, and recoverable error states, reusing the existing loading pattern where it fits.

The scope is the home-page section. Search controls, pagination, editorial source metadata, and article thumbnails are outside the scope of this change.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `openspec-adoption-news` gains visitor-facing requirements for selecting, presenting, and opening OpenSpec publications on the home page.

### Removed Capabilities

None.

## Impact

The Vue home page gains a feature that consumes the existing unauthenticated `GET /news?topic=openspec` contract. The current response, provider behavior, cache, and production CORS policy continue to apply. The frontend owns sorting, the three-card limit, and the source label. The integration uses the existing runtime stack and introduces no breaking changes.
