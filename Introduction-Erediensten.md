Introduction Erediensten

This page attempts to document the following items:
- What has been exported from the "Organisatieportaal", could propagate to Public databases?
- What post-processing was done/needed so that "Erediensten" could be introduced into Loket?
- Technical: What Queries have been created to accomplish the above?

## Organisatieportaal export: What does it contain?

### Class diagram

```mermaid 
classDiagram
    Eredienst --> Site
    Eredienst --> Identifier
    Eredienst --> BestuurseenheidClassificatieCode
    Site --> Address
    Identifier --> GestructureerdeIdentificator
    Bestuursorgaan --> Eredienst
    Bestuursorgaan --> Bestuursorgaan
    Bestuursorgaan --> BestuursorgaanClassificatieCode
```

### Type `erediensten:BestuurVanDeEredienst`

#### Properties

| Predicate            | Range                                       | Could propagate to Public |
|----------------------|---------------------------------------------|:-------------------------:|
| `dct:type`           | `xsd:anyURI`                                |             x             |
| `mu:uuid`            | `xsd:string`                                |             x             |
| `org:classification` | `lblodOrg:BestuurseenheidClassificatieCode` |             x             |
| `skos:prefLabel`     | `xsd:string`                                |             x             |
| `skos:altLabel`      | `xsd:string`                                |             x             |
| `adms:identifier`    | `adms:Identifier`                           ||
| `org:hasPrimarySite` | `org:Site`                                  ||

#### Applied filters

- is [Active](http://lblod.data.gift/concepts/63cc561de9188d64ba5840a42ae8f0d6)
- has a [Site](#type-orgsite) with an [Address](#type-locnaddress)
- has at least one [Bestuursorgaan in Tijd](#type-besluitbestuursorgaan-in-tijd) with either an start-or a start-& end-date
- has a `skos:prefLabel` that **does not** contain:
    - "yassin",
    - "dubbel",
    - "archiveren"
- only the `adms:identifier` that holds a KBO-number is extracted

#### Query

<details>
<summary>Expand</summary>

```sql
PREFIX erediensten: <http://data.lblod.info/vocabularies/erediensten/>
PREFIX lblodOrg: <http://lblod.data.gift/vocabularies/organisatie/>
PREFIX organisatie: <https://data.vlaanderen.be/ns/organisatie#>
PREFIX generiek: <https://data.vlaanderen.be/ns/generiek#>
PREFIX besluit: <http://data.vlaanderen.be/ns/besluit#>
PREFIX adms: <http://www.w3.org/ns/adms#>
PREFIX mu: <http://mu.semte.ch/vocabularies/core/>
PREFIX org: <http://www.w3.org/ns/org#>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX mandaat: <http://data.vlaanderen.be/ns/mandaat#>
PREFIX locn: <http://www.w3.org/ns/locn#>
PREFIX loc: <http://www.w3.org/2007/uwa/context/location.owl#>
PREFIX regorg: <http://www.w3.org/ns/regorg#>
CONSTRUCT { ?s ?p ?o }
WHERE {
  {
    SELECT DISTINCT (?eredienst AS ?s)
    WHERE {
      VALUES ?eredienstType {
        erediensten:BestuurVanDeEredienst
        erediensten:CentraalBestuurVanDeEredienst
      }
      ?eredienst
        a ?eredienstType;
        skos:prefLabel ?prefLabelEredienst;
        # has a org:Site
        org:hasPrimarySite ?site;
        # is ACTIVE
        regorg:orgStatus <http://lblod.data.gift/concepts/63cc561de9188d64ba5840a42ae8f0d6>.
      # org:Site has a locn:Address
      ?site organisatie:bestaatUit ?address.
      # has besluit:Bestuursgaan
      ?bestuursorgaan besluit:bestuurt ?eredienst.
      # has besluit:Bestuursgaan "in tijd" with either a start-or or a start-& end-date
      ?bestuursorgaanInTijd generiek:isTijdspecialisatieVan ?bestuursorgaan.
      ?bestuursorgaanInTijd mandaat:bindingStart ?bindingStart.
      OPTIONAL {
        ?bestuursorgaanInTijd mandaat:bindingEinde ?bindingEinde.
      }
      # skos:prefLabel does not idicate wrong or double input
      FILTER (!REGEX(LCASE(?prefLabelEredienst), "^.*((\\byassin\\b)|(\\bdubbel\\b)|(\\barchiveren\\b)).*")).
    }
  }
  {
    VALUES ?p {
      rdf:type
      mu:uuid
      org:classification
      skos:prefLabel
      skos:altLabel
      org:hasPrimarySite
    }
    ?s ?p ?o.
  }
  UNION
  {
    VALUES ?p {
      adms:identifier
    }
    ?s ?p ?o.
    # FILTER
    ?o skos:notation "KBO nummer".
  }
}
```

</details>


### Type `erediensten:CentraalBestuurVanDeEredienst`

#### Properties

| Predicate            | Range                                       | Could propagate to Public |
|----------------------|---------------------------------------------|:-------------------------:|
| `dct:type`           | `xsd:anyURI`                                |             x             |
| `mu:uuid`            | `xsd:string`                                |             x             |
| `org:classification` | `lblodOrg:BestuurseenheidClassificatieCode` |             x             |
| `skos:prefLabel`     | `xsd:string`                                |             x             |
| `skos:altLabel`      | `xsd:string`                                |             x             |
| `adms:identifier`    | `adms:Identifier`                           ||
| `org:hasPrimarySite` | `org:Site`                                  ||

#### Applied filters

- is [Active](http://lblod.data.gift/concepts/63cc561de9188d64ba5840a42ae8f0d6)
- has a [Site](#type-orgsite) with an [Address](#type-locnaddress)
- has at least one [Bestuursorgaan in Tijd](#type-besluitbestuursorgaan-in-tijd) with either an start-or a start-& end-date
- has a `skos:prefLabel` that **does not** contain:
    - "yassin",
    - "dubbel",
    - "archiveren"
- only the `adms:identifier` that holds a KBO-number is extracted

#### Query

<details>
<summary>Expand</summary>

```sql
PREFIX erediensten: <http://data.lblod.info/vocabularies/erediensten/>
PREFIX lblodOrg: <http://lblod.data.gift/vocabularies/organisatie/>
PREFIX organisatie: <https://data.vlaanderen.be/ns/organisatie#>
PREFIX generiek: <https://data.vlaanderen.be/ns/generiek#>
PREFIX besluit: <http://data.vlaanderen.be/ns/besluit#>
PREFIX adms: <http://www.w3.org/ns/adms#>
PREFIX mu: <http://mu.semte.ch/vocabularies/core/>
PREFIX org: <http://www.w3.org/ns/org#>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX mandaat: <http://data.vlaanderen.be/ns/mandaat#>
PREFIX locn: <http://www.w3.org/ns/locn#>
PREFIX loc: <http://www.w3.org/2007/uwa/context/location.owl#>
PREFIX regorg: <http://www.w3.org/ns/regorg#>
CONSTRUCT { ?s ?p ?o }
WHERE {
  {
    SELECT DISTINCT (?eredienst AS ?s)
    WHERE {
      VALUES ?eredienstType {
        erediensten:BestuurVanDeEredienst
        erediensten:CentraalBestuurVanDeEredienst
      }
      ?eredienst
        a ?eredienstType;
        skos:prefLabel ?prefLabelEredienst;
        # has a org:Site
        org:hasPrimarySite ?site;
        # is ACTIVE
        regorg:orgStatus <http://lblod.data.gift/concepts/63cc561de9188d64ba5840a42ae8f0d6>.
      # org:Site has a locn:Address
      ?site organisatie:bestaatUit ?address.
      # has besluit:Bestuursgaan
      ?bestuursorgaan besluit:bestuurt ?eredienst.
      # has besluit:Bestuursgaan "in tijd" with either a start-or or a start-& end-date
      ?bestuursorgaanInTijd generiek:isTijdspecialisatieVan ?bestuursorgaan.
      ?bestuursorgaanInTijd mandaat:bindingStart ?bindingStart.
      OPTIONAL {
        ?bestuursorgaanInTijd mandaat:bindingEinde ?bindingEinde.
      }
      # skos:prefLabel does not idicate wrong or double input
      FILTER (!REGEX(LCASE(?prefLabelEredienst), "^.*((\\byassin\\b)|(\\bdubbel\\b)|(\\barchiveren\\b)).*")).
    }
  }
  {
    VALUES ?p {
      rdf:type
      mu:uuid
      org:classification
      skos:prefLabel
      skos:altLabel
      org:hasPrimarySite
    }
    ?s ?p ?o.
  }
  UNION
  {
    VALUES ?p {
      adms:identifier
    }
    ?s ?p ?o.
    # FILTER
    ?o skos:notation "KBO nummer".
  }
}
```

</details>

### Type `org:Site`

#### Properties

| Predicate                | Range          | Could propagate to Public |
|--------------------------|----------------|:-------------------------:|
| `dct:type`               | `xsd:anyURI`   |                           |
| `mu:uuid`                | `xsd:string`   |                           |
| `organisatie:bestaatUit` | `locn:Address` |                           |

#### Applied filters

- has a direct link to either an valid [Bestuur van de Eredienst](#type-eredienstenbestuurvandeeredienst) or [Centraal Bestuur van de Eredienst](#type-eredienstencentraalbestuurvandeeredienst)
- holds an [Address](#type-locnaddress)

#### Query

<details>
<summary>Expand</summary>

```sql
PREFIX erediensten: <http://data.lblod.info/vocabularies/erediensten/>
PREFIX lblodOrg: <http://lblod.data.gift/vocabularies/organisatie/>
PREFIX organisatie: <https://data.vlaanderen.be/ns/organisatie#>
PREFIX generiek: <https://data.vlaanderen.be/ns/generiek#>
PREFIX besluit: <http://data.vlaanderen.be/ns/besluit#>
PREFIX adms: <http://www.w3.org/ns/adms#>
PREFIX mu: <http://mu.semte.ch/vocabularies/core/>
PREFIX org: <http://www.w3.org/ns/org#>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX mandaat: <http://data.vlaanderen.be/ns/mandaat#>
PREFIX locn: <http://www.w3.org/ns/locn#>
PREFIX loc: <http://www.w3.org/2007/uwa/context/location.owl#>
PREFIX regorg: <http://www.w3.org/ns/regorg#>
CONSTRUCT {
  ?s ?p ?o
}
WHERE {
  {
    SELECT DISTINCT (?site AS ?s)
    WHERE {
      VALUES ?eredienstType {
        erediensten:BestuurVanDeEredienst
        erediensten:CentraalBestuurVanDeEredienst
      }
      ?eredienst
        a ?eredienstType;
        skos:prefLabel ?prefLabelEredienst;
        # has a org:Site
        org:hasPrimarySite ?site;
        # is ACTIVE
        regorg:orgStatus <http://lblod.data.gift/concepts/63cc561de9188d64ba5840a42ae8f0d6>.
      # org:Site has a locn:Address
      ?site organisatie:bestaatUit ?address.
      # has besluit:Bestuursgaan
      ?bestuursorgaan besluit:bestuurt ?eredienst.
      # has besluit:Bestuursgaan "in tijd" with either a start-or or a start-& end-date
      ?bestuursorgaanInTijd generiek:isTijdspecialisatieVan ?bestuursorgaan.
      ?bestuursorgaanInTijd mandaat:bindingStart ?bindingStart.
      OPTIONAL {
        ?bestuursorgaanInTijd mandaat:bindingEinde ?bindingEinde.
      }
      # skos:prefLabel does not idicate wrong or double input
      FILTER (!REGEX(LCASE(?prefLabelEredienst), "^.*((\\byassin\\b)|(\\bdubbel\\b)|(\\barchiveren\\b)).*")).
    }
  }
  VALUES ?p {
    rdf:type
    mu:uuid
    organisatie:bestaatUit
  }
  ?s a org:Site.
  ?s ?p ?o.
}
```

</details>

### Type `locn:Address`

#### Properties

| Predicate          | Range        | Could propagate to Public |
|--------------------|--------------|:-------------------------:|
| `dct:type`         | `xsd:anyURI` |                           |
| `mu:uuid`          | `xsd:string` |                           |
| `locn:adminUnitL2` | `xsd:string` |             x             |

#### Applied filters

- has a direct link to either an valid [Bestuur van de Eredienst](#type-eredienstenbestuurvandeeredienst) or [Centraal Bestuur van de Eredienst](#type-eredienstencentraalbestuurvandeeredienst)

#### Query

<details>
<summary>Expand</summary>

```sql
PREFIX erediensten: <http://data.lblod.info/vocabularies/erediensten/>
PREFIX lblodOrg: <http://lblod.data.gift/vocabularies/organisatie/>
PREFIX organisatie: <https://data.vlaanderen.be/ns/organisatie#>
PREFIX generiek: <https://data.vlaanderen.be/ns/generiek#>
PREFIX besluit: <http://data.vlaanderen.be/ns/besluit#>
PREFIX adms: <http://www.w3.org/ns/adms#>
PREFIX mu: <http://mu.semte.ch/vocabularies/core/>
PREFIX org: <http://www.w3.org/ns/org#>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX mandaat: <http://data.vlaanderen.be/ns/mandaat#>
PREFIX locn: <http://www.w3.org/ns/locn#>
PREFIX loc: <http://www.w3.org/2007/uwa/context/location.owl#>
PREFIX regorg: <http://www.w3.org/ns/regorg#>
CONSTRUCT {
  ?s ?p ?o
}
WHERE {
  {
    SELECT DISTINCT (?address AS ?s)
    WHERE {
      VALUES ?eredienstType {
        erediensten:BestuurVanDeEredienst
        erediensten:CentraalBestuurVanDeEredienst
      }
      ?eredienst
        a ?eredienstType;
        skos:prefLabel ?prefLabelEredienst;
        # has a org:Site
        org:hasPrimarySite ?site;
        # is ACTIVE
        regorg:orgStatus <http://lblod.data.gift/concepts/63cc561de9188d64ba5840a42ae8f0d6>.
      # org:Site has a locn:Address
      ?site organisatie:bestaatUit ?address.
      # has besluit:Bestuursgaan
      ?bestuursorgaan besluit:bestuurt ?eredienst.
      # has besluit:Bestuursgaan "in tijd" with either a start-or or a start-& end-date
      ?bestuursorgaanInTijd generiek:isTijdspecialisatieVan ?bestuursorgaan.
      ?bestuursorgaanInTijd mandaat:bindingStart ?bindingStart.
      OPTIONAL {
        ?bestuursorgaanInTijd mandaat:bindingEinde ?bindingEinde.
      }
      # skos:prefLabel does not idicate wrong or double input
      FILTER (!REGEX(LCASE(?prefLabelEredienst), "^.*((\\byassin\\b)|(\\bdubbel\\b)|(\\barchiveren\\b)).*")).
    }
  }
  VALUES ?p {
    rdf:type
    mu:uuid
    locn:adminUnitL2
  }
  ?s a locn:Address.
  ?s ?p ?o.
}
```

</details>

### Type `adms:Identifier`

#### Properties

| Predicate                               | Range                                   | Could propagate to Public |
|-----------------------------------------|-----------------------------------------|:-------------------------:|
| `dct:type`                              | `xsd:anyURI`                            |                           |
| `mu:uuid`                               | `xsd:string`                            |                           |
| `skos:notation`                         | `xsd:string`                            |                           |
| `generiek:gestructureerdeIdentificator` | `generiek:GestructureerdeIdentificator` |                           |

#### Applied filters

- has a direct link to either an valid [Bestuur van de Eredienst](#type-eredienstenbestuurvandeeredienst) or [Centraal Bestuur van de Eredienst](#type-eredienstencentraalbestuurvandeeredienst)
- `skos:notation` holds the value: "KBO nummer"
- has an [gestructureerde identificator](#type-generiekgestructureerdeidentificator)

#### Query

<details>
<summary>Expand</summary>

```sql
PREFIX erediensten: <http://data.lblod.info/vocabularies/erediensten/>
PREFIX lblodOrg: <http://lblod.data.gift/vocabularies/organisatie/>
PREFIX organisatie: <https://data.vlaanderen.be/ns/organisatie#>
PREFIX generiek: <https://data.vlaanderen.be/ns/generiek#>
PREFIX besluit: <http://data.vlaanderen.be/ns/besluit#>
PREFIX adms: <http://www.w3.org/ns/adms#>
PREFIX mu: <http://mu.semte.ch/vocabularies/core/>
PREFIX org: <http://www.w3.org/ns/org#>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX mandaat: <http://data.vlaanderen.be/ns/mandaat#>
PREFIX locn: <http://www.w3.org/ns/locn#>
PREFIX loc: <http://www.w3.org/2007/uwa/context/location.owl#>
PREFIX regorg: <http://www.w3.org/ns/regorg#>
CONSTRUCT {
  ?s ?p ?o
}
WHERE {
  {
    SELECT DISTINCT (?identifier AS ?s)
    WHERE {
      VALUES ?eredienstType {
        erediensten:BestuurVanDeEredienst
        erediensten:CentraalBestuurVanDeEredienst
      }
      ?eredienst
        a ?eredienstType;
        skos:prefLabel ?prefLabelEredienst;
        # has a org:Site
        org:hasPrimarySite ?site;
        # has a adms:Identifier
        adms:identifier ?identifier;
        # is ACTIVE
        regorg:orgStatus <http://lblod.data.gift/concepts/63cc561de9188d64ba5840a42ae8f0d6>.
      # org:Site has a locn:Address
      ?site organisatie:bestaatUit ?address.
      # has besluit:Bestuursgaan
      ?bestuursorgaan besluit:bestuurt ?eredienst.
      # has besluit:Bestuursgaan "in tijd" with either a start-or or a start-& end-date
      ?bestuursorgaanInTijd generiek:isTijdspecialisatieVan ?bestuursorgaan.
      ?bestuursorgaanInTijd mandaat:bindingStart ?bindingStart.
      OPTIONAL {
        ?bestuursorgaanInTijd mandaat:bindingEinde ?bindingEinde.
      }
      # adms:Identifier has a skos:notation with value "KBO nummer" and generiek:GestructureerdeIdentificator
      ?identifier
        skos:notation "KBO nummer";
        generiek:gestructureerdeIdentificator ?gestructureerdeIdentificator.
      # skos:prefLabel does not idicate wrong or double input
      FILTER (!REGEX(LCASE(?prefLabelEredienst), "^.*((\\byassin\\b)|(\\bdubbel\\b)|(\\barchiveren\\b)).*")).
    }
  }
  VALUES ?p {
    rdf:type
    mu:uuid
    skos:notation
    generiek:gestructureerdeIdentificator
  }
  ?s a adms:Identifier.
  ?s ?p ?o.
}
```

</details>

### Type `generiek:GestructureerdeIdentificator`

#### Properties

| Predicate                      | Range        | Could propagate to Public |
|--------------------------------|--------------|:-------------------------:|
| `dct:type`                     | `xsd:anyURI` |                           |
| `mu:uuid`                      | `xsd:string` |                           |
| `generiek:lokaleIdentificator` | `xsd:string` |                           |

#### Applied filters

- has a direct link to either an valid [Bestuur van de Eredienst](#type-eredienstenbestuurvandeeredienst) or [Centraal Bestuur van de Eredienst](#type-eredienstencentraalbestuurvandeeredienst)

#### Query

<details>
<summary>Expand</summary>

```sql
PREFIX erediensten: <http://data.lblod.info/vocabularies/erediensten/>
PREFIX lblodOrg: <http://lblod.data.gift/vocabularies/organisatie/>
PREFIX organisatie: <https://data.vlaanderen.be/ns/organisatie#>
PREFIX generiek: <https://data.vlaanderen.be/ns/generiek#>
PREFIX besluit: <http://data.vlaanderen.be/ns/besluit#>
PREFIX adms: <http://www.w3.org/ns/adms#>
PREFIX mu: <http://mu.semte.ch/vocabularies/core/>
PREFIX org: <http://www.w3.org/ns/org#>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX mandaat: <http://data.vlaanderen.be/ns/mandaat#>
PREFIX locn: <http://www.w3.org/ns/locn#>
PREFIX loc: <http://www.w3.org/2007/uwa/context/location.owl#>
PREFIX regorg: <http://www.w3.org/ns/regorg#>
CONSTRUCT {
  ?s ?p ?o
}
WHERE {
  {
    SELECT DISTINCT (?gestructureerdeIdentificator AS ?s)
    WHERE {
      VALUES ?eredienstType {
        erediensten:BestuurVanDeEredienst
        erediensten:CentraalBestuurVanDeEredienst
      }
      ?eredienst
        a ?eredienstType;
        skos:prefLabel ?prefLabelEredienst;
        # has a org:Site
        org:hasPrimarySite ?site;
        # has a adms:Identifier
        adms:identifier ?identifier;
        # is ACTIVE
        regorg:orgStatus <http://lblod.data.gift/concepts/63cc561de9188d64ba5840a42ae8f0d6>.
      # org:Site has a locn:Address
      ?site organisatie:bestaatUit ?address.
      # has besluit:Bestuursgaan
      ?bestuursorgaan besluit:bestuurt ?eredienst.
      # has besluit:Bestuursgaan "in tijd" with either a start-or or a start-& end-date
      ?bestuursorgaanInTijd generiek:isTijdspecialisatieVan ?bestuursorgaan.
      ?bestuursorgaanInTijd mandaat:bindingStart ?bindingStart.
      OPTIONAL {
        ?bestuursorgaanInTijd mandaat:bindingEinde ?bindingEinde.
      }
      # adms:Identifier has a skos:notation with value "KBO nummer" and generiek:GestructureerdeIdentificator
      ?identifier
        skos:notation "KBO nummer";
        generiek:gestructureerdeIdentificator ?gestructureerdeIdentificator.
      # skos:prefLabel does not idicate wrong or double input
      FILTER (!REGEX(LCASE(?prefLabelEredienst), "^.*((\\byassin\\b)|(\\bdubbel\\b)|(\\barchiveren\\b)).*")).
    }
  }
  VALUES ?p {
    rdf:type
    mu:uuid
    generiek:lokaleIdentificator
  }
  ?s a generiek:GestructureerdeIdentificator.
  ?s ?p ?o.
}
```

</details>

### Type `lblodOrg:BestuurseenheidClassificatieCode`

#### Properties

| Predicate           | Range                | Could propagate to Public |
|---------------------|----------------------|:-------------------------:|
| `dct:type`          | `xsd:anyURI`         |             x             |
| `mu:uuid`           | `xsd:string`         |             x             |
| `skos:inScheme`     | `skos:ConceptScheme` |                           |
| `skos:topConceptOf` | `skos:ConceptScheme` |                           |
| `skos:prefLabel`    | `xsd:string`         |             x             |

#### Applied filters

- is used by an [active](http://lblod.data.gift/concepts/63cc561de9188d64ba5840a42ae8f0d6) [Bestuur van de Eredienst](#type-eredienstenbestuurvandeeredienst) and/or [Centraal Bestuur van de Eredienst](#type-eredienstencentraalbestuurvandeeredienst)

### Type `besluit:Bestuursorgaan`

#### Properties

| Predicate            | Range                                      | Could propagate to Public |
|----------------------|--------------------------------------------|:-------------------------:|
| `dct:type`           | `xsd:anyURI`                               |             x             |
| `mu:uuid`            | `xsd:string`                               |             x             |
| `org:classification` | `lblodOrg:BestuursorgaanClassificatieCode` |             x             |
| `besluit:bestuurt`   | `xsd:string`                               |             x             |

#### :stop_sign: Missing

| Predicate              | Range          | Could propagate to Public |
|------------------------|----------------|:-------------------------:|
| `skos:prefLabel`       | `xsd:string`   |             x             |

#### Applied filters

- has a direct link to either an valid [Bestuur van de Eredienst](#type-eredienstenbestuurvandeeredienst) or [Centraal Bestuur van de Eredienst](#type-eredienstencentraalbestuurvandeeredienst)
  - NOTE: has at least one [Bestuursorgaan in Tijd](#type-besluitbestuursorgaan-in-tijd) with either an start-or a start-& end-date

#### Query

<details>
<summary>Expand</summary>

```sql
PREFIX erediensten: <http://data.lblod.info/vocabularies/erediensten/>
PREFIX lblodOrg: <http://lblod.data.gift/vocabularies/organisatie/>
PREFIX organisatie: <https://data.vlaanderen.be/ns/organisatie#>
PREFIX generiek: <https://data.vlaanderen.be/ns/generiek#>
PREFIX besluit: <http://data.vlaanderen.be/ns/besluit#>
PREFIX adms: <http://www.w3.org/ns/adms#>
PREFIX mu: <http://mu.semte.ch/vocabularies/core/>
PREFIX org: <http://www.w3.org/ns/org#>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX mandaat: <http://data.vlaanderen.be/ns/mandaat#>
PREFIX locn: <http://www.w3.org/ns/locn#>
PREFIX loc: <http://www.w3.org/2007/uwa/context/location.owl#>
PREFIX regorg: <http://www.w3.org/ns/regorg#>
CONSTRUCT {
  ?s ?p ?o
}
WHERE {
  {
    SELECT DISTINCT (?bestuursorgaan AS ?s)
    WHERE {
      VALUES ?eredienstType {
        erediensten:BestuurVanDeEredienst
        erediensten:CentraalBestuurVanDeEredienst
      }
      ?eredienst
        a ?eredienstType;
        skos:prefLabel ?prefLabelEredienst;
        # has a org:Site
        org:hasPrimarySite ?site;
        # is ACTIVE
        regorg:orgStatus <http://lblod.data.gift/concepts/63cc561de9188d64ba5840a42ae8f0d6>.
      # org:Site has a locn:Address
      ?site organisatie:bestaatUit ?address.
      # has besluit:Bestuursgaan
      ?bestuursorgaan besluit:bestuurt ?eredienst.
      # has besluit:Bestuursgaan "in tijd" with either a start-or a start-& end-date
      ?bestuursorgaanInTijd generiek:isTijdspecialisatieVan ?bestuursorgaan.
      ?bestuursorgaanInTijd mandaat:bindingStart ?bindingStart.
      OPTIONAL {
        ?bestuursorgaanInTijd mandaat:bindingEinde ?bindingEinde.
      }
      # skos:prefLabel does not idicate wrong or double input
      FILTER (!REGEX(LCASE(?prefLabelEredienst), "^.*((\\byassin\\b)|(\\bdubbel\\b)|(\\barchiveren\\b)).*")).
    }
  }
  VALUES ?p {
    rdf:type
    mu:uuid
    org:classification
    skos:prefLabel
    besluit:bestuurt
  }
  ?s a besluit:Bestuursorgaan.
  ?s ?p ?o .
}
```

</details>

### Type `besluit:Bestuursorgaan`-`in Tijd`

#### Properties

| Predicate                         | Range                    | Could propagate to Public |
|-----------------------------------|--------------------------|:-------------------------:|
| `dct:type`                        | `xsd:anyURI`             |             x             |
| `mu:uuid`                         | `xsd:string`             |             x             |
| `mandaat:bindingStart`            | `xsd:dateTime`           |             x             |
| `generiek:isTijdspecialisatieVan` | `besluit:Bestuursorgaan` |             x             |

#### Optionals

| Predicate              | Range          | Could propagate to Public |
|------------------------|----------------|:-------------------------:|
| `mandaat:bindingEinde` | `xsd:dateTime` |             x             |

#### Applied filters

- has a direct link to either an valid [Bestuur van de Eredienst](#type-eredienstenbestuurvandeeredienst) or [Centraal Bestuur van de Eredienst](#type-eredienstencentraalbestuurvandeeredienst)
  - NOTE: is a "Bestuursorgaan in Tijd" with either a `mandaat:bindingStart` or `mandaat:bindingStart` & `mandaat:bindingEinde`

#### Query

<details>
<summary>Expand</summary>

```sql
PREFIX erediensten: <http://data.lblod.info/vocabularies/erediensten/>
PREFIX lblodOrg: <http://lblod.data.gift/vocabularies/organisatie/>
PREFIX organisatie: <https://data.vlaanderen.be/ns/organisatie#>
PREFIX generiek: <https://data.vlaanderen.be/ns/generiek#>
PREFIX besluit: <http://data.vlaanderen.be/ns/besluit#>
PREFIX adms: <http://www.w3.org/ns/adms#>
PREFIX mu: <http://mu.semte.ch/vocabularies/core/>
PREFIX org: <http://www.w3.org/ns/org#>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX mandaat: <http://data.vlaanderen.be/ns/mandaat#>
PREFIX locn: <http://www.w3.org/ns/locn#>
PREFIX loc: <http://www.w3.org/2007/uwa/context/location.owl#>
PREFIX regorg: <http://www.w3.org/ns/regorg#>
CONSTRUCT {
  ?s ?p ?o
}
WHERE {
  {
    SELECT DISTINCT (?bestuursorgaanInTijd AS ?s)
    WHERE {
      VALUES ?eredienstType {
        erediensten:BestuurVanDeEredienst
        erediensten:CentraalBestuurVanDeEredienst
      }
      ?eredienst
        a ?eredienstType;
        skos:prefLabel ?prefLabelEredienst;
        # has a org:Site
        org:hasPrimarySite ?site;
        # is ACTIVE
        regorg:orgStatus <http://lblod.data.gift/concepts/63cc561de9188d64ba5840a42ae8f0d6>.
      # org:Site has a locn:Address
      ?site organisatie:bestaatUit ?address.
      # has besluit:Bestuursgaan
      ?bestuursorgaan besluit:bestuurt ?eredienst.
      # has besluit:Bestuursgaan "in tijd" with either a start-or a start-& end-date
      ?bestuursorgaanInTijd generiek:isTijdspecialisatieVan ?bestuursorgaan.
      ?bestuursorgaanInTijd mandaat:bindingStart ?bindingStart.
      OPTIONAL {
        ?bestuursorgaanInTijd mandaat:bindingEinde ?bindingEinde.
      }
      # skos:prefLabel does not idicate wrong or double input
      FILTER (!REGEX(LCASE(?prefLabelEredienst), "^.*((\\byassin\\b)|(\\bdubbel\\b)|(\\barchiveren\\b)).*")).
    }
  }
  VALUES ?p {
    rdf:type
    mu:uuid
    mandaat:bindingStart
    mandaat:bindingEinde
    generiek:isTijdspecialisatieVan
  }
  ?s a besluit:Bestuursorgaan.
  ?s ?p ?o .
}
```

</details>

### Type `lblodOrg:BestuursorgaanClassificatieCode`

#### Properties

| Predicate           | Range                | Could propagate to Public |
|---------------------|----------------------|:-------------------------:|
| `dct:type`          | `xsd:anyURI`         |             x             |
| `mu:uuid`           | `xsd:string`         |             x             |
| `skos:inScheme`     | `skos:ConceptScheme` |                           |
| `skos:topConceptOf` | `skos:ConceptScheme` |                           |
| `skos:prefLabel`    | `xsd:string`         |             x             |

#### Applied filters

- is used by an [Bestuursorgaan](#type-besluitbestuursorgaan) that is part off an [active](http://lblod.data.gift/concepts/63cc561de9188d64ba5840a42ae8f0d6) [Bestuur van de Eredienst](#type-eredienstenbestuurvandeeredienst) and/or [Centraal Bestuur van de Eredienst](#type-eredienstencentraalbestuurvandeeredienst)

#### Query

<details>
<summary>Expand</summary>

```sql
PREFIX erediensten: <http://data.lblod.info/vocabularies/erediensten/>
PREFIX lblodOrg: <http://lblod.data.gift/vocabularies/organisatie/>
PREFIX organisatie: <https://data.vlaanderen.be/ns/organisatie#>
PREFIX generiek: <https://data.vlaanderen.be/ns/generiek#>
PREFIX besluit: <http://data.vlaanderen.be/ns/besluit#>
PREFIX adms: <http://www.w3.org/ns/adms#>
PREFIX mu: <http://mu.semte.ch/vocabularies/core/>
PREFIX org: <http://www.w3.org/ns/org#>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX mandaat: <http://data.vlaanderen.be/ns/mandaat#>
PREFIX locn: <http://www.w3.org/ns/locn#>
PREFIX loc: <http://www.w3.org/2007/uwa/context/location.owl#>
PREFIX regorg: <http://www.w3.org/ns/regorg#>
CONSTRUCT {
  ?s ?p ?o
}
WHERE {
  {
    SELECT DISTINCT (?classificationBestuursorgaan AS ?s)
    WHERE {
      VALUES ?eredienstType {
        erediensten:BestuurVanDeEredienst
        erediensten:CentraalBestuurVanDeEredienst
      }
      ?eredienst
        a ?eredienstType;
        # ACTIVE
        regorg:orgStatus <http://lblod.data.gift/concepts/63cc561de9188d64ba5840a42ae8f0d6>.
      ?bestuursorgaan
        besluit:bestuurt ?eredienst;
        org:classification ?classificationBestuursorgaan.
    }
  }
  VALUES ?p {
    rdf:type
    mu:uuid
    skos:inScheme
    skos:topConceptOf
    skos:prefLabel
  }
  ?s a lblodOrg:BestuursorgaanClassificatieCode.
  ?s ?p ?o .
}
```

</details>

## Post-processing

The model adopted in Organisatieportaal is not completely in line with the model that is used in Loket. Therefore, some post-processing (mainly mapping) was done to make it work.

### Type mapping(s)

| Type in Organisatieportaal                  | Type in Loket                          |
|---------------------------------------------|----------------------------------------|
| `erediensten:BestuurVanDeEredienst`         | `besluit:Bestuurseenheid`              |
| `erediensten:CentraalBestuurVanDeEredienst` | `besluit:Bestuurseenheid`              |
| `lblodOrg:BestuurseenheidClassificatieCode` | `ext:BestuurseenheidClassificatieCode` |
| `lblodOrg:BestuursorgaanClassificatieCode`  | `ext:BestuursorgaanClassificatieCode`  |

> **NOTE:** the required types were **added, not replaced**

### Property mapping(s)

#### For type [`erediensten:BestuurVanDeEredienst`](#type-eredienstenbestuurvandeeredienst) & [`erediensten:CentraalBestuurVanDeEredienst`](#type-centraaleredienstenbestuurvandeeredienst)

| Property path in Organisatieportaal                                                  | Property in Loket               |
|--------------------------------------------------------------------------------------|---------------------------------|
| `org:classification`                                                                 | `besluit:classificatie`         |
| `adms:identifier/generiek:gestructureerdeIdentificator/generiek:lokaleIdentificator` | <sup>(1)</sup>`dct:identifier`  |     
|                                                                                      | <sup>(1)</sup>`ext:kbonummer`   |       
| `org:hasPrimarySite/organisatie:bestaatUit/locn:adminUnitL2`                         | <sup>(2)</sup>`ext:inProvincie` |       

> **NOTE:** the required properties were **added, not replaced**

##### <sup>(1)</sup>Value mapping for `dct:identifier` & `ext:kbonummer`

Organisatieportaal holds multiple [Identifier](#type-admsidentifier) resources behind the property `adms:identifier`. Loket is only interested in the string-value for the KBO-numbers. Therefore, only the [Identifier](#type-admsidentifier) with `skos:notation` "KBO nummer" was targeted for mapping.

##### <sup>(2)</sup>Value mapping for `ext:inProvincie`

Organisatieportaal keeps the provinces for an Eredienst as a string/label. In Loket the provinces are resources of the type `prov:Location`.
To make the data compatible with Loket model, extra value mapping was needed:

| Label Organisatieportaal | Resource in Loket                                                                                             |
|--------------------------|---------------------------------------------------------------------------------------------------------------|
| "Antwerpen"              | <http://data.lblod.info/id/werkingsgebieden/f2bda6eb42c1ab85c4ef36588a043ac2bfeffa31bfb88bb7abc597f01efe270b> |
| "Limburg"                | <http://data.lblod.info/id/werkingsgebieden/b6868be9ca6881b1020e6cff8d431531a1cff64b39dc92646a5173b3ee144516> |
| "Oost-Vlaanderen"        | <http://data.lblod.info/id/werkingsgebieden/a9a0cabd376a2b3a8eb838f15f6aeb1b63ffe49d527598994962e0d15ad2081c> |
| "Vlaams-Brabant"         | <http://data.lblod.info/id/werkingsgebieden/60a52229c92c1407e0549a573f820fb8a1f9fab5c82654b4b3493bc81be365de> |
| "West-Vlaanderen"        | <http://data.lblod.info/id/werkingsgebieden/9c503a712d448bc8b89c1f8802c207e30bd192bc8da3bf22509a547949a45301> |

#### For type [`besluit:Bestuursorgaan`](type-besluitbestuursorgaan)

| Property path in Organisatieportaal | Property in Loket                |
|-------------------------------------|----------------------------------|
| `generiek:isTijdspecialisatieVan`   | `mandaat:isTijdspecialisatieVan` |
| `org:classification`                | `besluit:classificatie`          |     

## Technical

### Unique prefixes

| Prefix        | URI                                                |
|---------------|----------------------------------------------------|
| `erediensten` | `http://data.lblod.info/vocabularies/erediensten/` |
| `lblodOrg`    | `http://lblod.data.gift/vocabularies/organisatie/` |
| `ext`         | `http://mu.semte.ch/vocabularies/ext/`             |

### Queries

Below you'll find a queries, based on the documentation above, that can be used to accomplish the following tasks:

<details>
<summary>Organisatieportaal export</summary>

```sql
PREFIX erediensten: <http://data.lblod.info/vocabularies/erediensten/>
PREFIX lblodOrg: <http://lblod.data.gift/vocabularies/organisatie/>
PREFIX organisatie: <https://data.vlaanderen.be/ns/organisatie#>
PREFIX generiek: <https://data.vlaanderen.be/ns/generiek#>
PREFIX besluit: <http://data.vlaanderen.be/ns/besluit#>
PREFIX adms: <http://www.w3.org/ns/adms#>
PREFIX mu: <http://mu.semte.ch/vocabularies/core/>
PREFIX org: <http://www.w3.org/ns/org#>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX mandaat: <http://data.vlaanderen.be/ns/mandaat#>
PREFIX locn: <http://www.w3.org/ns/locn#>
PREFIX loc: <http://www.w3.org/2007/uwa/context/location.owl#>
PREFIX regorg: <http://www.w3.org/ns/regorg#>
CONSTRUCT {
  ?s ?p ?o 
}
WHERE {
  {
    SELECT DISTINCT ?s ?p ?o
    WHERE {
      {
        SELECT DISTINCT (?eredienst AS ?s)
        WHERE {
          VALUES ?eredienstType {
            erediensten:BestuurVanDeEredienst
            erediensten:CentraalBestuurVanDeEredienst
          }
          ?eredienst
            a ?eredienstType;
            skos:prefLabel ?prefLabelEredienst;
            # has a org:Site
            org:hasPrimarySite ?site;
            # is ACTIVE
            regorg:orgStatus <http://lblod.data.gift/concepts/63cc561de9188d64ba5840a42ae8f0d6>.
          # org:Site has a locn:Address
          ?site organisatie:bestaatUit ?address.
          # has besluit:Bestuursgaan
          ?bestuursorgaan besluit:bestuurt ?eredienst.
          # has besluit:Bestuursgaan "in tijd" with either a start-or a start-& end-date
          ?bestuursorgaanInTijd generiek:isTijdspecialisatieVan ?bestuursorgaan.
          ?bestuursorgaanInTijd mandaat:bindingStart ?bindingStart.
          OPTIONAL {
            ?bestuursorgaanInTijd mandaat:bindingEinde ?bindingEinde.
          }
          # skos:prefLabel does not idicate wrong or double input
          FILTER (!REGEX(LCASE(?prefLabelEredienst), "^.*((\\byassin\\b)|(\\bdubbel\\b)|(\\barchiveren\\b)).*")).
        }
      }
      {
        VALUES ?p {
          rdf:type
          mu:uuid
          org:classification
          skos:prefLabel
          skos:altLabel
          org:hasPrimarySite
        }
        ?s ?p ?o.
      }
      UNION
      {
        VALUES ?p {
          adms:identifier
        }
        ?s ?p ?o.
        # FILTER
        ?o skos:notation "KBO nummer".
      }
    }
  }
  UNION
  {
    SELECT DISTINCT ?s ?p ?o
    WHERE {
      {
        SELECT DISTINCT (?identifier AS ?s)
        WHERE {
          VALUES ?eredienstType {
            erediensten:BestuurVanDeEredienst
            erediensten:CentraalBestuurVanDeEredienst
          }
          ?eredienst
            a ?eredienstType;
            skos:prefLabel ?prefLabelEredienst;
            # has a org:Site
            org:hasPrimarySite ?site;
            # has a adms:Identifier
            adms:identifier ?identifier;
            # is ACTIVE
            regorg:orgStatus <http://lblod.data.gift/concepts/63cc561de9188d64ba5840a42ae8f0d6>.
          # org:Site has a locn:Address
          ?site organisatie:bestaatUit ?address.
          # has besluit:Bestuursgaan
          ?bestuursorgaan besluit:bestuurt ?eredienst.
          # has besluit:Bestuursgaan "in tijd" with either an eind-date or a start-& end-date
          ?bestuursorgaanInTijd generiek:isTijdspecialisatieVan ?bestuursorgaan.
          ?bestuursorgaanInTijd mandaat:bindingStart ?bindingStart.
          OPTIONAL {
            ?bestuursorgaanInTijd mandaat:bindingEinde ?bindingEinde.
          }
          # adms:Identifier has a skos:notation with value "KBO nummer" and generiek:GestructureerdeIdentificator
          ?identifier
            skos:notation "KBO nummer";
            generiek:gestructureerdeIdentificator ?gestructureerdeIdentificator.
          # skos:prefLabel does not idicate wrong or double input
          FILTER (!REGEX(LCASE(?prefLabelEredienst), "^.*((\\byassin\\b)|(\\bdubbel\\b)|(\\barchiveren\\b)).*")).
        }
      }
      VALUES ?p {
        rdf:type
        mu:uuid
        skos:notation
        generiek:gestructureerdeIdentificator
      }
      ?s a adms:Identifier.
      ?s ?p ?o.
    }
  }
  UNION
  {
    SELECT DISTINCT ?s ?p ?o
    WHERE {
      {
        SELECT DISTINCT (?gestructureerdeIdentificator AS ?s)
        WHERE {
          VALUES ?eredienstType {
            erediensten:BestuurVanDeEredienst
            erediensten:CentraalBestuurVanDeEredienst
          }
          ?eredienst
            a ?eredienstType;
            skos:prefLabel ?prefLabelEredienst;
            # has a org:Site
            org:hasPrimarySite ?site;
            # has a adms:Identifier
            adms:identifier ?identifier;
            # is ACTIVE
            regorg:orgStatus <http://lblod.data.gift/concepts/63cc561de9188d64ba5840a42ae8f0d6>.
          # org:Site has a locn:Address
          ?site organisatie:bestaatUit ?address.
          # has besluit:Bestuursgaan
          ?bestuursorgaan besluit:bestuurt ?eredienst.
          # has besluit:Bestuursgaan "in tijd" with either a start-or a start-& end-date
          ?bestuursorgaanInTijd generiek:isTijdspecialisatieVan ?bestuursorgaan.
          ?bestuursorgaanInTijd mandaat:bindingStart ?bindingStart.
          OPTIONAL {
            ?bestuursorgaanInTijd mandaat:bindingEinde ?bindingEinde.
          }
          # adms:Identifier has a skos:notation with value "KBO nummer" and generiek:GestructureerdeIdentificator
          ?identifier
            skos:notation "KBO nummer";
            generiek:gestructureerdeIdentificator ?gestructureerdeIdentificator.
          # skos:prefLabel does not idicate wrong or double input
          FILTER (!REGEX(LCASE(?prefLabelEredienst), "^.*((\\byassin\\b)|(\\bdubbel\\b)|(\\barchiveren\\b)).*")).
        }
      }
      VALUES ?p {
        rdf:type
        mu:uuid
        generiek:lokaleIdentificator
      }
      ?s a generiek:GestructureerdeIdentificator.
      ?s ?p ?o.
    }
  }
  UNION
  {
    SELECT DISTINCT ?s ?p ?o
    WHERE {
      {
        SELECT DISTINCT (?site AS ?s)
        WHERE {
          VALUES ?eredienstType {
            erediensten:BestuurVanDeEredienst
            erediensten:CentraalBestuurVanDeEredienst
          }
          ?eredienst
            a ?eredienstType;
            skos:prefLabel ?prefLabelEredienst;
            # has a org:Site
            org:hasPrimarySite ?site;
            # is ACTIVE
            regorg:orgStatus <http://lblod.data.gift/concepts/63cc561de9188d64ba5840a42ae8f0d6>.
          # org:Site has a locn:Address
          ?site organisatie:bestaatUit ?address.
          # has besluit:Bestuursgaan
          ?bestuursorgaan besluit:bestuurt ?eredienst.
          # has besluit:Bestuursgaan "in tijd" with either a start-or a start-& end-date
          ?bestuursorgaanInTijd generiek:isTijdspecialisatieVan ?bestuursorgaan.
          ?bestuursorgaanInTijd mandaat:bindingStart ?bindingStart.
          OPTIONAL {
            ?bestuursorgaanInTijd mandaat:bindingEinde ?bindingEinde.
          }
          # skos:prefLabel does not idicate wrong or double input
          FILTER (!REGEX(LCASE(?prefLabelEredienst), "^.*((\\byassin\\b)|(\\bdubbel\\b)|(\\barchiveren\\b)).*")).
        }
      }
      VALUES ?p {
        rdf:type
        mu:uuid
        organisatie:bestaatUit
      }
      ?s a org:Site.
      ?s ?p ?o.
    }
  }
  UNION
  {
    SELECT DISTINCT ?s ?p ?o
    WHERE {
      {
        SELECT DISTINCT (?address AS ?s)
        WHERE {
          VALUES ?eredienstType {
            erediensten:BestuurVanDeEredienst
            erediensten:CentraalBestuurVanDeEredienst
          }
          ?eredienst
            a ?eredienstType;
            skos:prefLabel ?prefLabelEredienst;
            # has a org:Site
            org:hasPrimarySite ?site;
            # is ACTIVE
            regorg:orgStatus <http://lblod.data.gift/concepts/63cc561de9188d64ba5840a42ae8f0d6>.
          # org:Site has a locn:Address
          ?site organisatie:bestaatUit ?address.
          # has besluit:Bestuursgaan
          ?bestuursorgaan besluit:bestuurt ?eredienst.
          # has besluit:Bestuursgaan "in tijd" with either a start-or a start-& end-date
          ?bestuursorgaanInTijd generiek:isTijdspecialisatieVan ?bestuursorgaan.
          ?bestuursorgaanInTijd mandaat:bindingStart ?bindingStart.
          OPTIONAL {
            ?bestuursorgaanInTijd mandaat:bindingEinde ?bindingEinde.
          }
          # skos:prefLabel does not idicate wrong or double input
          FILTER (!REGEX(LCASE(?prefLabelEredienst), "^.*((\\byassin\\b)|(\\bdubbel\\b)|(\\barchiveren\\b)).*")).
        }
      }
      VALUES ?p {
        rdf:type
        mu:uuid
        locn:adminUnitL2
      }
      ?s a locn:Address.
      ?s ?p ?o.
    }
  }
  UNION
  {
    SELECT DISTINCT ?s ?p ?o
    WHERE {
      {
        SELECT DISTINCT (?classificationEredienst AS ?s)
        WHERE {
          VALUES ?eredienstType {
            erediensten:BestuurVanDeEredienst
            erediensten:CentraalBestuurVanDeEredienst
          }
          ?eredienst
            a ?eredienstType;
            org:classification ?classificationEredienst;
            # ACTIVE
            regorg:orgStatus <http://lblod.data.gift/concepts/63cc561de9188d64ba5840a42ae8f0d6>.
        }
      }
      VALUES ?p {
        rdf:type
        mu:uuid
        skos:inScheme
        skos:topConceptOf
        skos:prefLabel
      }
      ?s a lblodOrg:BestuurseenheidClassificatieCode.
      ?s ?p ?o .
    }
  }
  UNION
  {
    SELECT DISTINCT ?s ?p ?o
    WHERE {
      {
        SELECT DISTINCT (?bestuursorgaan AS ?s)
        WHERE {
          VALUES ?eredienstType {
            erediensten:BestuurVanDeEredienst
            erediensten:CentraalBestuurVanDeEredienst
          }
          ?eredienst
            a ?eredienstType;
            skos:prefLabel ?prefLabelEredienst;
            # has a org:Site
            org:hasPrimarySite ?site;
            # is ACTIVE
            regorg:orgStatus <http://lblod.data.gift/concepts/63cc561de9188d64ba5840a42ae8f0d6>.
          # org:Site has a locn:Address
          ?site organisatie:bestaatUit ?address.
          # has besluit:Bestuursgaan
          ?bestuursorgaan besluit:bestuurt ?eredienst.
          # has besluit:Bestuursgaan "in tijd" with either a eind-date or a start-& end-date
          ?bestuursorgaanInTijd generiek:isTijdspecialisatieVan ?bestuursorgaan.
          ?bestuursorgaanInTijd mandaat:bindingStart ?bindingStart.
          OPTIONAL {
            ?bestuursorgaanInTijd mandaat:bindingEinde ?bindingEinde.
          }
          # skos:prefLabel does not idicate wrong or double input
          FILTER (!REGEX(LCASE(?prefLabelEredienst), "^.*((\\byassin\\b)|(\\bdubbel\\b)|(\\barchiveren\\b)).*")).
        }
      }
      VALUES ?p {
        rdf:type
        mu:uuid
        org:classification
        skos:prefLabel
        besluit:bestuurt
      }
      ?s a besluit:Bestuursorgaan.
      ?s ?p ?o .
    }
  }
  UNION
  {
    SELECT DISTINCT ?s ?p ?o
    WHERE {
      {
        SELECT DISTINCT (?bestuursorgaanInTijd AS ?s)
        WHERE {
          VALUES ?eredienstType {
            erediensten:BestuurVanDeEredienst
            erediensten:CentraalBestuurVanDeEredienst
          }
          ?eredienst
            a ?eredienstType;
            skos:prefLabel ?prefLabelEredienst;
            # has a org:Site
            org:hasPrimarySite ?site;
            # is ACTIVE
            regorg:orgStatus <http://lblod.data.gift/concepts/63cc561de9188d64ba5840a42ae8f0d6>.
          # org:Site has a locn:Address
          ?site organisatie:bestaatUit ?address.
          # has besluit:Bestuursgaan
          ?bestuursorgaan besluit:bestuurt ?eredienst.
          # has besluit:Bestuursgaan "in tijd" with either a eind-date or a start-& end-date
          ?bestuursorgaanInTijd generiek:isTijdspecialisatieVan ?bestuursorgaan.
          ?bestuursorgaanInTijd mandaat:bindingStart ?bindingStart.
          OPTIONAL {
            ?bestuursorgaanInTijd mandaat:bindingEinde ?bindingEinde.
          }
          # skos:prefLabel does not idicate wrong or double input
          FILTER (!REGEX(LCASE(?prefLabelEredienst), "^.*((\\byassin\\b)|(\\bdubbel\\b)|(\\barchiveren\\b)).*")).
        }
      }
      VALUES ?p {
        rdf:type
        mu:uuid
        mandaat:bindingStart
        mandaat:bindingEinde
        generiek:isTijdspecialisatieVan
      }
      ?s a besluit:Bestuursorgaan.
      ?s ?p ?o .
    }
  }
  UNION
  {
    SELECT DISTINCT ?s ?p ?o
    WHERE {
      {
        SELECT DISTINCT (?classificationBestuursorgaan AS ?s)
        WHERE {
          VALUES ?eredienstType {
            erediensten:BestuurVanDeEredienst
            erediensten:CentraalBestuurVanDeEredienst
          }
          ?eredienst
            a ?eredienstType;
            # ACTIVE
            regorg:orgStatus <http://lblod.data.gift/concepts/63cc561de9188d64ba5840a42ae8f0d6>.
          ?bestuursorgaan
            besluit:bestuurt ?eredienst;
            org:classification ?classificationBestuursorgaan.
        }
      }
      VALUES ?p {
        rdf:type
        mu:uuid
        skos:inScheme
        skos:topConceptOf
        skos:prefLabel
      }
      ?s a lblodOrg:BestuursorgaanClassificatieCode.
      ?s ?p ?o .
    }
  }
}
```

</details>

> **Note:** works best with result format is **Turtle** or **N-Triples**

<details>
<summary>Basic type and property mappings</summary>

```sql
PREFIX erediensten: <http://data.lblod.info/vocabularies/erediensten/>
PREFIX lblodOrg: <http://lblod.data.gift/vocabularies/organisatie/>
PREFIX besluit: <http://data.vlaanderen.be/ns/besluit#>
PREFIX generiek: <https://data.vlaanderen.be/ns/generiek#>
PREFIX mu: <http://mu.semte.ch/vocabularies/core/>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX adms: <http://www.w3.org/ns/adms#>
PREFIX org: <http://www.w3.org/ns/org#>
PREFIX mandaat: <http://data.vlaanderen.be/ns/mandaat#>
PREFIX dct: <http://purl.org/dc/terms/>
PREFIX ext: <http://mu.semte.ch/vocabularies/ext/>

INSERT {
  GRAPH <http://mu.semte.ch/graphs/public> {

    # Map **tijdspecialisatie** Bestuursoorgaan
    ?tijdspecialisatie
      # From generiek:isTijdspecialisatieVan
      mandaat:isTijdspecialisatieVan ?bestuursorgaan.

    # Map Bestuursoorgaan classificatie
    ?classificationBestuursorgaan
      a ext:BestuursorgaanClassificatieCode.

    # Map Bestuursoorgaan
    ?bestuursorgaan
      # From org:classification
      besluit:classificatie ?classificationBestuursorgaan.

    # Map Bestuurseenheid classificatie
    ?classificationEredienst a
        ext:BestuurseenheidClassificatieCode.

    # Map Eredienst
    ?eredienst
      a besluit:Bestuurseenheid;
      # From org:classification
      besluit:classificatie ?classificationEredienst;
      # From adms:identifier/generiek:gestructureerdeIdentificator/generiek:lokaleIdentificator
      dct:identifier ?KBONummer;
      # From adms:identifier/generiek:gestructureerdeIdentificator/generiek:lokaleIdentificator
      ext:kbonummer ?KBONummer.

  }
}
WHERE {
  GRAPH <http://mu.semte.ch/graphs/public> {
    VALUES ?type {
      erediensten:BestuurVanDeEredienst
      erediensten:CentraalBestuurVanDeEredienst
    }
    # Selecting relevant data from an Eredienst
    ?eredienst
      a ?type;
      org:classification ?classificationEredienst;
      # Nested resource in OP
      adms:identifier ?identifierEredienst.

    # Selecting relevant data from Identifier
    OPTIONAL {
       ?identifierEredienst
        a adms:Identifier;
        skos:notation "KBO nummer";
        generiek:gestructureerdeIdentificator/generiek:lokaleIdentificator ?KBONummer.
    }

    # Selecting relevant data from Eredienst classificatie
    ?classificationEredienst
      a lblodOrg:BestuurseenheidClassificatieCode.

    # Selecting relevant data from Bestuursoorgaan
    ?bestuursorgaan
      a besluit:Bestuursorgaan;
      org:classification ?classificationBestuursorgaan;
      # OP does not deliver a prefLabel
      # skos:prefLabel ?prefLabelBestuursorgaan;
      besluit:bestuurt ?eredienst. # Link to current Eredienst

    # Selecting relevant data from Bestuursorgaan classificatie
    ?classificationBestuursorgaan
      a lblodOrg:BestuursorgaanClassificatieCode.

    # Selecting relevant data from **tijdspecialisatie** Bestuursoorgaan
    ?tijdspecialisatie
      a besluit:Bestuursorgaan;
      generiek:isTijdspecialisatieVan ?bestuursorgaan. # Link to current bestuursorgaan
  }
}
```

</details>

<details>
<summary>Value mapping for `ext:inProvincie`</summary>

```sql
PREFIX erediensten: <http://data.lblod.info/vocabularies/erediensten/>
PREFIX organisatie: <https://data.vlaanderen.be/ns/organisatie#>
PREFIX org: <http://www.w3.org/ns/org#>
PREFIX locn: <http://www.w3.org/ns/locn#>
PREFIX ext: <http://mu.semte.ch/vocabularies/ext/>

INSERT {
  GRAPH <http://mu.semte.ch/graphs/public> {

    # Map Eredienst
    ?eredienst
      # From org:hasPrimarySite/organisatie:bestaatUit/locn:adminUnitL2
      ext:inProvincie ?werkingsgebied.
  }
}
WHERE {
  GRAPH <http://mu.semte.ch/graphs/public> {

    # Map between Loket Werkingsgebied Concepts and OP Province Labels
    VALUES ( ?type ?werkingsgebied ?adminUnitL2Address ) {
      (  erediensten:BestuurVanDeEredienst <http://data.lblod.info/id/werkingsgebieden/f2bda6eb42c1ab85c4ef36588a043ac2bfeffa31bfb88bb7abc597f01efe270b> "Antwerpen" )
      (  erediensten:BestuurVanDeEredienst <http://data.lblod.info/id/werkingsgebieden/b6868be9ca6881b1020e6cff8d431531a1cff64b39dc92646a5173b3ee144516> "Limburg" )
      (  erediensten:BestuurVanDeEredienst <http://data.lblod.info/id/werkingsgebieden/a9a0cabd376a2b3a8eb838f15f6aeb1b63ffe49d527598994962e0d15ad2081c> "Oost-Vlaanderen" )
      (  erediensten:BestuurVanDeEredienst <http://data.lblod.info/id/werkingsgebieden/60a52229c92c1407e0549a573f820fb8a1f9fab5c82654b4b3493bc81be365de> "Vlaams-Brabant" )
      (  erediensten:BestuurVanDeEredienst <http://data.lblod.info/id/werkingsgebieden/9c503a712d448bc8b89c1f8802c207e30bd192bc8da3bf22509a547949a45301> "West-Vlaanderen" )
      (  erediensten:CentraalBestuurVanDeEredienst <http://data.lblod.info/id/werkingsgebieden/f2bda6eb42c1ab85c4ef36588a043ac2bfeffa31bfb88bb7abc597f01efe270b> "Antwerpen" )
      (  erediensten:CentraalBestuurVanDeEredienst <http://data.lblod.info/id/werkingsgebieden/b6868be9ca6881b1020e6cff8d431531a1cff64b39dc92646a5173b3ee144516> "Limburg" )
      (  erediensten:CentraalBestuurVanDeEredienst <http://data.lblod.info/id/werkingsgebieden/a9a0cabd376a2b3a8eb838f15f6aeb1b63ffe49d527598994962e0d15ad2081c> "Oost-Vlaanderen" )
      (  erediensten:CentraalBestuurVanDeEredienst <http://data.lblod.info/id/werkingsgebieden/60a52229c92c1407e0549a573f820fb8a1f9fab5c82654b4b3493bc81be365de> "Vlaams-Brabant" )
      (  erediensten:CentraalBestuurVanDeEredienst <http://data.lblod.info/id/werkingsgebieden/9c503a712d448bc8b89c1f8802c207e30bd192bc8da3bf22509a547949a45301> "West-Vlaanderen" )
    }

    # Selecting relevant data from an Eredienst
    ?eredienst
      a ?type;
      # Nested resource in OP
      org:hasPrimarySite ?primarySiteEredienst.

    # Selecting relevant data from Site
    ?primarySiteEredienst
      a org:Site;
      organisatie:bestaatUit/locn:adminUnitL2 ?adminUnitL2Address.
  }
}
```

</details>