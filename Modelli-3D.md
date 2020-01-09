## Descrizione Modello

TODO

## Competency Questions

### CQ1 

Intento: Dammi nome e descrizione in italiano e in inglese (se disponibili) di un certo modello 3D (e.g. identificato dalla URI <https://w3id.org/ecodigit/object/enea/trono_corsini>)

#### Query
```
PREFIX dc: <http://purl.org/dc/elements/1.1/>

SELECT ?title ?descriptionIt ?descriptionEN WHERE {
  <https://w3id.org/ecodigit/object/enea/trono_corsini> dc:title ?title .
  OPTIONAL {
    <https://w3id.org/ecodigit/object/enea/trono_corsini> dc:description ?descriptionIt .
    FILTER (lang(?descriptionIt)="it")
  }
  OPTIONAL {
    <https://w3id.org/ecodigit/object/enea/trono_corsini> dc:description ?descriptionEN .
    FILTER (lang(?descriptionEN)="en")
  }
}
```

***


### CQ2

Intento: Dammi, se disponibili le seguenti informazioni di un certo modello di un certo modello 3D (e.g. identificato dalla URI <https://w3id.org/ecodigit/object/enea/trono_corsini>):
  * Stringa autori
  * Anno di creazione
  * URI del modello

#### Query

```
PREFIX dc: <http://purl.org/dc/elements/1.1/>
PREFIX SM: <https://w3id.org/italia/onto/SM/>

SELECT  ?annoCreazione  ?authorString ?URI WHERE {
  OPTIONAL {
    <https://w3id.org/ecodigit/object/enea/trono_corsini> dc:date ?annoCreazione
  }
  OPTIONAL {
    <https://w3id.org/ecodigit/object/enea/trono_corsini> dc:creator ?authorString
  }
  OPTIONAL {
    <https://w3id.org/ecodigit/object/enea/trono_corsini> SM:URL ?URI 
  }
}
```
***

### CQ3

Intento: Elenca (se disponibili) tutte le organizzazioni che detengono i diritti su un certo modello 3D (e.g. identificato dalla URI <https://w3id.org/ecodigit/object/enea/trono_corsini>).


#### Query

```
PREFIX dcterms: <http://purl.org/dc/terms/>
PREFIX foaf: <http://xmlns.com/foaf/0.1/>

SELECT  ?org  ?name WHERE {
  OPTIONAL {
    <https://w3id.org/ecodigit/object/enea/trono_corsini> dcterms:rightsHolder ?org .
     ?org foaf:name ?name
  }
}
```
***

### CQ4

Intento: Elenca tutte le keyword associate con una certo modello (e.g. identificato dalla URI <https://w3id.org/ecodigit/object/enea/trono_corsini>)

#### Query

```
PREFIX prism: <http://prismstandard.org/namespaces/basic/2.0/>

SELECT  (str(?k) AS ?keyword) WHERE {
  OPTIONAL {
    <https://w3id.org/ecodigit/object/enea/trono_corsini> prism:keyword ?k
  }
}
```
***

### CQ5

Intento: Chiedi se un modello (e.g. <https://w3id.org/ecodigit/object/enea/trono_corsini>)  contiene hotspot o se contiene sotto-modelli.


#### Query 

```
PREFIX ve: <https://w3id.org/ecodigit/ontology/virtualEnvironments/>

SELECT  ?hasSubModels  ?hasHotspots WHERE {
  <https://w3id.org/ecodigit/object/enea/trono_corsini> ve:containsSubModel ?hasSubModels .
  <https://w3id.org/ecodigit/object/enea/trono_corsini> ve:containsHotspot ?hasHotspots .
}
```

***

### CQ6

Intento: Dammi tutti i sottomodelli di un certo modello  (e.g. <https://w3id.org/ecodigit/object/saccone/porta_latina>) con le relative url.

#### Query

```
PREFIX ve: <https://w3id.org/ecodigit/ontology/virtualEnvironments/>

SELECT DISTINCT ?url  WHERE {
  <https://w3id.org/ecodigit/object/saccone/porta_latina> <https://w3id.org/ecodigit/ontology/virtualEnvironments/hasSubModel> ?submodel .
  ?submodel <https://w3id.org/italia/onto/SM/URL> ?url .
}
```

***

### CQ7

Intento: Dammi il nome e la descrizione degli hotpspot di un certo modello (e.g. <https://w3id.org/ecodigit/object/saccone/porta_latina>).

#### Query


```
PREFIX dc: <http://purl.org/dc/elements/1.1/>
PREFIX l0: <https://w3id.org/italia/onto/l0/>
SELECT DISTINCT ?titolo ?descrizione WHERE {
 <https://w3id.org/ecodigit/object/saccone/porta_latina> <https://w3id.org/ecodigit/ontology/virtualEnvironments/hasHotspot> ?hotspot .
 ?hotspot dc:relation ?object .
  OPTIONAL {?object dc:title ?titolo .}
  OPTIONAL {?object l0:description ?descrizione .}
}
``` 

***

### CQ8

Intento: Dammi unità di misura di una visualizzazione associata ad un modello 3D (e.g. <https://w3id.org/ecodigit/object/saccone/porta_latina>).

#### Query


```
PREFIX ve: <https://w3id.org/ecodigit/ontology/virtualEnvironments/>
PREFIX MU: <https://w3id.org/italia/onto/MU/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
SELECT DISTINCT ?unitaDiMisura WHERE {
 <https://w3id.org/ecodigit/object/saccone/porta_latina> ve:hasVisualization ?visualization .
 ?visualization ve:hasScale ?scale .
 ?scale MU:hasMeasurementUnit ?mu .
 ?mu rdfs:label ?unitaDiMisura
}
```

***

### CQ9

Intento: Verifica che la visualizzazione associata ad un certo modello 3D (e.g. <https://w3id.org/ecodigit/object/saccone/porta_latina>) sia orientata rispetto all'asse Z.

#### Query



```
PREFIX ve: <https://w3id.org/ecodigit/ontology/virtualEnvironments/>
SELECT DISTINCT ?orientamentoSuAsseZ WHERE {
 <https://w3id.org/ecodigit/object/saccone/porta_latina> ve:hasVisualization ?visualization .
 ?visualization ve:isOrientedAlongZAxis ?orientamentoSuAsseZ
}
```