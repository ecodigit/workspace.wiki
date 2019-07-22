# Provenance

Con il termine Provenance si intendono tutte quelle informazioni associate ad una certa entità che descrivono come quella entità è stata generata. 
Queste informazioni sono associate a qualsiasi tipo di entità (sia essa di tipo Persona, Organizzazione, Progetto ecc.).
Per descrivere le informazioni di provenance associate ad una certa entità è stata adottata l'ontologia [PROV-O](http://www.w3.org/ns/prov#).

Il prefisso ``prov`` è associato al valore ``http://www.w3.org/ns/prov#``.

Come esempio verrà descritto come associare le informazioni di provenance ad una entità ``https://example.org/resource``.

Innanzitutto bisogna dichiarare ``https://example.org/resource`` come appartenente alla classe ``prov:Entity``.


```
<prov:Entity rdf:about="https://example.org/resource">
	....
</prov:Entity>
```

Associare all'enttità generata un'attività tramite la object property  ``prov:wasGeneratedBy``.

```
<prov:Entity rdf:about="https://example.org/resource">
	<prov:wasGeneratedBy>
		<prov:Activity>
			...
		</prov:Activity>
	</prov:wasGeneratedBy>
</prov:Entity> 
```
Associare all'attività:
1. Una descrizione tramite ``rdfs:comment`` in cui viene descritta in maniera generica l'attività che ha portato alla creazione del dato (e.g. "Attività di inserimento manuale compiuta da Mario Rossi").
```
<prov:Entity rdf:about="https://example.org/resource">
	<prov:wasGeneratedBy>
		<prov:Activity>
			<rdfs:comment><![CDATA[Attività di inserimento manuale]]></rdfs:comment>
				...			
		</prov:Activity>
	</prov:wasGeneratedBy>
</prov:Entity>
```

2. L'agente che ha compiuto l'attività tramite la object property ``prov:wasAssociatedWith``. L'agente può essere descritto come ``foaf:Agent``.
```
<prov:Entity rdf:about="https://example.org/resource">
		<prov:wasGeneratedBy>
			<prov:Activity>
				<rdfs:comment><![CDATA[Attività di inserimento, unione e triplificazione delle informazioni riguardanti le pubblicazioni.]]></rdfs:comment>
				<prov:wasAssociatedWith>
					<rdf:Description
						rdf:about="https://w3id.org/italia/data/organization/support-unit/cnr-Z6HZEH/stlab">
						<foaf:name><![CDATA[Istituto di Scienze e Tecnologie della Cognizione del CNR - Semantic Technology Lab (STLab)]]></foaf:name>
					</rdf:Description>
				</prov:wasAssociatedWith>
				<prov:used
					rdf:resource="https://doi.org/10.1007/978-3-319-54499-1_1" />
				<prov:startedAtTime
					rdf:datatype="http://www.w3.org/2001/XMLSchema#dateTime">2019-05-01T03:40:00Z</prov:startedAtTime>
				<prov:endedAtTime
					rdf:datatype="http://www.w3.org/2001/XMLSchema#dateTime">2019-05-01T03:40:00Z</prov:endedAtTime>
			</prov:Activity>
		</prov:wasGeneratedBy>
	</prov:Entity>
```

3. Le  




```
<prov:Entity rdf:about="https://example.org/resource">
		<prov:wasGeneratedBy>
			<prov:Activity>
				<rdfs:comment><![CDATA[Attività di inserimento, unione e triplificazione delle informazioni riguardanti le pubblicazioni.]]></rdfs:comment>
				<prov:wasAssociatedWith>
					<rdf:Description
						rdf:about="https://w3id.org/italia/data/organization/support-unit/cnr-Z6HZEH/stlab">
						<foaf:name><![CDATA[Istituto di Scienze e Tecnologie della Cognizione del CNR - Semantic Technology Lab (STLab)]]></foaf:name>
					</rdf:Description>
				</prov:wasAssociatedWith>
				<prov:used
					rdf:resource="https://doi.org/10.1007/978-3-319-54499-1_1" />
				<prov:startedAtTime
					rdf:datatype="http://www.w3.org/2001/XMLSchema#dateTime">2019-05-01T03:40:00Z</prov:startedAtTime>
				<prov:endedAtTime
					rdf:datatype="http://www.w3.org/2001/XMLSchema#dateTime">2019-05-01T03:40:00Z</prov:endedAtTime>
			</prov:Activity>
		</prov:wasGeneratedBy>
	</prov:Entity>
```