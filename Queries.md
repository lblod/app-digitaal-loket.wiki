# Queries
This page helps to document often used queries. 

## Export queries
### bestuurseenheid & bestuursorganen by classification UUID

```sparql
PREFIX mandaat: <http://data.vlaanderen.be/ns/mandaat#>
PREFIX prov: <http://www.w3.org/ns/prov#>
PREFIX mu: <http://mu.semte.ch/vocabularies/core/>
PREFIX besluit: <http://data.vlaanderen.be/ns/besluit#>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX ext: <http://mu.semte.ch/vocabularies/ext/>
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>


CONSTRUCT {
   ?bestuurseenheid a besluit:Bestuurseenheid;
                    mu:uuid ?bestuurseenheidUUID;
                    besluit:classificatie ?classificatie;
                    skos:prefLabel ?prefLabel;
                    skos:altLabel ?altLabel;
                    ext:wilMailOntvangen ?wilMailOntvangen;
                    ext:isTrailUser ?isTrailUser;
                    besluit:werkingsgebied ?werkingsgebied;
                    ext:inProvincie ?provincie.
  
   ?classificatie a ext:BestuurseenheidClassificatieCode;
                  mu:uuid ?classificatieUUID;
                  skos:prefLabel ?classificatieLabel.
  
   ?werkingsgebied a prov:Location;
       mu:uuid ?werkingsgebiedUUID;
       rdfs:label ?werkingsgebiedLabel;
       ext:werkingsgebiedNiveau ?werkingsgebiedNiveau.
      
   ?provincie a prov:Location;
      mu:uuid ?provincieUUID;
      rdfs:label ?provincieLabel;
      ext:werkingsgebiedNiveau ?provincieNiveau.
  
   ?bestuursorgaan besluit:bestuurt ?bestuurseenheid.
  
   ?bestuursorgaan a besluit:Bestuursorgaan;
      mu:uuid ?bestuursorgaanUUID;
      skos:prefLabel ?bestuursorgaanLabel;
      mandaat:bindingEinde ?mandaatEinde;
      mandaat:bindingStart ?mandaatStart;
      mandaat:isTijdspecialisatieVan ?bestuursorgaanInTijd;
      besluit:classificatie ?bestuursorgaanClassificatie.

  
  } WHERE {
    VALUES ?classificatieUUID {
      "5ab0e9b8a3b2ca7c5e000000" #provincie
      "5ab0e9b8a3b2ca7c5e000001" #gemeente
      "66ec74fd-8cfc-4e16-99c6-350b35012e86" #bestuur-eredienst
    }
      
    ?classificatie mu:uuid ?classificatieUUID;
                   skos:prefLabel ?classificatieLabel.

    ?bestuurseenheid a besluit:Bestuurseenheid;
       besluit:classificatie ?classificatie;
       mu:uuid ?uuid;
       skos:prefLabel ?prefLabel.

    OPTIONAL {
      ?bestuurseenheid skos:altLabel ?altLabel.
    }
  
    OPTIONAL {
       ?bestuurseenheid besluit:werkingsgebied ?werkingsgebied.
       ?werkingsgebied mu:uuid ?werkingsgebiedUUID.

       OPTIONAL {
         ?werkingsgebied rdfs:label ?werkingsgebiedLabel.
       }
       OPTIONAL {
         ?werkingsgebied ext:werkingsgebiedNiveau ?werkingsgebiedNiveau.
       }                       
    }
  
    OPTIONAL {
       ?bestuurseenheid ext:inProvincie ?provincie.
       ?provincie mu:uuid ?provincieUUID.
    
       OPTIONAL {
         ?provincie rdfs:label ?provincieLabel.
       }
       OPTIONAL {
         ?provincie ext:werkingsgebiedNiveau ?provincieNiveau.
       }   
    }
    
    OPTIONAL {
      ?bestuursorgaan a besluit:Bestuursorgaan;
         besluit:bestuurt ?bestuurseenheid;
         mu:uuid ?bestuursorgaanUUID;
         skos:prefLabel ?bestuursorgaanLabel;
         besluit:classificatie ?bestuursorgaanClassificatie.

      OPTIONAL {
        ?bestuursorgaan mandaat:bindingEinde ?mandaatEinde.
      }
    
      OPTIONAL {
        ?bestuursorgaan mandaat:bindingStart ?mandaatStart.
      }
    }
  
}
```


## Bestuursorgaan in tijd by classification UUID

```sparql
PREFIX mandaat: <http://data.vlaanderen.be/ns/mandaat#>
PREFIX prov: <http://www.w3.org/ns/prov#>
PREFIX mu: <http://mu.semte.ch/vocabularies/core/>
PREFIX besluit: <http://data.vlaanderen.be/ns/besluit#>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX ext: <http://mu.semte.ch/vocabularies/ext/>
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>


CONSTRUCT {  
   ?bestuursorgaan mandaat:isTijdspecialisatieVan ?bot.
  
   ?bot a besluit:Bestuursorgaan;
      mu:uuid ?botUUID;
      skos:prefLabel ?botLabel;
      mandaat:bindingEinde ?mandaatEinde;
      mandaat:bindingStart ?mandaatStart;
      besluit:classificatie ?botClassificatie.

  
  } WHERE {
    VALUES ?classificatieUUID {
      "5ab0e9b8a3b2ca7c5e000000" #provincie
      "5ab0e9b8a3b2ca7c5e000001" #gemeente
      "66ec74fd-8cfc-4e16-99c6-350b35012e86" #bestuur-eredienst
    }
      
    ?classificatie mu:uuid ?classificatieUUID.

    ?bestuurseenheid besluit:classificatie ?classificatie.
    ?bestuursorgaan mandaat:isTijdspecialisatieVan ?bot.


    OPTIONAL {
      ?bot a besluit:Bestuursorgaan;
         besluit:bestuurt ?bestuurseenheid;
         mu:uuid ?botUUID;
         skos:prefLabel ?botLabel;
         besluit:classificatie ?botClassificatie.

      OPTIONAL {
        ?bot mandaat:bindingEinde ?mandaatEinde.
      }
    
      OPTIONAL {
        ?bot mandaat:bindingStart ?mandaatStart.
      }
    }
  
} LIMIT 50000
```