# Fetch LEI records

Fetch LEI records from the GLEIF database, optionally filtered by
attribute. The filters are combined with logical AND, so each one you
supply narrows the results further. To fetch a single record by its LEI,
see
[`lei_record_by_id()`](https://m-muecke.github.io/gleifr/reference/lei_record_by_id.md).

## Usage

``` r
lei_records(
  legal_name = NULL,
  fulltext = NULL,
  country = NULL,
  jurisdiction = NULL,
  registration_status = NULL,
  entity_status = NULL,
  category = NULL,
  isin = NULL,
  ...,
  sort = NULL,
  limit = 200L,
  simplify = TRUE
)
```

## Arguments

- legal_name:

  (`character(1)` \| `NULL`)  
  Filter by legal name.

- fulltext:

  (`character(1)` \| `NULL`)  
  Full-text search query.

- country:

  (`character(1)` \| `NULL`)  
  Filter by legal address country (ISO 3166-1 alpha-2 code), e.g.
  `"DE"`.

- jurisdiction:

  (`character(1)` \| `NULL`)  
  Filter by jurisdiction (ISO 3166-1 alpha-2 code), e.g. `"DE"`.

- registration_status:

  (`character(1)` \| `NULL`)  
  Filter by LEI registration status, e.g. `"ISSUED"` or `"LAPSED"`.

- entity_status:

  (`character(1)` \| `NULL`)  
  Filter by entity status, one of `"ACTIVE"` or `"INACTIVE"`.

- category:

  (`character(1)` \| `NULL`)  
  Filter by entity category, e.g. `"FUND"`, `"BRANCH"`, or `"GENERAL"`.

- isin:

  (`character(1)` \| `NULL`)  
  Filter by ISIN.

- ...:

  Additional filter parameters passed to the GLEIF API. These are
  appended as query parameters, e.g.
  `"filter[entity.subCategory]" = "CENTRAL_GOVERNMENT"`.

- sort:

  (`character(1)` \| `NULL`)  
  Field to sort the results by, e.g. `"entity.legalName"`. Prefix with
  `"-"` for descending order, e.g. `"-registration.lastUpdateDate"`.
  Default `NULL` uses the API's default order.

- limit:

  (`integer(1)` \| `NULL`)  
  Maximum number of records to return. Default `200L`. Use `NULL` to
  fetch all matching records.

- simplify:

  (`logical(1)`)  
  Should the output be simplified? Default `TRUE`.

## Value

When `simplify = TRUE`, a long-format
[`data.frame()`](https://rdrr.io/r/base/data.frame.html) with columns:

- **lei**: The Legal Entity Identifier

- **name**: The attribute name

- **value**: The attribute value

When `simplify = FALSE`, a [`list()`](https://rdrr.io/r/base/list.html)
of the raw record objects from the API.

When `simplify = TRUE` and no records match, `NULL`.

## See also

[`lei_record_by_id()`](https://m-muecke.github.io/gleifr/reference/lei_record_by_id.md)
to fetch a single record by its LEI.

## Examples

``` r
# \donttest{
# search by legal name
head(lei_records(legal_name = "Deutsche Bank", limit = 5))
#>                    lei                               name
#> 1 2138002P57WJTH4PBX56             entity_legal_name_name
#> 2 2138002P57WJTH4PBX56         entity_legal_name_language
#> 3 2138002P57WJTH4PBX56      entity_legal_address_language
#> 4 2138002P57WJTH4PBX56 entity_legal_address_address_lines
#> 5 2138002P57WJTH4PBX56          entity_legal_address_city
#> 6 2138002P57WJTH4PBX56        entity_legal_address_region
#>                                                                   value
#> 1 STICHTING ACHMEA ALGEMEEN PENSIOENFONDS KRING DEUTSCHE BANK NEDERLAND
#> 2                                                                    nl
#> 3                                                                    en
#> 4                                                          HANDELSWEG 2
#> 5                                                                 ZEIST
#> 6                                                                 NL-UT

# filter by country and registration status
head(lei_records(country = "DE", registration_status = "ISSUED", limit = 5))
#>                    lei                               name
#> 1 05NYH65HUDFHD5XPKR75             entity_legal_name_name
#> 2 05NYH65HUDFHD5XPKR75         entity_legal_name_language
#> 3 05NYH65HUDFHD5XPKR75      entity_legal_address_language
#> 4 05NYH65HUDFHD5XPKR75 entity_legal_address_address_lines
#> 5 05NYH65HUDFHD5XPKR75          entity_legal_address_city
#> 6 05NYH65HUDFHD5XPKR75        entity_legal_address_region
#>                       value
#> 1 Raytheon Deutschland GmbH
#> 2                        de
#> 3                        de
#> 4            Kulturstr. 105
#> 5                  Freising
#> 6                     DE-BY

# most recently updated records first
head(lei_records(country = "DE", sort = "-registration.lastUpdateDate", limit = 5))
#>                    lei                                       name
#> 1 5299000SJMM7P5LQY660                     entity_legal_name_name
#> 2 5299000SJMM7P5LQY660                 entity_legal_name_language
#> 3 5299000SJMM7P5LQY660     entity_transliterated_other_names_name
#> 4 5299000SJMM7P5LQY660 entity_transliterated_other_names_language
#> 5 5299000SJMM7P5LQY660     entity_transliterated_other_names_type
#> 6 5299000SJMM7P5LQY660              entity_legal_address_language
#>                                                   value
#> 1 Harzwasserwerke Gesellschaft mit beschränkter Haftung
#> 2                                                    de
#> 3 Harzwasserwerke Gesellschaft mit beschrankter Haftung
#> 4                                                    de
#> 5                  AUTO_ASCII_TRANSLITERATED_LEGAL_NAME
#> 6                                                    de
# }
```
