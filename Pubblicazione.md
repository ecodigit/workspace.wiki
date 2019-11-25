La classe Pubblicazione racchiude gli oggetti (tipicamente articoli, libri ecc.) pubblicati.
Il modello EcoDigit per le pubblicazioni segue le ontologie di riferimento del dominio come ad esempio [BIBO](http://bibliontology.com/) e la rete di ontologie [SPAR](http://www.sparontologies.net/).
Per la documentazione completa di queste ontologie fare riferimento ai siti web indicati.

In questa pagina verrà fornito un esempio che mostrerà come usare le ontologie indicate per fornire al middleware EcoDigit i dati riguardo una pubblicazione.
Nell'esempio verrano specificati secondo il modello i dati della [seguente pubblicazione](https://link.springer.com/chapter/10.1007/978-3-319-54499-1_1) identificata come Lodi2017Semantic.

E' bene notare che lo stesso oggetto è stato descritto nella pagina [[Oggetto|Oggetto]]. In tale pagina è stata fornita una *vista generale* Lodi2017Semantic. 
In questa pagina verrà mostrato come definire la *vista speciale* su tale oggetto.

**Nota** Il modello definito introduce volutamente ridondanza tra i dati al fine di consentire diverse viste su uno stesso oggetto. 

Al seguente link è possibile trovare l'[esempio completo](https://raw.githubusercontent.com/ecodigit/workspace/master/examples/Article.rdf.xml).


* **URI.** La regola per generare le URI relative alle pubblicazioni è la seguente.

```
https://w3id.org/ecodigit/publication/[Cognome Primo Autore][Anno Pubblicazione][Prima parola titolo]
```
Quindi la URI per Lodi2017Semantic sarà la seguente

```
https://w3id.org/ecodigit/publication/Lodi2017Semantic
```

* **Tipo della risorsa.**  Usare le classi delle ontologie [Bibo](http://purl.org/ontology/bibo/) e  [FABIO](http://purl.org/spar/fabio/).

```
<rdf:Description rdf:about="https://w3id.org/ecodigit/publication/Lodi2017Semantic">
	...
	<rdf:type>
		<rdf:Description rdf:about="http://purl.org/spar/fabio/Chapter">
			<rdfs:label xml:lang="en">Chapter</rdfs:label>
		</rdf:Description>
	</rdf:type>
	<rdf:type>
		<rdf:Description rdf:about="http://purl.org/spar/fabio/BookChapter">
				<rdfs:label xml:lang="en">Book Chapter</rdfs:label>
		</rdf:Description>
	</rdf:type>
	<rdf:type>
		<rdf:Description rdf:about="https://w3id.org/ecodigit/publication/CNR_DL_TYPE_2201">
				<rdfs:label xml:lang="it">Contributo in volume</rdfs:label>
		</rdf:Description>
	</rdf:type>
	...
</rdf:Description>
```

* **Lista ordinata di autori.** Usare la proprietà ``bibo:authorList`` per associare ad una pubblicazione una lista ordinata di autori.

```
<rdf:Description rdf:about="https://w3id.org/ecodigit/publication/Lodi2017Semantic">
	...
	<bibo:authorList>
		<rdf:Seq>
			<rdf:li rdf:resource="https://w3id.org/ecodigit/person/giorgia.lodi" />
			<rdf:li rdf:resource="https://w3id.org/ecodigit/person/luigi.asprino" />
			<rdf:li rdf:resource="https://w3id.org/ecodigit/person/andreagiovanni.nuzzolese" />
			<rdf:li rdf:resource="https://w3id.org/ecodigit/person/valentina.presutti" />
			<rdf:li rdf:resource="https://w3id.org/ecodigit/person/aldo.gangemi" />
			<rdf:li rdf:resource="https://w3id.org/ecodigit/person/diego.reforgiatorecupero" />
			<rdf:li rdf:resource="https://w3id.org/ecodigit/person/chiara.veninata" />
			<rdf:li rdf:resource="https://w3id.org/ecodigit/person/annarita.orsini" />
		</rdf:Seq>
	</bibo:authorList>
	...
</rdf:Description>
```

* **Abstract.** usare la proprietà ``bibo:abstract`` per associare alla pubblicazione il proprio abstract.

 
```
<rdf:Description rdf:about="https://w3id.org/ecodigit/publication/Lodi2017Semantic">
	...
	<bibo:abstract xml:lang="en"><![CDATA[Cultural heritage consists of heterogeneous resources: archaeological artefacts, monuments, sites, landscapes, paintings, photos, books and expressions of human creativity, often enjoyed in different forms: tangible, intangible or digital. Each resource is usually documented, conserved and managed by cultural institutes like museums, libraries or holders of archives. These institutes make available a detailed description of the objects as catalog records. In this context, the Chapter proposes both a classification of cultural heritage data types and a process for cultural heritage valorisation through the wide-spreading Linked Open Data paradigm. The classification and process have been defined in the context of a collaboration between the Semantic Technology Laboratory of the National Research Council (STLab) and the Italian Ministry of Cultural Heritage and Activities and Tourism (MIBACT) that the Chapter describes, although we claim they are sufficiently general to be adopted in every cultural heritage scenario. In particular, the Chapter introduces both a suite of ontology modules named Cultural-ON to model the principal elements identified in the cultural heritage data type classification, and the process we employed for data valorisation purposes. To this end, semantic technologies are exploited; that is, technologies that allow us to conceptualise and describe the meaning of data forming the cultural heritage and including such entities as places, institutions, cultural heritage events, availability, etc.. These entities have special characteristics and are connected with each other in a profound way. The result is a knowledge base consisting of semantic interconnections with also other data available in the Web to be exploited according to different tasks and users preferences. By navigating the semantic relationships between the various objects of the knowledge base, new semantic paths can be revealed and utilised with the aim to develop innovative services and applications. The process is compliant with Linked Open Data and W3C Semantic Web best practices so that to enable a wider promotion of cultural heritage, and of sharing and reuse of cultural heritage data in the Web. The Chapter concludes presenting a number of methodological principles and lessons learnt from the STLab/MIBACT collaboration that are applicable to any cultural heritage context and, in some cases, also to other domains.]]></bibo:abstract>
	...
</rdf:Description>
```

* **Numero di pagine.** usare le proprietà di ``bibo:pageStart`` e ``bibo:pageEnd`` per indicare la pagina iniziale e la pagina finale dell'articolo, mentre usare ``dcterms:extent`` per indicare l'estensione della pubblicazione.

```
<rdf:Description rdf:about="https://w3id.org/ecodigit/publication/Lodi2017Semantic">
	...
	<bibo:pageStart>3</bibo:pageStart>
	<bibo:pageEnd>37</bibo:pageEnd>
	<dcterms:extent>35</dcterms:extent>
	...
</rdf:Description>
```

* **Identificativi di una pubblicazione.** è possibile specificare gli identificativi di una pubblicazione usando l'ontologia [Datacite](http://purl.org/spar/datacite) della rete di ontologie SPAR. Nell'esempio viene mostrato come associare il DOI all'articolo Lodi2017Semantic. Datacite permette di specificare gli identificati secondo gli schemi più comuniarkni, arxivni, bibcodeni, doini,  ean13ni, eissnni, handleni, infourini, isbnni, issnni, istcni, lissnni, local  resource identifier schemeni, lsidni, nihmsidni, ocini, piini, pmcidni, pmidni, purlni, sicini, upcni, urini, urlni, urnniark, arxiv, bibcode, doi, ean13,  eissn, handle, infouri, isbn, issn, istc, lissn, local resource identifier  scheme, lsid, nihmsid, oci, pii, pmcid, pmid, purl, sici, upc, uri, url, urn.  Per quelli non definiti usare il seguente schema di uri ``https://w3id.org/ecodigit/resource/[nome schema]`` e.g. ``https://w3id.org/ecodigit/resource/googlescholar`` specificando il nome del servizio (e.g. Google Scholar) e la URL alla homepage.

```
<rdf:Description rdf:about="https://w3id.org/ecodigit/publication/Lodi2017Semantic">
	...
	<datacite:hasIdentifier>
			<datacite:ResourceIdentifier>
				<literal:hasLiteralValue><![CDATA[10.1007/978-3-319-54499-1_1]]></literal:hasLiteralValue>
				<datacite:usesIdentifierScheme>
					<datacite:ResourceIdentifierScheme rdf:about="http://purl.org/spar/datacite/doi">
						<fabio:hasURL rdf:datatype="http://www.w3.org/2001/XMLSchema#anyURI">http://www.doi.org/</fabio:hasURL>
						<rdfs:label>Digital Object Identier</rdfs:label>
					</datacite:ResourceIdentifierScheme>
				</datacite:usesIdentifierScheme>
			</datacite:ResourceIdentifier>
		</datacite:hasIdentifier>
	...
</rdf:Description>
```

Per il DOI e ISBN specificare l'identificativo usando *anche* l'ontologia BIBO.

		
```
<rdf:Description rdf:about="https://w3id.org/ecodigit/publication/Lodi2017Semantic">
	...
	<bibo:doi><![CDATA[10.1007/978-3-319-54499-1_1]]></bibo:doi>
	<bibo:isbn><![CDATA[978-3-319-54498-4]]></bibo:isbn>
	...
</rdf:Description>
```

* **Parole Chiave.** Usare la datatype property ``prism:keyword`` per associare  delle parole chiave (e.g. Semantic Web e Linked Data) alla pubblicazione.

```
<rdf:Description rdf:about="https://w3id.org/ecodigit/publication/Lodi2017Semantic">
	...
	<prism:keyword xml:lang="en">Semantic Web</prism:keyword>
	<prism:keyword xml:lang="en">Linked Open Data</prism:keyword>
	...
</rdf:Description>
```


* **Editori.** Usare la object property ``bibo:editor`` per associare ad una pubblicazione i suoi editori. 
In questo caso l'esempio farà riferimento al libro [Hai-Jew2017Data](https://link.springer.com/book/10.1007/978-3-319-54499-1). 

```
<rdf:Description rdf:about="https://w3id.org/ecodigit/publication/Hai-Jew2017Data">
	...
	<bibo:editor>
			<foaf:Person rdf:about="https://w3id.org/ecodigit/person/shalin.hai-jew">
				<foaf:name>Shalin Hai-Jew</foaf:name>
			</foaf:Person>
	</bibo:editor>
	...
</rdf:Description>
```

Usare la proprietà ``bibo:editorList`` per definire un ordine tra gli autori.

```
<rdf:Description rdf:about="https://w3id.org/ecodigit/publication/Hai-Jew2017Data">
	...
	<bibo:editorList>
		<rdf:Seq>
			<rdf:li rdf:resource="https://w3id.org/ecodigit/person/shalin.hai-jew" />
		</rdf:Seq>
	</bibo:editorList>
	...
</rdf:Description>
```

* **Publisher.** Usare la proprietà ``dcterms:publisher`` per associare ad una pubblicazione il relativo publisher.

```
<rdf:Description rdf:about="https://w3id.org/ecodigit/publication/Hai-Jew2017Data">
	...
	<org:Organization rdf:about="https://w3id.org/ecodigit/organization/Springer">
		<foaf:name>Springer</foaf:name>
			<org:hasSite>
				<org:Site>
					<CLV:hasAddress>
						<CLV:Address>
							<CLV:fullAddress><![CDATA[Gewerbestrasse 11, 6330 Cham, Svizzera]]></CLV:fullAddress>
						</CLV:Address>
					</CLV:hasAddress>
				</org:Site>
			</org:hasSite>
	</org:Organization>
	...
</rdf:Description>
```

* **Part of.** Usare la proprietà ``dcterms:isPartOf`` per specificare il fatto che una pubblicazione è parte di un'altra pubblicazione (e.g. Lodi2017Semantic è parte di Hai-Jew2017Data).


```
<rdf:Description rdf:about="https://w3id.org/ecodigit/publication/Lodi2017Semantic">
	...
	<dcterms:isPartOf>
		<rdf:Description rdf:about="https://w3id.org/ecodigit/publication/Hai-Jew2017Data">
			...			
		</rdf:Description>
	</dcterms:isPartOf>
	...
</rdf:Description>
```

* **Altri allegati.** Usare l'ontologia schema.org come segue per associare ad una pubblicazione dei file aggiuntivi.

```
<rdf:Description rdf:about="https://w3id.org/ecodigit/publication/Lodi2017Semantic">
	...
</rdf:Description>
<schemaorg:DigitalDocument rdf:about="https://w3id.org/ecodigit/document/Lodi2017Semantic">
	<dc:title>Altro documento PDF associato alla pubblicazione Lodi 2017</dc:title>
	<dc:description>Altro documento PDF associato alla pubblicazione Lodi 2017</dc:description>
	<schemaorg:inLanguage>en</schemaorg:inLanguage>
	<schemaorg:mainEntity rdf:resource="https://w3id.org/ecodigit/publication/Lodi2017Semantic" />
	<schemaorg:url rdf:resource="https://testurl.org" />
</schemaorg:DigitalDocument>
```



