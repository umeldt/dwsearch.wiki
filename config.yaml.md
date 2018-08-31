# A quick overview

```
index: # set up which elasticsearch indices to use
  resolver: dwc # which index to use for the searchable records
  datasets: datasets # which index to use for the dataset overview
hosts: # elasticsearch hosts
  - { host: localhost }
timeout: 360 # elasticsearch connection timeout
languages:
   - [ 'nb_NO', 'norsk' ]
form: # set up the available form types here, these can be tied to cores later
  general:
    - { name: occurrenceID, type: text }
    - { name: catalogNumber, type: text }
    - { name: recordedBy, type: text }
    - { name: year, type: text }
cores: # set up the core types that should be searchable
    occurrence:
      forms: [ general ] # which forms should be used to search this core type
      results: # which terms should be shown in the result table
        - { name: occurrenceID, link: "https://data.gbif.no/resolver/%s" } # links this term to a resolver
        - { name: catalogNumber }
        - { name: scientificName }
        - { name: recordedBy }
        - { name: country }
        - { name: locality }
        - { name: year }
search: # how to search the various terms, currently available search types are "keyword", "prefix", "fuzzy" and "term"
  country: { type: prefix }
  stateProvince: { type: fuzzy }
links:
  - { title: GBIF.no, href: "https://gbif.no/" }
```

# Adding a new core

Most of the work is done in the `config.yaml` file, assuming the core type is indexed by elasticsearch.

First of all, set up any new form types you'll need, specifying which of the terms used by the core should be searchable.

```
form:
  taxonomy:
    - { name: kingdom, type: text }
    - { name: scientificName, type: text }
```

Next up, add the core type to the `cores` dictionary:

```
cores:
  taxon:
    forms: [ taxonomy ]
    results:
      - { name: taxonID, link: "https://data.gbif.no/resolver/%s" }
      - { name: kingdom }
      - { name: scientificName }
```

The core type should now automatically show up on the index page and the dataset pages of all the datasets containing records of this type.