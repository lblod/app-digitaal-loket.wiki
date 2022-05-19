# Description
This page will explain you how to add a new subsidie in the Subsidie module of loket. This subsidie will appear in the list of `Beschikbare Subsidiemaatregelen` in de subsidie module. 

![image](https://user-images.githubusercontent.com/52280338/168996753-b5568c22-a966-44a8-ba3e-e66b716d53da.png)

## Relevant services
- [subsidie-application-management-service](https://github.com/lblod/subsidy-applications-management-service)
- [subsidy-application-flow-management-service](https://github.com/lblod/subsidy-application-flow-management-service)
## Relevant addons
- [ember-submission-form-fields](https://github.com/lblod/ember-submission-form-fields)

## Subsidie Structure
![subsidie-structure](https://user-images.githubusercontent.com/52280338/169005612-7b688efc-4e2a-4f39-8f00-690616c84b3a.png)

A subsidie form can exist of multiple steps (orange). In the app these steps are visible on the left side of a subsidie form. A form always requires at least one step. if we zoom in on a step we will see that it can have multiple versions (green). In theory you should never edit an existing step that has already been deployed (some exceptions apply e.g. typo's). So whenever you want to create a new field or make rather big changes to an already existing step, you then would create a new version for it. Each version then has a form.json & form.ttl file where the actual structure of the form is defined.

## Guide
We will be creating a simple form called `Practice` that has 1 subsidie step `Proposal` and 1 version for that step. We will keep the form simple. The user will be able to enter its contact details and banking information.

## Preparing folder & files

Let open app-digitaal-loket repo and create the nescessary folder and files for our new Practice subsidie. Subsidie forms are created under `/config/subsidie-application-management/forms/`. You should normally already see a couple of folders inside there. This is where our new subsidie form will exist.

![image](https://user-images.githubusercontent.com/52280338/168999457-13a9809d-47d4-4abc-b3cf-abc8f78b3546.png)

Form folder template
`/config/subsidie-application-management-service/forms/${FORM-NAME}/${STEP-NAME}/versions/${VERSION-DATE}/`

Lets create the folder strucutre following the template above.

**FORM-NAME:** Is the name of the form, in our case `practice`.

**STEP-NAME:** Is the name of a step of our form. As previously mentioned we will create a `proposal` step. If in the future you would like an extra step then you would simply create a new folder here similar to `proposal`.

**VERSION-DATE:** This date will be used by the application-management-service to determine the latest version that will be used. You can generate a date by entering the following command in your terminal: `date +%Y%m%d%H%M%S`. Use the output of this command as the folder name of VERSION-DATE

Inside the VERSION-DATE folder you can already create an empty `form.json` & `form.ttl file. You folder structure should normally now look something like this:

```
config/
└── subsidie-application-management/
    └── forms/
        ├── climate
        ├── GZG
        ├── ...
        └── practice/
            └── proposal/
                └── versions/
                    └── 20220518120527/
                        ├── form.ttl
                        └── form.json
```

## form.ttl

Now that we have out folder structure and files prepared, lets insert some fields into the form.ttl file. Here we will define the fields that we want our users to fill in. For this guide we will be copy-pasting the code as explaining the form.ttl structure is out of scope for this guide.

Subsidy forms, a lot of the time, have repeating fields (e.g. contact information). You can definitely just copy those parts from already existing forms and reuse them that way or use our beginner friendly form builder for more custom fields https://poc-form-builder.relance.s.redpencil.io/.

Copy the following code into your form.ttl file

```
@prefix form: <http://lblod.data.gift/vocabularies/forms/> .
@prefix sh: <http://www.w3.org/ns/shacl#>.
@prefix mu: <http://mu.semte.ch/vocabularies/core/> .
@prefix fieldGroups: <http://data.lblod.info/field-groups/> .
@prefix fields: <http://data.lblod.info/fields/> .
@prefix displayTypes: <http://lblod.data.gift/display-types/> .
@prefix skos: <http://www.w3.org/2004/02/skos/core#>.
@prefix schema: <http://schema.org/>.
@prefix foaf: <http://xmlns.com/foaf/0.1/>.
@prefix lblodSubsidie: <http://lblod.data.gift/vocabularies/subsidie/>.
@prefix planSamenleven: <http://lblod.data.gift/vocabularies/subsidie/plan-samenleven/>.
@prefix dct: <http://purl.org/dc/terms/>.
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>.
@prefix nie: <http://www.semanticdesktop.org/ontologies/2007/01/19/nie#>.

##########################################################
# Property groups
##########################################################

fields:4558f2d6-1ba4-4211-beb9-5e3a4b65b975 a form:PropertyGroup;
    mu:uuid "4558f2d6-1ba4-4211-beb9-5e3a4b65b975";
    sh:description "parent property-group, used to group fields and property-groups together";
    sh:order 1 .

fields:2232cd10-01d6-4f67-966a-2c22932437b4 a form:PropertyGroup;
    mu:uuid "2232cd10-01d6-4f67-966a-2c22932437b4";
    sh:description "contact information";
    sh:order 2;
    sh:name "Contactgegevens contactpersoon" ;
    form:help "Dit is de persoon die gecontacteerd wordt bij de opvolging van dit dossier." ;
    sh:group fields:4558f2d6-1ba4-4211-beb9-5e3a4b65b975 .

fields:386530d7-b4b4-41c9-8146-e2d8d629d77f a form:PropertyGroup;
    mu:uuid "386530d7-b4b4-41c9-8146-e2d8d629d77f";
    sh:description "payment";
    sh:order 3;
    sh:name "Betaling" ;
    sh:group fields:4558f2d6-1ba4-4211-beb9-5e3a4b65b975 .

##########################################################
# Contact info
##########################################################

fields:e19e245a-c24b-4fb5-84b8-a7e2744ce9a0 a form:Field ;
    mu:uuid "e19e245a-c24b-4fb5-84b8-a7e2744ce9a0";
    sh:name "Voornaam contactpersoon" ;
    sh:order 30 ;
    sh:path ( schema:contactPoint foaf:firstName ) ;
    form:validations
    [ a form:RequiredConstraint ;
        form:grouping form:Bag ;
        sh:path ( schema:contactPoint foaf:firstName ) ;
        sh:resultMessage "Dit veld is verplicht."@nl
    ] ;
    form:displayType displayTypes:defaultInput ;
    sh:group fields:2232cd10-01d6-4f67-966a-2c22932437b4 .

fields:82258a58-6c67-4b0a-a26d-0676b88886ad a form:Field ;
    mu:uuid "82258a58-6c67-4b0a-a26d-0676b88886ad";
    sh:name "Familienaam contactpersoon" ;
    sh:order 31 ;
    sh:path ( schema:contactPoint foaf:familyName ) ;
    form:validations
    [ a form:RequiredConstraint ;
        form:grouping form:Bag ;
        sh:path ( schema:contactPoint foaf:familyName ) ;
        sh:resultMessage "Dit veld is verplicht."@nl
    ] ;
    form:displayType displayTypes:defaultInput ;
    sh:group fields:2232cd10-01d6-4f67-966a-2c22932437b4 .

fields:6285341d-a0ad-4933-bb5f-c49016b0f935 a form:Field ;
    mu:uuid "6285341d-a0ad-4933-bb5f-c49016b0f935";
    sh:name "Telefoonnummer" ;
    sh:order 32 ;
    sh:path ( schema:contactPoint schema:telephone ) ;
    form:validations
    [ a form:RequiredConstraint ;
        form:grouping form:Bag ;
        sh:path ( schema:contactPoint schema:telephone ) ;
        sh:resultMessage "Dit veld is verplicht."@nl
    ] ,
    [ a form:ValidPhoneNumber ;
        form:grouping form:MatchEvery ;
        form:defaultCountry "BE" ;
        sh:path ( schema:contactPoint schema:telephone ) ;
        sh:resultMessage "Geef een geldig telefoonnummer in."@nl
    ] ;
    form:displayType displayTypes:defaultInput ;
    sh:group fields:2232cd10-01d6-4f67-966a-2c22932437b4 .

fields:31c743c7-b243-4ca7-a6c1-dc5f03cb5afb a form:Field ;
    mu:uuid "31c743c7-b243-4ca7-a6c1-dc5f03cb5afb";
    sh:name "Mailadres" ;
    sh:order 33 ;
    sh:path ( schema:contactPoint schema:email ) ;
    form:validations
    [ a form:RequiredConstraint ;
        form:grouping form:Bag ;
        sh:path ( schema:contactPoint schema:email ) ;
        sh:resultMessage "Dit veld is verplicht."@nl
    ] ,
    [ a form:ValidEmail ;
        form:grouping form:MatchEvery ;
        sh:path ( schema:contactPoint schema:email ) ;
        sh:resultMessage "Geef een geldig e-mailadres op."@nl
    ] ;
    form:displayType displayTypes:defaultInput ;
    sh:group fields:2232cd10-01d6-4f67-966a-2c22932437b4 .

##########################################################
# Bank account
##########################################################

fields:9b706641-f834-4f91-87ab-d490f7aa0ed7 a form:Field ;
    mu:uuid "9b706641-f834-4f91-87ab-d490f7aa0ed7";
    sh:name "Rekeningnummer uitbetaling" ;
    form:help "IBAN: BE00 0000 0000 0000" ;
    sh:order 41 ;
    sh:path ( schema:bankAccount schema:identifier ) ;
    form:validations
    [ a form:RequiredConstraint ;
        form:grouping form:Bag ;
        sh:path ( schema:bankAccount schema:identifier ) ;
        sh:resultMessage "Dit veld is verplicht."@nl
    ] ,
    [ a form:ValidIBAN ;
        form:grouping form:MatchEvery ;
        sh:path ( schema:bankAccount schema:identifier ) ;
        sh:resultMessage "Geef een geldig IBAN op."@nl
    ] ;
    form:displayType displayTypes:defaultInput ;
    sh:group fields:386530d7-b4b4-41c9-8146-e2d8d629d77f .

fields:5f2ae097-ce97-4a52-a5db-501cf9e114c4 a form:Field ;
    mu:uuid "5f2ae097-ce97-4a52-a5db-501cf9e114c4";
    sh:name "Voeg een bevestingsbrief toe dat dit rekeningnummer gebruikt mag worden, ondertekend door de burgemeester en medeondertekend door de financieel directeur." ;
    form:help "Deze brief moet enkel toegevoegd worden als dit niet het rekeningnummer is waarop het aandeel van het gemeentefonds wordt gestort." ;
    sh:order 42 ;
    sh:path ( schema:bankAccount dct:hasPart ) ;
    form:displayType displayTypes:files ;
    sh:group fields:386530d7-b4b4-41c9-8146-e2d8d629d77f .

##########################################################
# Hidden field required for all variations of URL or FILE
# input field which require validation.
# It makes sure there is a type attached to hasPart object.
# This enables correct validation in both front and backend.
##########################################################

fields:ccb94821-be31-43fa-87df-ef64e3c4ce45 a form:Field ;
    mu:uuid "ccb94821-be31-43fa-87df-ef64e3c4ce45" ;
    sh:name "Type RemoteDataObject or FileDataObject [hidden input]" ;
    sh:order 43 ;
    sh:path ( schema:bankAccount dct:hasPart rdf:type );
    sh:group fields:386530d7-b4b4-41c9-8146-e2d8d629d77f .

##########################################################
# Main
##########################################################
fieldGroups:main a form:FieldGroup ;
    mu:uuid "1731d8a4-f437-4fa3-953f-243a77502abd" ;
    form:hasField

        ### First name contact person
        fields:e19e245a-c24b-4fb5-84b8-a7e2744ce9a0 ,

        ### Last name contact person
        fields:82258a58-6c67-4b0a-a26d-0676b88886ad ,

        ### Phone
        fields:6285341d-a0ad-4933-bb5f-c49016b0f935 ,

        ### Email
        fields:31c743c7-b243-4ca7-a6c1-dc5f03cb5afb ,

        ### Bank account number ###
        fields:9b706641-f834-4f91-87ab-d490f7aa0ed7 ,

        ### Confirmation letter ###
        fields:5f2ae097-ce97-4a52-a5db-501cf9e114c4 .

form:1a18f935-a4af-4805-8df4-dd096f2d58e4 a form:Form ;
    mu:uuid "1a18f935-a4af-4805-8df4-dd096f2d58e4" ;
    form:hasFieldGroup fieldGroups:main .

```


## form.json
The form.json is used to specify which triples should be available when opening an already existing form. If you leave this file empty, you will notice that whenever you fill in you form, send it and reload the page, all the data will be "gone" as all fields would appear empty. This is because the subsidie-application-management-service does not know which fields you want it to return for filled in forms.

Paste the following code into your form.json file

```
{
  "source": {
    "prefixes": [
      "PREFIX mu: <http://mu.semte.ch/vocabularies/core/>",
      "PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>",
      "PREFIX dct: <http://purl.org/dc/terms/>",
      "PREFIX skos: <http://www.w3.org/2004/02/skos/core#>",
      "PREFIX subsidie: <http://data.vlaanderen.be/ns/subsidie#>",
      "PREFIX lblodSubsidie: <http://lblod.data.gift/vocabularies/subsidie/>",
      "PREFIX pav: <http://purl.org/pav/>",
      "PREFIX schema: <http://schema.org/>",
      "PREFIX foaf: <http://xmlns.com/foaf/0.1/>",
      "PREFIX gleif: <https://www.gleif.org/ontology/Base/>",
      "PREFIX ext: <http://mu.semte.ch/vocabularies/ext/>",
      "PREFIX adms: <http://www.w3.org/ns/adms#>",
      "PREFIX nie: <http://www.semanticdesktop.org/ontologies/2007/01/19/nie#>"
    ],
    "properties": [
      {
        "s-prefix": "schema:contactPoint",
        "properties": [
          "foaf:firstName",
          "foaf:familyName",
          "schema:telephone",
          "schema:email"
        ]
      },
      {
        "s-prefix": "schema:bankAccount",
        "properties": [
          "schema:identifier",
          {
            "s-prefix": "dct:hasPart",
            "properties": [
              "rdf:type"
            ]
          }
        ]
      }
    ]
  }
}

```

## migration file

Now to tie everything together we need to create a migration file. You can use the following template to do so.

```

PREFIX mobiliteit: <https://data.vlaanderen.be/ns/mobiliteit#>
PREFIX lblodSubsidie: <http://lblod.data.gift/vocabularies/subsidie/>
PREFIX dct: <http://purl.org/dc/terms/>
PREFIX subsidie: <http://data.vlaanderen.be/ns/subsidie#>
PREFIX gleif: <https://www.gleif.org/ontology/Base/>
PREFIX mu: <http://mu.semte.ch/vocabularies/core/>
PREFIX cpsv: <http://purl.org/vocab/cpsv#>
PREFIX common: <http://www.w3.org/2007/uwa/context/common.owl#>
PREFIX xkos: <http://rdf-vocabulary.ddialliance.org/xkos#>
PREFIX qb: <http://purl.org/linked-data/cube#>

INSERT DATA {
  GRAPH <http://mu.semte.ch/graphs/public>{
    <http://lblod.data.info/id/subsidy-measure-offers/${FORM-UUID}>
      a <http://data.vlaanderen.be/ns/subsidie#SubsidiemaatregelAanbod>;
      mu:uuid "${FORM-UUID}";
      dct:title """${VISIBLE-FORM-TITLE}""";
      skos:prefLabel """${FORM-TITLE}""";
      skos:related <${INFO-URL}>;
      cpsv:follows <http://data.lblod.info/id/subsidy-procedural-steps/${FORM-STEP-UUID}>;
      lblodSubsidie:heeftReeks <http://lblod.data.info/id/subsidy-measure-offer-series/${FORM-SERIES-UUID}>.

    <http://data.lblod.info/id/subsidy-procedural-steps/${FORM-STEP-UUID}> a subsidie:Subsidieprocedurestap;
      mu:uuid "${FORM-STEP-UUID}";
      dct:description """${FORM-STEP-NAME}""";
      mobiliteit:periode <http://data.lblod.info/id/periodes/${FORM-STEP-PERIODE-UUID}>.

    <http://lblod.data.info/id/subsidy-measure-offer-series/${FORM-SERIES-UUID}> a lblodSubsidie:SubsidiemaatregelAanbodReeks;
      mu:uuid "${FORM-SERIES-UUID}";
      dct:title "${FORM-SERIES-NAME}"@nl;
      dct:description "${FORM-SERIES-DATE-DESCRIPTION}"@nl ;
      common:active <http://lblod.data.info/id/subsidie-application-flows/${FORM-FLOW-UUID}> ;
      mobiliteit:periode <http://data.lblod.info/id/periodes/${FORM-FLOW-PERIODE-UUID}> ;
      lblodSubsidie:heeftSubsidieprocedurestap <http://data.lblod.info/id/subsidy-procedural-steps/${FORM-STEP-UUID}>.

    <http://lblod.data.info/id/subsidie-application-flows/${FORM-FLOW-UUID}> a lblodSubsidie:ApplicationFlow;
      mu:uuid "${FORM-FLOW-UUID}";
      xkos:belongsTo <http://lblod.data.info/id/subsidy-measure-offer-series/${FORM-SERIES-UUID}>;
      xkos:next <http://lblod.data.info/id/subsidie-application-flow-steps/${FORM-APPLICATION-STEP-UUID}>.

    <http://lblod.data.info/id/subsidie-application-flow-steps/${FORM-APPLICATION-STEP-UUID}> a lblodSubsidie:ApplicationStep;
      mu:uuid "${FORM-APPLICATION-STEP-UUID}";
      qb:order 0;
      dct:references <http://data.lblod.info/id/subsidy-procedural-steps/${FORM-STEP-UUID}>;
      dct:isPartOf <http://lblod.data.info/id/subsidie-application-flows/${FORM-FLOW-UUID}>;
      dct:source <${FORM-FILE-LOCATION}>.

    <http://data.lblod.info/id/periodes/${FORM-FLOW-PERIODE-UUID}> a <http://data.europa.eu/m8g/PeriodOfTime>;
      mu:uuid "${FORM-FLOW-PERIODE-UUID}";
      <http://data.europa.eu/m8g/startTime> "${FORM-FLOW-START-DATE}"^^<http://www.w3.org/2001/XMLSchema#dateTime>;
      <http://data.europa.eu/m8g/endTime> "${FORM-FLOW-END-DATE}"^^<http://www.w3.org/2001/XMLSchema#dateTime>.

    <http://data.lblod.info/id/periodes/${FORM-STEP-PERIODE-UUID}> a <http://data.europa.eu/m8g/PeriodOfTime>;
      mu:uuid "${FORM-STEP-PERIODE-UUID}";
      <http://data.europa.eu/m8g/startTime> "${FORM-PERIODE-START-DATE}"^^<http://www.w3.org/2001/XMLSchema#dateTime>;
      <http://data.europa.eu/m8g/endTime> "${FORM-PERIODE-END-DATE}"^^<http://www.w3.org/2001/XMLSchema#dateTime>.
  }
}
```
FORM-UUID: The uuid for this form. Make sure that all FORM-UUID share the exact same UUID

!All variables ending with UUID work the same as FORM-UUID

VISIBLE-FORM-TITLE: The title of the form that will be displayed in the app.
 
FORM-TITLE: The titel of the form. Not visible in the frontend. (often the same as VISIBLE-FORM-TITLE)

INFO-URL: This is a URL pointing to a site with more information about this specific subsidy.

FORM-STEP-NAME: The name of the step in your form. This will be visible to the user. (e.g. `proposal`)

FORM-SERIES-NAME: A subsidie can have multiple series. (e.g. `Oproep 1`)

FORM-SERIES-DATE-DESCRIPTION: By convention this is a human readable form of the start-date & end-date of the series (e.g. `01/07/2022 — 30/06/2023`)

FORM-FILE-LOCATION: The path to the form.ttl for this form (e.g. `config://forms/ukraine/proposal/versions/20220509100012/form.ttl`)

FORM-FLOW-START-DATE: ISO start date for this form. Users will be able to see the form from this date on. (e.g. `2022-03-14T03:00:00Z`)

FORM-FLOW-END-DATE: ISO end date for this form

FORM-PERIODE-START-DATE: ISO start date for this form step. If this date starts later then FORM-FLOW-START-DATE, then users will be able to see and open the form, but not submit the form step until the FORM-PERIODE-START-DATE.

FORM-PERIODE-END-DATE: ISO end date of the step. Users wont be able to submit the step after this date.

Filled in migration for out practice form:

```

PREFIX mobiliteit: <https://data.vlaanderen.be/ns/mobiliteit#>
PREFIX lblodSubsidie: <http://lblod.data.gift/vocabularies/subsidie/>
PREFIX dct: <http://purl.org/dc/terms/>
PREFIX subsidie: <http://data.vlaanderen.be/ns/subsidie#>
PREFIX gleif: <https://www.gleif.org/ontology/Base/>
PREFIX mu: <http://mu.semte.ch/vocabularies/core/>
PREFIX cpsv: <http://purl.org/vocab/cpsv#>
PREFIX common: <http://www.w3.org/2007/uwa/context/common.owl#>
PREFIX xkos: <http://rdf-vocabulary.ddialliance.org/xkos#>
PREFIX qb: <http://purl.org/linked-data/cube#>

INSERT DATA {
  GRAPH <http://mu.semte.ch/graphs/public>{
    <http://lblod.data.info/id/subsidy-measure-offers/${FORM-UUID}>
      a <http://data.vlaanderen.be/ns/subsidie#SubsidiemaatregelAanbod>;
      mu:uuid "${FORM-UUID}";
      dct:title """${FORM-TITLE}""";
      skos:prefLabel """${VISIBLE-FORM-TITLE}""";
      skos:related ${INFO-URL};
      cpsv:follows <http://data.lblod.info/id/subsidy-procedural-steps/${FORM-STEP-UUID}>;
      lblodSubsidie:heeftReeks <http://lblod.data.info/id/subsidy-measure-offer-series/${FORM-SERIES-UUID}>.

    <http://data.lblod.info/id/subsidy-procedural-steps/${FORM-STEP-UUID}> a subsidie:Subsidieprocedurestap;
      mu:uuid "${FORM-STEP-UUID}";
      dct:description """${FORM-STEP-NAME}""";
      mobiliteit:periode <http://data.lblod.info/id/periodes/${FORM-STEP-PERIODE-UUID}>.

    <http://lblod.data.info/id/subsidy-measure-offer-series/${FORM-SERIES-UUID}> a lblodSubsidie:SubsidiemaatregelAanbodReeks;
      mu:uuid "${FORM-SERIES-UUID}";
      dct:title "${FORM-SERIES-NAME}"@nl;
      dct:description "${FORM-SERIES-DATE-DESCRIPTION}"@nl ;
      common:active <http://lblod.data.info/id/subsidie-application-flows/${FORM-FLOW-UUID}> ;
      mobiliteit:periode <http://data.lblod.info/id/periodes/${FORM-FLOW-PERIODE-UUID}> ;
      lblodSubsidie:heeftSubsidieprocedurestap <http://data.lblod.info/id/subsidy-procedural-steps/${FORM-STEP-UUID}>.

    <http://lblod.data.info/id/subsidie-application-flows/${FORM-FLOW-UUID}> a lblodSubsidie:ApplicationFlow;
      mu:uuid "${FORM-FLOW-UUID}";
      xkos:belongsTo <http://lblod.data.info/id/subsidy-measure-offer-series/${FORM-SERIES-UUID}>;
      xkos:next <http://lblod.data.info/id/subsidie-application-flow-steps/${FORM-APPLICATION-STEP-UUID}>.

    <http://lblod.data.info/id/subsidie-application-flow-steps/${FORM-APPLICATION-STEP-UUID}> a lblodSubsidie:ApplicationStep;
      mu:uuid "${FORM-APPLICATION-STEP-UUID}";
      qb:order 0;
      dct:references <http://data.lblod.info/id/subsidy-procedural-steps/${FORM-STEP-UUID}>;
      dct:isPartOf <http://lblod.data.info/id/subsidie-application-flows/${FORM-FLOW-UUID}>;
      dct:source <${FORM-FILE-LOCATION}>.

    <http://data.lblod.info/id/periodes/${FORM-FLOW-PERIODE-UUID}> a <http://data.europa.eu/m8g/PeriodOfTime>;
      mu:uuid "${FORM-FLOW-PERIODE-UUID}";
      <http://data.europa.eu/m8g/startTime> "${FORM-FLOW-START-DATE}"^^<http://www.w3.org/2001/XMLSchema#dateTime>;
      <http://data.europa.eu/m8g/endTime> "${FORM-FLOW-END-DATE}"^^<http://www.w3.org/2001/XMLSchema#dateTime>.

    <http://data.lblod.info/id/periodes/${FORM-STEP-PERIODE-UUID}> a <http://data.europa.eu/m8g/PeriodOfTime>;
      mu:uuid "${FORM-STEP-PERIODE-UUID}";
      <http://data.europa.eu/m8g/startTime> "${FORM-PERIODE-START-DATE}"^^<http://www.w3.org/2001/XMLSchema#dateTime>;
      <http://data.europa.eu/m8g/endTime> "${FORM-PERIODE-END-DATE}"^^<http://www.w3.org/2001/XMLSchema#dateTime>.
  }
}
```








