## Descrizione Modello

TODO

## Competency Questions

### CQ1 

Intento: Dammi la URL al logo di una certa organizzazione (e.g. <https://w3id.org/ecodigit/organization/ENEA>)

#### Query
```
PREFIX COV: <https://w3id.org/italia/onto/COV/>

SELECT DISTINCT ?urlLogo WHERE {
<https://w3id.org/ecodigit/organization/ENEA> COV:hasLogo ?urlLogo .
}

```

***