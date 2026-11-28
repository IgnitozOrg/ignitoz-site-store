# Design

## Context

The home page mounts `LatestVideosSection` in `src/pages/home/home-page.vue`. The proposed Vue feature consumes the public contract documented in the existing `openspec-adoption-news` capability. The API returns provider-ordered results with `items`, `fetchedAt`, and `stale`, and production CORS already permits the Ignitoz domains. See the proposal for the desktop and mobile design references.

## Goals / Non-Goals

- Keep the request, selection logic, and presentation local to the community publications feature.
- Limit cross-feature sharing to existing UI primitives and reusable loading treatment. The YouTube loader and its presentation stay independent.

## Decisions

1. **Use the existing news endpoint.** A typed service under `src/features/openspec-community-publications/` requests `GET /news?topic=openspec` and validates the response envelope at runtime. Production calls the Cloud Run origin `https://ignitoz-services-206126963043.us-central1.run.app` directly. Use a Vite development proxy for a same-origin local request, since localhost is outside the allowed production CORS origins. This fits static GitHub Pages hosting without involving SerpApi credentials or extending the backend. Automated tests stub the news response.
2. **Build display records before rendering.** Validate the title, timestamp, and absolute HTTP(S) URL before ranking. Sort by timestamp descending, retain response order for ties, and take the first three eligible records. Extract the hostname from the parsed URL, preserve subdomains aside from an initial `www.`, and treat empty or whitespace-only extracts as absent. Format dates in Spanish using UTC as the calendar reference to preserve provider date-only values normalized to midnight UTC. Use `fetchedAt` for “Última consulta” in fresh and cached responses.
3. **Keep request state inside the feature.** A Composition API composable loads on mount, exposes loading, success, empty, and error state, and offers the same request through explicit retry. Cancel in-flight work on unmount. Keep the section mounted during each request so its layout and accessible status announcements remain coherent. Avoid a shared store because the state belongs to a single home-page section.
4. **Reuse the site's UI where it fits.** Mount the section after `LatestVideosSection` and use the existing design tokens and `BaseButton` for “Reintentar.” Use the existing loading placeholder pattern, sharing the presentational piece if it can be extracted while preserving the videos section's rendering and behavior. Keep layout-specific styles with the new section. Render external article links as anchors with visible focus, distinct accessible names, and `rel="noopener noreferrer"`; render provider text as text.

## Risks / Trade-offs

- A provider response can contain unusable items. Validate per item before applying the three-card limit and distinguish a valid empty response from a failed request or malformed envelope.
- The production origin depends on Cloud Run availability. Cached successes use the ordinary success path. A failed request changes only the publications section and allows a visitor-initiated retry.
- The source label is a hostname. It may differ from the publisher's editorial name, which the current API does not provide.

## Migration Plan

Ship the section through the existing GitHub Pages workflow. Document the development proxy and production endpoint in `docs/deployment.md`. Verify the production browser request from an allowed origin after deployment. Reverting the frontend release removes the section without any server or data migration.
