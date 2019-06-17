Questa pagina contiene le indicazioni che permettono la conversione dei dati del sistema CNR-DL al modello di ingresso EcoDigit.

### Namespace

|prefix|value|
|-|-|
|frbr|http://purl.org/vocab/frbr/core#|
|fabio|[http://purl.org/spar/fabio/](https://w3id.org/spar/fabio)|
|ontopia-project|https://w3id.org/italia/onto/Project/|

### Regole generali

1. Ogni entità proveniente dalla CNR-DL apparterrà ad una classe che sarà generata a partire dalla classificazione della CNR-DL. 
L'URI della classe viene costruita come concatenando la stringa `https://w3id.org/ecodigit/publication/CNR_DL_TYPE_` con l'ID del tipo corrispondente nella CNR-DL. Ad esempio, l'URI della classe **Contributo in Volume** (ID: **2201**) sarà `https://w3id.org/ecodigit/publication/CNR_DL_TYPE_2201`

2. Ogni entità avrà come tipo `fabio:Work`

3. Inoltre, se presente una mappatura specifica per il tipo della CNR-DL (vedi tabelle seguenti), asserire che l'oggetto importato appartiene alla corrispondente classe del modello di ingresso EcoDigit. Ad esempio, per Contributo in Volume (ID: **2201**), bisognerà asserire che l'oggetto sarà di tipo `fabio:Chapter`. 


### Tabella di conversione per categorie principali

|Tipo CNR-DL|Classe modello di ingresso EcoDigit|
|-|-|
|Contributo in rivista|fabio:Article||
|Contributo in volume|fabio:Chapter|
|Contributo in atti di convegno|fabio:ProceedingsPaper|
|Libro|fabio:Book|
|Curatela||
|Brevetti e altre tipologie di proprietà industrial||
|Report e working Paper|fabio:Report|
|Documentazione tecnica||
|Metodologie||
|Tesi|fabio:Thesis|
|Altra tipologia||


## Tabella di conversione completa

|ID Tipo CNR-DL|Tipo CNR-DL|Sottotipo CNR-DL|Classe modello di ingresso EcoDigit|
|-|-|-|-|
|2101|Contributo in rivista|Articolo in rivista|fabio:JournalArticle|
|2102|Contributo in rivista|Traduzione in rivista||
|2103|Contributo in rivista|Nota a sentenza||
|2104|Contributo in rivista|Scheda bibliografica||
|2105|Contributo in rivista|Abstract in rivista|fabio:Abstract|
|2106|Contributo in rivista|Recensione in rivista|fabio:Review |
|2107|Contributo in rivista|Editoriale in rivista|fabio:Editorial|
|2201|Contributo in volume|Contributo in volume|fabio:Chapter|
|2202|Contributo in volume|Traduzione in volume||
|2203|Contributo in volume|Prefazione/Introduzione/Postfazione||
|2204|Contributo in volume|Breve introduzione||
|2205|Contributo in volume|Voce in repertorio||
|2206|Contributo in volume|Recensione in volume|fabio:Review|
|2207|Contributo in volume|Rassegna della letteratura scientifica in volume||
|2208|Contributo in volume|Scheda di catalogo||
|2209|Contributo in volume|Indice|fabio:Index|
|2210|Contributo in volume|Commento giuridico||
|2211|Contributo in volume|Rassegna di giurisprudenza sistematizzata||
|2301|Contributo in atti di convegno|Contributo in atti di convegno|fabio:ProceedingsPaper|
|2302|Contributo in atti di convegno|Abstract in atti di convegno|fabio:Abstract and fabio:ProceedingsPaper|
|2303|Contributo in atti di convegno|Poster|fabio:ConferencePoster|
|2304|Contributo in atti di convegno|Presentazione||
|2305|Contributo in atti di convegno|Key note o lezione magistrale||
|2306|Contributo in atti di convegno|Relazioni in qualità di discussant||
|2401|Libro|Monografia o trattato scientifico|fabio:Book|
|2402|Libro|Traduzione di libro||
|2403|Libro|Edizione critica||
|2404|Libro|Commento scientifico|fabio:Comment|
|2405|Libro|Concordanza||
|2406|Libro|Indice|fabio:Index|
|2407|Libro|Pubblicazione di fonti inedite||
|2408|Libro|Manuale/libro di testo||
|2409|Libro|Bibliografia|fabio:Biography|
|2410|Libro|Catalogo||
|2411|Libro|Antologia|fabio:Anthology|
|2501|Curatela|Curatela di monografia/trattato scientifico||
|2502|Curatela|Curatela di atti di convegno (conference proceedings)||
|2503|Curatela|Curatela di numero monografico (di rivista o di collana)||
|2505|Curatela|Curatela di antologia||
|2506|Curatela|Curatela di mostra||
|2507|Curatela|Curatela di traduzione||
|2508|Curatela|Curatela di altro tipo||
|2601|Brevetti e altre tipologie di proprietà industriali|fabio:Patent|
|2602|Brevetti e altre tipologie di proprietà industriali|Marchio||
|2603|Brevetti e altre tipologie di proprietà industriali|Modello di utilità||
|2701|Report e working Paper|Rapporto di progetto (Project report)||
|2702|Report e working Paper|Rapporto di ricerca (Research report)||
|2703|Report e working Paper|Rapporto di commissione||
|2704|Report e working Paper|Rapporto tecnico||
|2705|Report e working Paper|Rapporto statistico||
|2706|Report e working Paper|Annual report||
|2707|Report e working Paper|Memorandum tecnico||
|2708|Report e working Paper|Working paper||
|2801|Documentazione tecnica|Nota tecnica||
|2802|Documentazione tecnica|Procedura||
|2803|Documentazione tecnica|Metodi di analisi||
|2804|Documentazione tecnica|Manuale tecnico/Guida tecnica||
|2805|Documentazione tecnica|Quaderno di laboratorio||
|2806|Documentazione tecnica|Standard||
|2807|Documentazione tecnica|Codici di condotta||
|2808|Documentazione tecnica|Norma tecnica||
|2809|Documentazione tecnica|Traduzione di documento normativo o di standard||
|2810|Documentazione tecnica|Altra documentazione tecnica||
|2901|Metodologie|Linee Guida (Guide lines)|fabio: WhitePaper|
|2902|Metodologie|Questionari||
|2903|Metodologie|Protocolli||
|2904|Metodologie|Toolkit metodologico||
|2905|Metodologie|Altra metodologia||
|3001|Tesi|Tesi|fabio:Thesis|
|3101|Altra tipologia|Composizione||
|3102|Altra tipologia|Progetto|ontopia-project:Project|
|3103|Altra tipologia|Performance||
|3104|Altra tipologia|Banca dati|fabio:Dataset|
|3105|Altra tipologia|Software|fabio:ComputerProgram|
|3106|Altra tipologia|Cartografia||
|3107|Altra tipologia|Prodotto multimediale||
|3108|Altra tipologia|Disegno||
|3109|Altra tipologia|Design||
|3110|Altra tipologia|Mostra||
|3111|Altra tipologia|Esposizione||
|3112|Altra tipologia|Manufatto e relativi progetti||
|3113|Altra tipologia|Prototipo d'arte e relativi progetti||
|3114|Altra tipologia|Dataset|fabio:Dataset|
|3115|Altra tipologia|Sito web|fabio:WebSite|
|3116|Altra tipologia|Materiale didattico||
|3117|Altra tipologia|Contributo in pubblicazione non scientifica||
|3119|Altra tipologia|Pubblicazione ed edizione critica di fonti inedite||
|3120|Altra tipologia|Altro prodotto||