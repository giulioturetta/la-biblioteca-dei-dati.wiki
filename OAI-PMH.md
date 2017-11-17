# OAI-PMH

E' un protocollo sviluppato dalla Open Archive Initiative per consentire l’interoperabilità tra repository.

I record sono organizzati in dataset.

### Interrogare un OAI Data provider

Il Data provider è interrogabile tramite 6 verbi:

- Identify
- ListMetadataFormats
- ListSets
- ListRecords
- GetRecord
- ListRecords (di un dataset)

#### Creiamo le URL per interrogare il Data provider

protocollo_HTTP + baseurl + ? + nome_parametro=valore_parametro&nome_parametro=valore_parametro&... 

###### Protocollo HTTP
**https://** oppure **http://**

###### PHAIDRA baseurl dell'oaiprovider
fc.cab.unipd.it/oaiprovider/

###### Catalogo baseurl dell'oaiprovider
catalogo.unipd.it/oai/oai2.php

###### Parametri della richiesta
Il carattere **?** indica che dei parametri saranno aggiunti alla richiesta e dovranno essere elaborati dal server che li riceve.

E' sempre presente il nome_parametro **verb**.

Possono essere presenti altre coppie **nome_parametro=valore_parametro** separate dal carattere **&** (AND logico).

#### Interroghiamo il Data provider ed analizziamo le risposte
##### Identify

PHAIDRA: https://fc.cab.unipd.it/oaiprovider/?verb=Identify
```xml
<?xml version="1.0" encoding="UTF-8"?>
<OAI-PMH xmlns="http://www.openarchives.org/OAI/2.0/"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://www.openarchives.org/OAI/2.0/
                             http://www.openarchives.org/OAI/2.0/OAI-PMH.xsd">
  <responseDate>2017-11-17T16:03:16Z</responseDate>
  <request verb="Identify">https://fc.cab.unipd.it/oaiprovider/</request>
<Identify>
   <repositoryName>Phaidra UniPD</repositoryName>
   <baseURL>http://fc.cab.unipd.it/oaiprovider/</baseURL>
   <protocolVersion>2.0</protocolVersion>
   <adminEmail>phaidra-tech@cab.unipd.it</adminEmail>
   <earliestDatestamp>2003-01-01T00:00:00Z</earliestDatestamp>
   <deletedRecord>transient</deletedRecord>
   <granularity>YYYY-MM-DDThh:mm:ssZ</granularity>
   <description>
      <oai-identifier xmlns="http://www.openarchives.org/OAI/2.0/oai-identifier" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://www.openarchives.org/OAI/2.0/oai-identifier 
                                           http://www.openarchives.org/OAI/2.0/oai-identifier.xsd">
         <scheme>oai</scheme>
         <repositoryIdentifier>cab.unipd.it</repositoryIdentifier>
         <delimiter>:</delimiter>
         <sampleIdentifier>oai:cab.unipd.it:o:123</sampleIdentifier>
      </oai-identifier>
   </description>
</Identify>
</OAI-PMH>
```

Catalogo: http://catalogo.unipd.it/oai/oai2.php?verb=Identify

```xml
<?xml version="1.0" encoding="utf-8"?>
<OAI-PMH xmlns="http://www.openarchives.org/OAI/2.0/" 
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" 
         xsi:schemaLocation="http://www.openarchives.org/OAI/2.0/ 
         http://www.openarchives.org/OAI/2.0/OAI-PMH.xsd">
 <responseDate>2017-11-17T17:09:01Z</responseDate>
 <request verb="Identify">http://catalogo.unipd.it/oai/oai2.php</request>
 <Identify>
  <repositoryName>University of Padua - Italy</repositoryName>
  <baseURL>http://catalogo.unipd.it/oai/oai2.php</baseURL>
  <protocolVersion>2.0</protocolVersion>
  <adminEmail>marco.naimoli@unipd.it</adminEmail>
  <earliestDatestamp>1900-01-01T00:00:00Z</earliestDatestamp>
  <deletedRecord>transient</deletedRecord>
  <granularity>YYYY-MM-DDThh:mm:ssZ</granularity>
  <compression>gzip</compression>
  <description>
   <oai-identifier xmlns="http://www.openarchives.org/OAI/2.0/oai-identifier"
                   xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
                   xsi:schemaLocation="http://www.openarchives.org/OAI/2.0/oai-identifier
                   http://www.openarchives.org/OAI/2.0/oai-identifier.xsd">
    <scheme>oai</scheme>
    <repositoryIdentifier>unipd.it</repositoryIdentifier>
    <delimiter>:</delimiter>
    <sampleIdentifier>oai:unipd.it:SBP-000000001</sampleIdentifier>
   </oai-identifier>
  </description>
 </Identify>
</OAI-PMH>
```

***

##### ListMetadataFormats

PHAIDRA: https://fc.cab.unipd.it/oaiprovider/?verb=ListMetadataFormats

Catalogo: http://catalogo.unipd.it/oai/oai2.php?verb=ListMetadataFormats

***

##### ListSets

PHAIDRA: https://fc.cab.unipd.it/oaiprovider/?verb=ListSets

```xml
<?xml version="1.0" encoding="UTF-8"?>
<OAI-PMH xmlns="http://www.openarchives.org/OAI/2.0/"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://www.openarchives.org/OAI/2.0/
                             http://www.openarchives.org/OAI/2.0/OAI-PMH.xsd">
  <responseDate>2017-11-17T17:16:13Z</responseDate>
  <request verb="ListSets">http://fc.cab.unipd.it/oaiprovider/</request>
<ListSets>
[...]
<set>
  <setSpec>PSMC</setSpec>
  <setName>Pergamene dall&apos;archivio di S. Maria delle Carceri</setName>
</set>
</ListSets>
</OAI-PMH>
```

Catalogo: http://catalogo.unipd.it/oai/oai2.php?verb=ListSets

***

##### ListRecords

PHAIDRA: http://fc.cab.unipd.it/oaiprovider/?verb=ListRecords&metadataPrefix=oai_dc

CATALOGO: 

***

##### ListRecords (di un dataset)
Dobbiamo fornire il parametro che identifica il dataset di cui si vogliono ottenere i record

- nome_parametro **set**
- valore_parametro **set_spec**

PHAIDRA: http://fc.cab.unipd.it/oaiprovider/?verb=ListRecords&set=PSMC&metadataPrefix=oai_dc

CATALOGO: 

***

##### GetRecord

PHAIDRA: http://fc.cab.unipd.it/oaiprovider/?verb=ListRecords&set=PSMC&metadataPrefix=oai_dc

CATALOGO: 






