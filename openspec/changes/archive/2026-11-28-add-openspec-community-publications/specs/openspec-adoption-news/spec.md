# OpenSpec Community Publications

## ADDED Requirements

### Requirement: Community publications appear on the home page

The home page SHALL present an OpenSpec community publications section titled “Se habla de OpenSpec” immediately after “Últimos videos”.

#### Scenario: A visitor opens the home page
- **WHEN** a visitor opens the home page
- **THEN** the visitor can find the OpenSpec section directly below the latest videos section

### Requirement: The section selects the latest eligible publications

The section SHALL display up to three eligible results from the public OpenSpec news endpoint in descending publication-date order.

#### Scenario: The endpoint returns more than three eligible publications
- **WHEN** the endpoint returns more than three eligible publications in search-result order
- **THEN** the section displays the three that have the latest `publishedAt` timestamps, newest first

#### Scenario: Some returned publications are ineligible
- **WHEN** results include a blank title, an invalid publication timestamp, or a URL other than a valid absolute HTTP or HTTPS URL
- **THEN** the section excludes those results before selecting the three newest eligible publications

#### Scenario: Fewer than three publications are eligible
- **WHEN** only one or two results are eligible
- **THEN** the section displays those results

### Requirement: Each card identifies the original publication

Each publication card SHALL show its title, publication date, source hostname without a leading `www.`, and extract when one is available.

#### Scenario: A publication has complete display information
- **WHEN** a displayed publication has an extract and its URL starts with `https://www.example.com/`
- **THEN** the card shows its title, localized publication date, `example.com` as the source, and its extract

#### Scenario: A publication has no extract
- **WHEN** an eligible publication has an empty or whitespace-only extract
- **THEN** the card is displayed with its title, date, source, and article link, with the extract area omitted

### Requirement: Visitors can open the original publication

Each card SHALL provide a keyboard-accessible “Leer artículo” link that opens its original URL in a new tab.

#### Scenario: A visitor activates a link
- **WHEN** a visitor activates “Leer artículo” by keyboard or pointer
- **THEN** the original article opens in a new tab

### Requirement: Cards follow the responsive references

The section SHALL present cards in three columns at the desktop reference size and a single column at the mobile reference size.

#### Scenario: A visitor changes the viewport width
- **WHEN** a visitor switches between the desktop and mobile reference widths
- **THEN** the cards reflow within the viewport and the title, source, date, extract, and article link remain readable

### Requirement: The section shows the last successful query date

The section SHALL display the date from the API's `fetchedAt` field under “Última consulta” after a successful response.

#### Scenario: The endpoint serves cached publications after a refresh failure
- **WHEN** the endpoint returns a successful response with `stale: true`
- **THEN** the section shows the returned publications and the original “Última consulta” date in the normal presentation

#### Scenario: The endpoint returns an empty result
- **WHEN** a successful response contains no eligible publications
- **THEN** the section still shows the date from `fetchedAt`

### Requirement: The section indicates loading

The section SHALL show a loading indicator while a publication request is pending.

#### Scenario: A visitor opens or retries the section
- **WHEN** the initial request or a retry is in progress
- **THEN** the section shows its loading state

### Requirement: The section explains an empty result

The section SHALL display a Spanish-language empty-state message when a successful response contains zero eligible publications.

#### Scenario: A successful request yields no eligible publications
- **WHEN** the API returns an empty list or all returned publications are ineligible
- **THEN** the visitor sees the empty-state message in place of the cards

### Requirement: The section allows recovery after a failed request

The section SHALL show a Spanish-language error message with a “Reintentar” action when it cannot load publications.

#### Scenario: A request fails
- **WHEN** a network failure, non-success HTTP response, or unusable response prevents the section from loading
- **THEN** the section displays its error message and a “Reintentar” action while the rest of the home page remains usable

#### Scenario: A visitor retries after an error
- **WHEN** the visitor activates “Reintentar”
- **THEN** the section requests the publications again and presents the resulting success, empty, or error state
