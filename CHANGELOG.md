# Changelog

All notable changes to this package are documented here.
This project follows [Semantic Versioning](https://semver.org/).

## [3.0.0] - 2026-11-30

The satellite fallback of the VesselAPI service was withdrawn on **30 November
2026**. This release removes its client surface. The API still accepts
`filter.sat`, `filter.satLookbackMinutes` and `filter.satMaxAgeMinutes` on the
position endpoint, ignores them, and answers with a `Warning: 299` header and
`X-Data-Source: terrestrial`. It no longer returns HTTP 402.

### Removed (breaking)

| Removed | Replacement |
|---|---|
| `filterSat`, `filterSatLookbackMinutes`, `filterSatMaxAgeMinutes` on `vessels.position()` | none; `vessels.position()` returns the latest stored position |
| `vessels.positionWithSatelliteInfo()` | `vessels.position()` |
| Types `SatelliteInfo` and `VesselPositionResult` | none |
| `VesselPaymentRequiredError` and `VesselAPIError.isPaymentRequired` | none; a 402 is no longer returned, and any unexpected 402 now surfaces as a plain `VesselAPIError` |
| `"insufficient_credits"` from `ErrorCode`, `"payment_required_error"` from `ErrorType` | none |

TypeScript callers that still pass the removed options get a compile error.
The bundled OpenAPI document no longer lists the satellite parameters, the
`X-Satellite-*`, `Deprecation`, `Sunset` and `Link` headers, or the 402
response, and documents the `Warning` and `X-Data-Source` headers the API sends
when a request still carries one of the withdrawn parameters.

## [2.2.1] - 2026-11-01

### Deprecated

- The satellite fallback (`filterSat`, `satLookbackMinutes` and `satMaxAgeMinutes`) is withdrawn in its current form. The parameters keep working for existing credit holders until 00:00 UTC on 30 November 2026; from then they are accepted and ignored, no credit is charged, and the response carries a Warning header. Responses carry Deprecation and Sunset headers from 31 October 2026. Credit packs are no longer on sale; unspent credits are refunded on request. Documentation and spec only, no function, parameter or type changed.

## [2.2.0] - 2026-10-28

### Added

- `vessels.positionWithSatelliteInfo()` makes the same request as
  `vessels.position()` and also returns what the satellite lookup did, read from
  the response headers: `dataSource` (`"satellite"` or `"terrestrial"`),
  `creditCharged`, `creditsRemaining`, `status` (`"insufficient_credits"` when
  the balance was empty), and the `lookbackMinutes` and `maxAgeMinutes` applied.
  `satellite` is undefined unless `filterSat` was set. `vessels.position()` is
  unchanged.
- New types `SatelliteInfo` and `VesselPositionResult`.

### Fixed

- `minutes_since_previous` has a doc comment. It is the gap between the
  previous report and the returned position, not the age of the returned
  position.

## [2.1.1] - 2026-10-27

Documentation, spec and development tooling only. No method, parameter or type
changed.

### Changed

- The API now returns `identity_match` in `PositionCheck` only when it holds a
  record for the vessel and an identifier can be compared. In other cases the
  key is absent. Before this change, a vessel with no record always got `true`.
- The API now checks every returned position for a suspected glitch, measured
  from the vessel's previous clean report. More positions can come back with
  `suspected_glitch` set to `true`.
- The bundled OpenAPI spec is synced with the API. Field descriptions no longer
  begin with an internal field name ("DistanceNM Great-circle distance..." now
  reads "Great-circle distance...").
- Development dependencies are updated: vitest 2 to 4 (with vite and esbuild),
  and eslint and typescript-eslint within their major versions. This clears the
  security alerts on the development tooling. The package has no runtime
  dependencies, so installs are unaffected.

### Fixed

- Doc comments now say when `identity_match` and `vesselEta` are absent.
  `vesselEta` is absent when no destination or ETA is available, including when
  the lookup does not finish in time. The 2.1.0 notes said it was absent only
  when the API held no record.
- `exceeds_typical_speed` and `speed_observed_max` describe the vessel's usual
  top speed (the 99th percentile of its recent speeds) and no longer call it a
  peak. `suspected_glitch` has a doc comment.
- Doc comments call the position in the response the "returned" position, where
  they said "served".

## [2.1.0] - 2026-10-27

### Added

- `VesselPositionResponse` declares three new keys, which the API returns on
  every position response since 25 October 2026: `vessel` (a `Vessel`, as from
  `vessels.get()`), `vesselEta` (a `VesselETA`, as from `vessels.eta()`) and
  `positionCheck` (the new `PositionCheck` type). `vessel` and `vesselEta` are
  absent when the API holds no record for them. Earlier versions pass these keys
  through at runtime, without types.
- `PositionCheck` compares the position with the vessel's previous report from
  the last 80 hours (`previous_position`, the new `PreviousPosition` type). It
  gives the time and great-circle distance since then, and the speed and course
  that would cover that distance. It also says whether that speed is more than
  1.2 times the vessel's usual top speed, and whether the MMSI and IMO match.
- `vessels.position()` takes `filterSatLookbackMinutes` and
  `filterSatMaxAgeMinutes`, which set the satellite fallback's time windows.

### Changed

- The bundled OpenAPI spec is synced with the API.

## [2.0.1] - 2026-10-08

Documentation only. No method, parameter or type changed.

### Fixed

- The bundled OpenAPI spec named the satellite fallback parameter `sat`; the
  API's parameter is `filter.sat`. Descriptions corrected.

### Changed

- README: the satellite fallback note says when it fires (no recent terrestrial
  position stored) and that it draws on a prepaid credit balance; the radius
  example describes the time window it searches (default 2 hours, at most 4).

## [2.0.0] - 2026-08-13

Vessel ownership, classification and inspection data, and NAVTEX messages were
retired from the VesselAPI service on **10 August 2026**. This release removes
the corresponding client surface.

### Removed (breaking)

Calling these returned HTTP 410 from that date onwards.

| Removed | Replacement |
|---|---|
| `vessels.classification()` | none |
| `vessels.inspections()`, `vessels.allInspections()` | none |
| `vessels.inspectionDetail()` | none |
| `vessels.ownership()` | none |
| `client.navtex` (whole service: `list()`, `listAll()`) | none |

Also removed:

- **Search filters** `filterClassSociety` and `filterOwner` on
  `search.vessels()`. The API rejects both with HTTP 400.
- **Vessel fields** `builder`, `class_society`, `owner_name` and `manager_name`.
- **Types** for the removed endpoints and their nested models.

There is no alternative source for this data through the API.

### Added

- **Search**: `q` (free-text across name, IMO, MMSI, ENI and callsign) and
  `filterEni` on `search.vessels()`.
- **Repeatable filters.** `filterFlag` and `filterVesselType` on
  `search.vessels()`, and `filterCountry`, `filterPortType`, `filterSize`,
  `filterHarborSize` and `filterHarborUse` on `search.ports()`, now accept
  `string | string[]`, as does `filterIds` on `vessels.positions()`. An array
  matches any of the values.
- **`filterSat`** on `vessels.position()`. ⚠️ Satellite lookups are charged per
  call against a prepaid balance. Omit it to serve stored positions.
- **`timeFrom` / `timeTo`** on `portEvents.byPort()`, `byPorts()`, `byVessels()`
  and their iterators.
- **Vessel fields**: `eni`, `teu`, `vessel_subtype`, `name_ais`,
  `summer_draught`, `draught_calculated_avg`, `draught_observed_max`,
  `speed_calculated_avg`, `speed_observed_max`.
- **Search metadata**: `FindVesselsResponse._meta` (`matchedOn`, `query`), and
  `suggestedIdType` on resolution metadata, a hint to retry with the other
  identifier type.
- **Error handling**: `VesselPaymentRequiredError` (402, satellite credits
  exhausted) and `VesselForbiddenError` (403, key suspended or feature not on
  your plan), plus `isPaymentRequired` / `isForbidden`. All errors expose the
  API's `code` and `type`, which stay stable when a `message` is reworded.

### Changed (breaking)

- **Parameters the API requires are now required in TypeScript too.** A call
  that omitted one used to compile and then fail with HTTP 400 at runtime. On
  these methods the `options` argument is required as well.
  - `location.*BoundingBox()` and `location.all*BoundingBox()`: `latMin`,
    `latMax`, `lonMin`, `lonMax`.
  - `location.*Radius()` and `location.all*Radius()`: `latitude`, `longitude`,
    `radius`.
  - `search.dgps()`, `search.lightAids()`, `search.modus()`,
    `search.radioBeacons()` and their `all*` variants: `filterName`.
  - `portEvents.byPorts()` / `allByPorts()`: `filterPortName`.
    `portEvents.byVessels()` / `allByVessels()`: `filterVesselName`.
  - `vessels.positions()` / `allPositions()`: `filterIds`.
- **Parameters with a fixed set of values are now unions**, all three exported.
  A `string` variable needs the matching type or an assertion.
  - `filterIdType`: `IdType` (`"imo" | "mmsi"`), still optional, still
    defaulting to `"imo"`.
  - `filterEventType`: `EventType` (`"arrival" | "departure" | "all"`).
  - `filterSortOrder`: `SortOrder` (`"asc" | "desc"`).

### Fixed

- **Auto-paginating iterators stopped early on an empty page.** Every `all*()`
  and `listAll()` iterator ended on the first page with no items, even when that
  page carried a `nextToken`. Remaining pages were dropped with no error, so a
  partial result was indistinguishable from a complete one. They now continue
  until the service stops issuing a token.
- **Identifiers are escaped before they go in the path.** A vessel id or
  UN/LOCODE containing `/`, `?` or `#` could change which endpoint was called,
  and the response was then parsed as the wrong shape. Nine of the ten path
  builders were affected. Worth upgrading if you pass user input as an
  identifier.
- **`vessels.allPositions()` ignored `timeFrom` and `timeTo`**, so a
  time-bounded iteration returned the unbounded stream.
- **`ports.inbound()` and `ports.allInbound()` no longer require an ETA window.**
  The API defaults to now and 72 hours ahead.
- The User-Agent reported `1.0.0` regardless of the installed version.

### Attribution

Emissions and casualty data: © European Union. Source: European Maritime Safety
Agency (EMSA), THETIS-MRV (EU MRV, Regulation (EU) 2015/757) and the European
Marine Casualty Information Platform (EMCIP). See the README.
