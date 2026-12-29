<p align="center">
  <a href="https://scrapfly.io/scrapers/realestatecom"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/cover-orbweb-night.svg">
    <img src="./assets/cover-orbweb-day.svg" alt="Realestate.com.au Scraper for Python. Australian property listings." width="100%">
  </picture></a>
</p>

# Realestate.com.au Scraper for Python

Use `scrape_search` with a results page for the suburb you want. Pass a list of property URLs to `scrape_properties` for more detail.

[Extracted fields](#extracted-fields) · [Guide](https://scrapfly.io/blog/posts/how-to-scrape-realestate-com-au-property-listing-data) · [Python SDK](https://github.com/scrapfly/python-scrapfly) · [Live tests](https://github.com/scrapfly/scrapfly-scrapers/blob/ci-status/status/realestatecom-scraper.md)

## Choose a function

With Python 3.12 or later, run `python preview.py` to list the inputs without an API key. See [realestate.py](realestate.py) for types and default values.

| Function | Required inputs | Optional inputs |
|---|---|---|
| `scrape_properties` | `urls` | None |
| `scrape_search` | `url` | `max_scrape_pages` |

## Run a request

Install [Poetry](https://python-poetry.org/) and set `SCRAPFLY_KEY` in your shell using your [dashboard key](https://scrapfly.io/dashboard). Replace the uppercase values with your own inputs. The last argument is a JSON object.

```sh
poetry install --no-root
poetry run python run.py scrape_search '{"url": "URL", "max_scrape_pages": 1}'
```

The command prints JSON to standard output. Add `> result.json` to save it. A single call can fetch multiple pages and use [API credits](https://scrapfly.io/pricing). Only request data you have permission to access.

If the command reports a missing argument, check the required inputs above. To test the launcher without sending requests, run `python -m unittest -v test_preview`.

## Extracted fields

Each JSON Schema lists common fields. A page may omit some of them.

### `scrape_search`

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "id": {"type": "string"},
      "propertyType": {"type": ["string", "null"]},
      "description": {"type": ["string", "null"]},
      "propertyLink": {"type": "string"},
      "address": {
        "type": ["object", "null"],
        "properties": {
          "suburb": {"type": ["string", "null"]},
          "state": {"type": ["string", "null"]},
          "postcode": {"type": ["string", "null"]},
          "display": {
            "type": ["object", "null"],
            "properties": {
              "shortAddress": {"type": ["string", "null"]},
              "fullAddress": {"type": ["string", "null"]},
              "geocode": {"type": ["object", "null"]}
            }
          }
        }
      },
      "propertySizes": {
        "type": ["object", "null"],
        "properties": {
          "land": {
            "type": ["object", "null"],
            "properties": {"displayValue": {"type": ["string", "null"]}}
          },
          "preferred": {
            "type": ["object", "null"],
            "properties": {"sizeType": {"type": ["string", "null"]}}
          }
        }
      },
      "generalFeatures": {
        "type": ["object", "null"],
        "properties": {
          "bedrooms": {
            "type": ["object", "null"],
            "properties": {"value": {"type": ["integer", "null"]}}
          },
          "bathrooms": {
            "type": ["object", "null"],
            "properties": {"value": {"type": ["integer", "null"]}}
          },
          "parkingSpaces": {
            "type": ["object", "null"],
            "properties": {"value": {"type": ["integer", "null"]}}
          }
        }
      },
      "propertyFeatures": {
        "type": ["array", "null"],
        "items": {
          "type": ["object", "null"],
          "properties": {"featureName": {"type": ["string", "null"]}}
        }
      },
      "images": {"type": ["array", "null"], "items": {"type": ["string", "null"]}},
      "listingCompany": {
        "type": ["object", "null"],
        "properties": {
          "name": {"type": ["string", "null"]},
          "id": {"type": ["string", "null"]},
          "companyLink": {"type": ["string", "null"]},
          "phoneNumber": {"type": ["string", "null"]},
          "address": {"type": ["string", "null"]}
        }
      },
      "listers": {
        "type": ["array", "null"],
        "items": {
          "type": ["object", "null"],
          "properties": {
            "id": {"type": ["string", "null"]},
            "name": {"type": ["string", "null"]},
            "phoneNumber": {
              "type": ["object", "null"],
              "properties": {"display": {"type": ["string", "null"]}}
            }
          }
        }
      }
    }
  }
}
```

<details>
<summary><code>scrape_properties</code> · id, propertyType, description, propertyLink</summary>

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "id": {"type": "string"},
      "propertyType": {"type": ["string", "null"]},
      "description": {"type": ["string", "null"]},
      "propertyLink": {"type": "string"},
      "address": {
        "type": ["object", "null"],
        "properties": {
          "suburb": {"type": ["string", "null"]},
          "state": {"type": ["string", "null"]},
          "postcode": {"type": ["string", "null"]},
          "display": {
            "type": ["object", "null"],
            "properties": {
              "shortAddress": {"type": ["string", "null"]},
              "fullAddress": {"type": ["string", "null"]},
              "geocode": {"type": ["object", "null"]}
            }
          }
        }
      },
      "propertySizes": {
        "type": ["object", "null"],
        "properties": {
          "land": {
            "type": ["object", "null"],
            "properties": {"displayValue": {"type": ["string", "null"]}}
          },
          "preferred": {
            "type": ["object", "null"],
            "properties": {"sizeType": {"type": ["string", "null"]}}
          }
        }
      },
      "generalFeatures": {
        "type": ["object", "null"],
        "properties": {
          "bedrooms": {
            "type": ["object", "null"],
            "properties": {"value": {"type": ["integer", "null"]}}
          },
          "bathrooms": {
            "type": ["object", "null"],
            "properties": {"value": {"type": ["integer", "null"]}}
          },
          "parkingSpaces": {
            "type": ["object", "null"],
            "properties": {"value": {"type": ["integer", "null"]}}
          }
        }
      },
      "propertyFeatures": {
        "type": ["array", "null"],
        "items": {
          "type": ["object", "null"],
          "properties": {"featureName": {"type": ["string", "null"]}}
        }
      },
      "images": {"type": ["array", "null"], "items": {"type": ["string", "null"]}},
      "listingCompany": {
        "type": ["object", "null"],
        "properties": {
          "name": {"type": ["string", "null"]},
          "id": {"type": ["string", "null"]},
          "companyLink": {"type": ["string", "null"]},
          "phoneNumber": {"type": ["string", "null"]},
          "address": {"type": ["string", "null"]}
        }
      },
      "listers": {
        "type": ["array", "null"],
        "items": {
          "type": ["object", "null"],
          "properties": {
            "id": {"type": ["string", "null"]},
            "name": {"type": ["string", "null"]},
            "phoneNumber": {
              "type": ["object", "null"],
              "properties": {"display": {"type": ["string", "null"]}}
            }
          }
        }
      }
    }
  }
}
```

</details>

## Source

The scraper lives in [the Python collection](https://github.com/scrapfly/scrapfly-scrapers/tree/main/realestatecom-scraper). This repository adds a single-function launcher and offline tests. [UPSTREAM](UPSTREAM) records the source revision.

[Report a parser issue](https://github.com/scrapfly/scrapfly-scrapers/issues/new) · [License](LICENSE)
