# Tasks

## 1. News integration and selection

- [x] 1.1 Implement the typed news client for `GET /news?topic=openspec`, the local Vite proxy, and the corresponding deployment documentation. Verify the request path, missing credentials on browser requests, valid and malformed envelopes, and HTTP failures with mocked responses.
- [x] 1.2 Filter and map eligible records before sorting and taking the latest three. Verify unsorted results, equal timestamps, fewer than three results, invalid dates, blank titles, unsafe or missing links, `www.` normalization, and empty extracts in unit tests.

## 2. Home page and publication cards

- [x] 2.1 Implement the feature composable and section below `LatestVideosSection`. Verify the mount request, reuse of the loading treatment, empty and error messages, “Reintentar” recovery, original `fetchedAt` for cached responses, and equivalent presentation for fresh and cached data in component tests.
- [x] 2.2 Render the responsive cards using the Figma references and keyboard-accessible article links. Verify links open the original URL in a new tab, dates and domain labels render correctly, and unavailable excerpts have no visible extract block in component tests.
- [x] 2.3 Update the home-page integration test to assert that the new section follows the latest videos section. If a shared loading primitive is extracted, run the existing latest-videos tests and verify its loading appearance is preserved.

## 3. Integrated verification

- [x] 3.1 Run `npm run validate`, `npm run test:unit -- --run`, and `npm run build`. Check the browser presentation at the desktop and mobile Figma widths using controlled news responses, including loading and retry.
