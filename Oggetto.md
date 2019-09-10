La classe Oggetto racchiude un qualsiasi oggetto fisico o astratto.
Il modello EcoDigit per gli oggetti permette di definire viste differenti sullo stesso ogggetto.
In questo modo per ogni oggetto sarà disponibile: una *vista generale*, comune a tutte le tipologie di oggetti, che permetterà di specificare gli attributi più comuni associati ad un oggetto (e.g. *titolo*, *autore*, *data di creazione* ecc.), una *vista speciale*, che varia a seconda della tipologia di oggetto descritto, che permette di specificare gli attributi peculiari dell'oggetto (e.g. *DOI* per le pubblicazioni o *georeferenziazione* per un'area archeologica).
Nel caso in cui per la tipologia di oggetto descritto esiste una *vista speciale*, i dati definiti secondo la vista speciale si aggiungono (non sostituiscono) i dati della vista generale.

## Vista Generale di un Oggetto

In questa pagina verrà fornito un esempio di *vista generale*, mentre per le viste speciali si rimanda alle seguenti pagine: [[Pubblicazione|Pubblicazione]]. 

Nell'esempio verrano specificati secondo il modello i dati della [seguente pubblicazione](https://link.springer.com/chapter/10.1007/978-3-319-54499-1_1) identificata come Lodi2017Semantic.


### URI

La regola per generare la generare la URI dell'oggetto è la seguente

```
https://w3id.org/ecodigit/object/[Identificativo univoco dell'oggetto]
```

Per le pubblicazioni può essere alternativamente usata questa regola

```
https://w3id.org/ecodigit/publication/[Cognome Primo Autore][Anno Pubblicazione][Prima parola titolo]
```
Quindi la URI per Lodi2017Semantic sarà la seguente

```
https://w3id.org/ecodigit/publication/Lodi2017Semantic
```

### Tipo

Tutti gli oggetti devono essere specificati come risorse appartenti alla classe ``DUL:Object``.

```
<rdf:Description rdf:about="https://w3id.org/ecodigit/publication/Lodi2017Semantic">
	<rdf:type>
		<rdf:Description rdf:about="http://www.ontologydesignpatterns.org/ont/dul/DUL.owl#Object">
			<rdfs:label xml:lang="it">Oggetto</rdfs:label>
		</rdf:Description>
	</rdf:type>
	...
</rdf:Description>
```

Opzionalmente agli oggetti potrà essere dato un tipo secondo la classificazione definita nel progetto EcoDigit, come segue.

```
<rdf:Description rdf:about="https://w3id.org/ecodigit/publication/Lodi2017Semantic">
	<rdf:type>
		<rdf:Description rdf:about="https://w3id.org/ecodigit/resource/Articolo">
			<rdfs:label xml:lang="it">Articolo</rdfs:label>
		</rdf:Description>
	</rdf:type>
	...
</rdf:Description>
```
La classificazione degli oggetti definita nel progetto EcoDigit prevede le seguenti classi: Articolo, Scheda informativa, Grafici, Immagini, Video, Cartografia e mappe tematiche, Esercitazioni, Ricostruzioni 3d di ambienti virtuali, Piani strategici, Fonti, Modelli, Scenari, App, Visori, Metadati, SHAPE File, Cartografia storica, Blogs, Infographic, News /Eventi, Mappatura ex ante e ex post, Mappatura modelli gestione, Risultati economico-finanziari, Governance, Quadri programmatici, Modelli formativi.

### Attributi di un oggetto

Per specificare gli attributi di un oggetto si è scelto di usare il vocabolario [Dublin Core](http://dublincore.org/specifications/dublin-core/dcmi-terms/). 

Tutti gli attributi, a meno del titolo e della descrizione, sono opzionali e potrebbero non applicarsi per delle particolari entità (e.g. entità senza identificativo univoco).

Gli attributi base per un oggetto sono il titolo, l'dentificativo, la descrizione dell'oggetto, i creatori dell'oggetto (elencati con una stringa), la lingua dell'oggetto, la data di creazione.  

```
<rdf:Description rdf:about="https://w3id.org/ecodigit/publication/Lodi2017Semantic">
	...
	<dc:title><![CDATA[Semantic Web for Cultural Heritage Valorisation]]></dc:title>
	<dc:identifier><![CDATA[10.1007/978-3-319-54499-1_1]]></dc:identifier>
	<dc:description xml:lang="en"><![CDATA[Cultural heritage consists of heterogeneous resources: archaeological artefacts, monuments, sites, landscapes, paintings, photos, books and expressions of human creativity, often enjoyed in different forms: tangible, intangible or digital. Each resource is usually documented, conserved and managed by cultural institutes like museums, libraries or holders of archives. These institutes make available a detailed description of the objects as catalog records. In this context, the Chapter proposes both a classification of cultural heritage data types and a process for cultural heritage valorisation through the wide-spreading Linked Open Data paradigm. The classification and process have been defined in the context of a collaboration between the Semantic Technology Laboratory of the National Research Council (STLab) and the Italian Ministry of Cultural Heritage and Activities and Tourism (MIBACT) that the Chapter describes, although we claim they are sufficiently general to be adopted in every cultural heritage scenario. In particular, the Chapter introduces both a suite of ontology modules named Cultural-ON to model the principal elements identified in the cultural heritage data type classification, and the process we employed for data valorisation purposes. To this end, semantic technologies are exploited; that is, technologies that allow us to conceptualise and describe the meaning of data forming the cultural heritage and including such entities as places, institutions, cultural heritage events, availability, etc.. These entities have special characteristics and are connected with each other in a profound way. The result is a knowledge base consisting of semantic interconnections with also other data available in the Web to be exploited according to different tasks and users preferences. By navigating the semantic relationships between the various objects of the knowledge base, new semantic paths can be revealed and utilised with the aim to develop innovative services and applications. The process is compliant with Linked Open Data and W3C Semantic Web best practices so that to enable a wider promotion of cultural heritage, and of sharing and reuse of cultural heritage data in the Web. The Chapter concludes presenting a number of methodological principles and lessons learnt from the STLab/MIBACT collaboration that are applicable to any cultural heritage context and, in some cases, also to other domains.]]></dc:description>
	<dc:creator><![CDATA[Lodi, Giorgia and Asprino, Luigi and Nuzzolese, Andrea Giovanni and Presutti, Valentina and Gangemi, Aldo and Recupero, Diego Reforgiato and Veninata, Chiara and Orsini, Annarita]]></dc:creator>
	<dc:language>en</dc:language>
	<dc:date>2017</dc:date>
	...
</rdf:Description>
```

Altri attributi possono essere specificati come segue.

1. **Coverage.** La proprietà *coverage* associato ad un oggetto viene usato per associare all'oggetto un entità spaziale a cui l'oggetto si riferisce. Ad esempio, l'articolo Lodi2017Semantic si riferisce al territorio italiano. Un oggetto può essere associato anche a più entità spaziali.

```
<rdf:Description rdf:about="https://w3id.org/ecodigit/publication/Lodi2017Semantic">
	...
	<dc:coverage>
		<rdf:Description rdf:about="http://sws.geonames.org/3175395/">
			<rdfs:label xml:lang="it">Italia</rdfs:label>
		</rdf:Description>
	</dc:coverage>
	...
</rdf:Description>
```
2. **Subject.** La proprietà *subject* permette di specificare l'argomento dell'oggetto. Per rappresentare il subject si prega di usare risorse (invece che stringhe) provenienti da una fonte nota (e.g. vocabolario controllato o dataset ben conosciuto come DBpedia). Nell'esempio, la pubblicazione Lodi2017Semantic viene associata alle entità di DBpedia che definiscono i concetti di "Patrimonio Culturale" e "Linked Data". 

```
<rdf:Description rdf:about="https://w3id.org/ecodigit/publication/Lodi2017Semantic">
	...
	<dcterms:subject>
		<rdf:Description rdf:about="http://dbpedia.org/resource/Cultural_heritage">
			<rdfs:label xml:lang="en">Cultural Heritage</rdfs:label>
			<rdfs:label xml:lang="it">Patrimonio Culturale</rdfs:label>
		</rdf:Description>
	</dcterms:subject>
	<dcterms:subject>
		<rdf:Description rdf:about="http://dbpedia.org/resource/Linked_Data">
			<rdfs:label xml:lang="en">Linked Data</rdfs:label>
			<rdfs:label xml:lang="it">Linked Data</rdfs:label>
		</rdf:Description>
	</dcterms:subject>
	...
</rdf:Description>
```

La object property *subject* permette anche di classificare l'oggetto secondo gli [[schemi di classificazione del prototipo|ClassificazioniEcodigit]] EcoDigit.


```
<rdf:Description rdf:about="https://w3id.org/ecodigit/publication/Lodi2017Semantic">
	...
	<dcterms:subject>
		<skos:Concept rdf:about="https://w3id.org/ecodigit/classification/Area10">
			<rdfs:label xml:lang="it">SCIENZE DELL'ANTICHITÀ, FILOLOGICO-LETTERARIE E STORICO-ARTISTICHE</rdfs:label>
			<skos:inScheme rdf:resource="https://w3id.org/ecodigit/classification/Area" />
		</skos:Concept>
	</dcterms:subject>
	...
</rdf:Description>
```


3. **Rights holder.** La proprietà *rights holder* permette di specificare la persona o l'organizzazione (in generale un agente) che detiene i diritti sull'oggetto. Nell'esempio la pubblicazione Lodi2017Semantic viene associata al l'organizzazione Springer che ne detiene i diritti.

```
<rdf:Description rdf:about="https://w3id.org/ecodigit/publication/Lodi2017Semantic">
	...
	<dcterms:rightsHolder>
		<org:Organization rdf:about="https://w3id.org/ecodigit/organization/Springer">
			<foaf:name>Springer</foaf:name>
		</org:Organization>
	</dcterms:rightsHolder>
	...
</rdf:Description>
```

4. **Relation.** La proprietà *relation* permette di specificare altri oggetti con cui l'oggetto descritto ha un qualche tipo di relazione. Nell'esempio la pubblicazione Lodi2017Semantic viene associata alla pubblicazione Carriero2019.

 
 ```
<rdf:Description rdf:about="https://w3id.org/ecodigit/publication/Lodi2017Semantic">
	...
	<dc:relation>
		<rdf:Description rdf:about="https://w3id.org/ecodigit/publication/Carriero2019">
			<dc:title><![CDATA[ArCo: the Italian Cultural Heritage Knowledge Graph]]></dc:title>
		</rdf:Description>
	</dc:relation>
	...
</rdf:Description>
```

5. **URL.** La proprietà *URL* permette di specificare l'oggetto descritto (e.g. nel caso di modello 3D la URL specifica l'indirizzo da cui è scaricabile l'oggetto stesso), una risorsa scaricabile associata all'oggetto descritto (e.g. nel caso in cui l'oggetto descriva un'area archeologica la URL potrebbe puntare ad una foto dell'area)  o  una realizzazione di esso (e.g. nel caso di un articolo potrebbe puntare al PDF che è la realizzazione dell'articolo). Nell'esempio la pubblicazione Lodi2017Semantic viene associata alla URL che punta al PDF che ne è una usa realizzazione. 


```
<rdf:Description rdf:about="https://w3id.org/ecodigit/publication/Lodi2017Semantic">
	...
	<SM:URL rdf:datatype="http://www.w3.org/2001/XMLSchema#anyURI">https://link.springer.com/content/pdf/10.1007%2F978-3-319-54499-1_1.pdf</SM:URL>
	...
</rdf:Description>
```

6. **Localizzazione.** Le indicazioni riguardo alla localizzazione di un oggetto rispetto ad un sistema di riferimento sono riportate nella pagina [[Localizzazione|Localizzazione]].


7. **Creator.** Nel caso in cui l'opera descritta nell'oggetto sia frutto di un lavoro creativo di un certo *creator* è possibile utilizzare la proprietà ``frbr:creator`` per associare l'oggetto con il la risorsa che identifica un suo creator. Nell'esempio la pubblicazione Lodi2017Semantic viene associata con le risorse che identificano gli autori dell'articolo. Un creator è sempre un agente (e.g. Persona o Organizzazione).

```
<rdf:Description rdf:about="https://w3id.org/ecodigit/publication/Lodi2017Semantic">
	...
	<frbr:creator>
			<foaf:Person rdf:about="https://w3id.org/ecodigit/person/giorgia.lodi">
				<foaf:name>Giorgia Lodi</foaf:name>
			</foaf:Person>
		</frbr:creator>
		<frbr:creator>
			<foaf:Person rdf:about="https://w3id.org/ecodigit/person/luigi.asprino">
				<foaf:name>Luigi Asprino</foaf:name>
			</foaf:Person>
		</frbr:creator>
		<frbr:creator>
			<foaf:Person
				rdf:about="https://w3id.org/ecodigit/person/andreagiovanni.nuzzolese">
				<foaf:name>Andrea Giovanni Nuzzolese</foaf:name>
			</foaf:Person>
		</frbr:creator>
		<frbr:creator>
			<foaf:Person rdf:about="https://w3id.org/ecodigit/person/valentina.presutti">
				<foaf:name>Valentina Presutti</foaf:name>
			</foaf:Person>
		</frbr:creator>
		<frbr:creator>
			<foaf:Person rdf:about="https://w3id.org/ecodigit/person/aldo.gangemi">
				<foaf:name>Aldo Gangemi</foaf:name>
			</foaf:Person>
		</frbr:creator>
		<frbr:creator>
			<foaf:Person rdf:about="https://w3id.org/ecodigit/person/diego.reforgiatorecupero">
				<foaf:name>Diego Reforgiato Recupero</foaf:name>
			</foaf:Person>
		</frbr:creator>
		<frbr:creator>
			<foaf:Person rdf:about="https://w3id.org/ecodigit/person/chiara.veninata">
				<foaf:name>Chiara Veninata</foaf:name>
			</foaf:Person>
		</frbr:creator>
		<frbr:creator>
			<foaf:Person rdf:about="https://w3id.org/ecodigit/person/annarita.orsini">
				<foaf:name>Annarita Orsini</foaf:name>
			</foaf:Person>
		</frbr:creator>
	...
</rdf:Description>
```

8. **Contributor.** Un contributor è un agente (e.g. una persona o una organizzazione) che ha contribuito alla creazione dell'oggetto descritto.

```
<rdf:Description rdf:about="https://w3id.org/ecodigit/publication/Lodi2017Semantic">
	...
	<dc:contributor>
		<org:Organization rdf:about="https://w3id.org/ecodigit/organization/stlab">
			<foaf:name>Semantic Technology Laboratory</foaf:name>
		</org:Organization>
	</dc:contributor>
	...
</rdf:Description>
```

9. **Immagine.** E' possibile associare ad un oggetto una URL ad una immagine digitale che ne fornisce una anteprima.

```
<rdf:Description rdf:about="https://w3id.org/ecodigit/publication/Lodi2017Semantic">
	...
	<SM:hasImage>
		<SM:Image>
			<SM:URL rdf:datatype="http://www.w3.org/2001/XMLSchema#anyURI">http://example.org/img.png</SM:URL>
		</SM:Image>
	</SM:hasImage>
	...
</rdf:Description>
```


