# 2. OAI-PMH

**Obiettivi**
- Imparare come interrogare un OAI Data provider
- Costruire le URL delle richieste
- Analizzare le risposte restituite

***

**Sommario**
- [Il protocollo OAI-PMH](#il-protocollo-oai-pmh)
- [Interrogare un OAI Data provider](#interrogare-un-oai-data-provider)
- [Comporre le URL per interrogare un OAI Data provider](#comporre-le-url-per-interrogare-il-data-provider)
- [Effettuare le richieste all'OAI Data provider](#effettuare-le-richieste-alloai-data-provider)
  - [Identify](#1-identify)
  - [ListMetadataFormats](#2-listmetadataformats)
  - [ListIdentifiers](#3-listidentifiers)
  - [ListSets](#4-listsets)
  - [ListRecords](#5-listrecords)
  - [ListRecords (di un Set)](#listrecords-di-un-set)
  - [GetRecord](#6-getrecord)
***

## Il protocollo OAI-PMH

È un protocollo sviluppato dalla [Open Archive Initiative](https://www.openarchives.org/pmh/) per consentire l’interoperabilità tra repository.

Il **Data provider** espone i dati strutturati secondo il protocollo OAI-PMH.

Il **Service provider** raccoglie i dati (_harvesting_) interrogando tramite il protocollo OAI-PMH il Data provider.

I record possono essere organizzati in Set per permettere un _harvesting_ selettivo.

## Interrogare un OAI Data provider

Il Data provider è interrogabile mediante 6 verbi:

1. Identify
2. ListMetadataFormats
3. ListIdentifiers
4. ListSets
5. ListRecords (tutti i record o di uno specifico Set)
6. GetRecord

## Comporre le URL per interrogare un OAI Data provider

`protocollo_HTTP` + `baseurl` + `?` + `nome_parametro=valore_parametro` + `&` + `nome_parametro=valore_parametro` + `&` + ...

###### Protocollo HTTP
`https://` oppure `http://`

###### PHAIDRA baseurl dell'oaiprovider
`fc.cab.unipd.it/oaiprovider/`

###### Catalogo baseurl dell'oaiprovider
`catalogo.unipd.it/oai/oai2.php`

###### Parametri della richiesta
Il carattere `?` indica che le coppie `nome_parametro=valore_parametro` saranno aggiunte alla richiesta e dovranno essere elaborate dal server che le riceve.

È sempre presente la coppia `verb=valore_parametro`.

Possono essere presenti altre coppie `nome_parametro=valore_parametro` separate dal carattere `&` (AND logico).

I parametri dipendono dal verbo con cui si interroga l'OAI provider e possono essere opzionali.

## Effettuare le richieste all'OAI Data provider

_Per ognuno dei seguenti punti copiare e incollare le URL in una nuova scheda del browser web._

### 1. Identify

Restituisce le informazioni del modulo OAI-PMH del Data provider.

| nome_parametro | valore_parametro |
|:----------------:|:------------------:|
| verb           | Identify     |

###### PHAIDRA
`https://fc.cab.unipd.it/oaiprovider/?verb=Identify`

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

###### Catalogo
`http://catalogo.unipd.it/oai/oai2.php?verb=Identify`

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

### 2. ListMetadataFormats

Restituisce gli schemi di metadati con i quali il Data provider espone i record.

| nome_parametro | valore_parametro       |
|:----------------:|:------------------------:|
| verb           | listMetadataFormats    |

###### PHAIDRA
`https://fc.cab.unipd.it/oaiprovider/?verb=ListMetadataFormats`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<OAI-PMH xmlns="http://www.openarchives.org/OAI/2.0/"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://www.openarchives.org/OAI/2.0/
                             http://www.openarchives.org/OAI/2.0/OAI-PMH.xsd">
  <responseDate>2017-11-20T11:21:14Z</responseDate>
  <request verb="ListMetadataFormats">https://fc.cab.unipd.it/oaiprovider/</request>
<ListMetadataFormats>
  <metadataFormat>
    <metadataPrefix>oai_dc</metadataPrefix>
    <schema>http://www.openarchives.org/OAI/2.0/oai_dc.xsd</schema>
    <metadataNamespace>http://www.openarchives.org/OAI/2.0/oai_dc/</metadataNamespace>
  </metadataFormat>
</ListMetadataFormats>
</OAI-PMH>
```

###### Catalogo
`http://catalogo.unipd.it/oai/oai2.php?verb=ListMetadataFormats`

```xml
<?xml version="1.0" encoding="utf-8"?>
<OAI-PMH xmlns="http://www.openarchives.org/OAI/2.0/" 
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" 
         xsi:schemaLocation="http://www.openarchives.org/OAI/2.0/ 
         http://www.openarchives.org/OAI/2.0/OAI-PMH.xsd">
 <responseDate>2017-11-20T11:22:22Z</responseDate>
 <request verb="ListMetadataFormats">http://catalogo.unipd.it/oai/oai2.php</request>
 <ListMetadataFormats>
  <metadataFormat>
   <metadataPrefix>oai_dc</metadataPrefix>
   <schema>http://www.openarchives.org/OAI/2.0/oai_dc.xsd</schema>
   <metadataNamespace>http://www.openarchives.org/OAI/2.0/oai_dc/</metadataNamespace>
  </metadataFormat>
  <metadataFormat>
   <metadataPrefix>puv_dc</metadataPrefix>
   <schema>http://catalogo.unipd.it/oai-schemas/puv_dc/20101018/puv_dc.xsd</schema>
   <metadataNamespace>http://catalogo.unipd.it/oai-schemas/puv_dc/</metadataNamespace>
  </metadataFormat>
 </ListMetadataFormats>
</OAI-PMH>
```

***

### 3. ListIdentifiers

Restituisce gli identificatori di tutti i record esposti dal Data provider.

| nome_parametro | valore_parametro |
|:----------------:|:------------------:|
| verb           | listIdentifiers  |
| metadataPrefix | oai_dc           |

###### PHAIDRA
`http://fc.cab.unipd.it/oaiprovider/?verb=ListIdentifiers&metadataPrefix=oai_dc`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<OAI-PMH xmlns="http://www.openarchives.org/OAI/2.0/"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://www.openarchives.org/OAI/2.0/
                             http://www.openarchives.org/OAI/2.0/OAI-PMH.xsd">
  <responseDate>2017-11-20T11:33:32Z</responseDate>
  <request verb="ListIdentifiers" metadataPrefix="oai_dc">http://fc.cab.unipd.it/oaiprovider/</request>
<ListIdentifiers>
<header>
    <identifier>info:fedora/oai:cab.unipd.it:o:100074</identifier>
    <datestamp>2016-07-04T08:17:53Z</datestamp>
  </header>
<header>
    <identifier>info:fedora/oai:cab.unipd.it:o:100075</identifier>
    <datestamp>2016-07-04T08:17:53Z</datestamp>
  </header>
<header>
    <identifier>info:fedora/oai:cab.unipd.it:o:100076</identifier>
    <datestamp>2016-07-04T08:17:53Z</datestamp>
  </header>
<header>
[...]
<header>
    <identifier>info:fedora/oai:cab.unipd.it:o:100189</identifier>
    <datestamp>2016-07-04T08:17:58Z</datestamp>
  </header>
<header>
    <identifier>info:fedora/oai:cab.unipd.it:o:10018</identifier>
    <datestamp>2017-03-04T15:04:24Z</datestamp>
  </header>
<header>
    <identifier>info:fedora/oai:cab.unipd.it:o:100190</identifier>
    <datestamp>2016-07-04T08:17:58Z</datestamp>
  </header>
<resumptionToken cursor="0">X1332612804/1</resumptionToken>
</ListIdentifiers>
</OAI-PMH>
```

Si noti l'elemento individuato dal tag `resumptionToken`:
```xml
<resumptionToken cursor="0">X1332612804/1</resumptionToken>
```
Se `resumptionToken` è presente significa che il risultato dell'interrogazione è stato paginato ed è stata creata  una sessione.

Il valore di tale elemento è un token che permette di visualizzare la pagina dei risultati successiva entro la durata della sessione configurata dal Service provider.

E' possibile scorrere le pagine dei risultati effettuando una nuova interrogazione rimuovendo il parametro `metadataPrefix` e aggiungendo il parametro `resumptionToken`.

| nome_parametro | valore_parametro       |
|:----------------:|:------------------------:|
| verb           | listIdentifiers        |
| resumptionToken| valore_token           |

`http://fc.cab.unipd.it/oaiprovider/?verb=ListIdentifiers&resumptionToken=X1332612804%2F1`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<OAI-PMH xmlns="http://www.openarchives.org/OAI/2.0/"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://www.openarchives.org/OAI/2.0/
                             http://www.openarchives.org/OAI/2.0/OAI-PMH.xsd">
  <responseDate>2017-11-20T12:02:14Z</responseDate>
  <request verb="ListIdentifiers" resumptionToken="X1332612804/2">http://fc.cab.unipd.it/oaiprovider/</request>
<ListIdentifiers>
<header>
    <identifier>info:fedora/oai:cab.unipd.it:o:100443</identifier>
    <datestamp>2016-07-04T08:18:04Z</datestamp>
  </header>
<header>
    <identifier>info:fedora/oai:cab.unipd.it:o:100444</identifier>
    <datestamp>2016-07-04T08:18:04Z</datestamp>
  </header>
<header>
    <identifier>info:fedora/oai:cab.unipd.it:o:100445</identifier>
    <datestamp>2016-07-04T08:18:04Z</datestamp>
  </header>
<header>
[...]
<header>
    <identifier>info:fedora/oai:cab.unipd.it:o:100798</identifier>
    <datestamp>2016-07-04T08:18:17Z</datestamp>
  </header>
<header>
    <identifier>info:fedora/oai:cab.unipd.it:o:100799</identifier>
    <datestamp>2016-07-04T08:18:17Z</datestamp>
  </header>
<header>
    <identifier>info:fedora/oai:cab.unipd.it:o:10079</identifier>
    <datestamp>2017-03-04T15:12:48Z</datestamp>
  </header>
<resumptionToken cursor="500">X1332612804/3</resumptionToken>
</ListIdentifiers>
</OAI-PMH>
```

***

### 4. ListSets

Restituisce tutti i dataset in cui sono raggruppati i record esposti dal Data provider.

| nome_parametro | valore_parametro       |
|:----------------:|:------------------------:|
| verb           | listSets               |

###### PHAIDRA
`https://fc.cab.unipd.it/oaiprovider/?verb=ListSets`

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

###### Catalogo
`http://catalogo.unipd.it/oai/oai2.php?verb=ListSets`

```xml
<?xml version="1.0" encoding="utf-8"?>
<OAI-PMH xmlns="http://www.openarchives.org/OAI/2.0/" 
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" 
         xsi:schemaLocation="http://www.openarchives.org/OAI/2.0/ 
         http://www.openarchives.org/OAI/2.0/OAI-PMH.xsd">
 <responseDate>2017-11-21T08:34:59Z</responseDate>
 <request verb="ListSets">http://catalogo.unipd.it/oai/oai2.php</request>
[...]
<set>
    <setSpec>IT-PD0468</setSpec>
    <setName>Emeroteca del Polo di Scienze Sociali Ca&#039; Borin</setName>
    <setDescription>
     <oai_dc:dc
       xmlns:oai_dc="http://www.openarchives.org/OAI/2.0/oai_dc/"
       xmlns:dc="http://purl.org/dc/elements/1.1/"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xsi:schemaLocation="http://www.openarchives.org/OAI/2.0/oai_dc/
       http://www.openarchives.org/OAI/2.0/oai_dc.xsd">
       <dc:description>L&#039;emeroteca del Polo di Scienze Sociali possiede circa 600 riviste in formato cartaceo a scaffale aperto. Dalle postazioni Web si può accedere a tutto il materiale in formato elettronico, disponibile in rete di Ateneo, come banche dati bibliografiche, periodici elettronici, ecc. usando codice di autenticazione e password personali. Da agosto 2008 l&#039;emeroteca ospita il Centro di Documentazione Europea. La sala consultazione è attrezzata con 30 posti a sedere più un grande divano ed è accessibile a tutti. Altri 18 posti a sedere sono situati nell&#039;adiacente sala del Centro di documentazione europea (CDE). Il Centro di Documentazione Europea (CDE) dell&#039;Università degli studi di Padova è stato istituito  nel 1996 a seguito di una convenzione tra l&#039;Università e la Commissione europea. Dal 2006 è gestito dal centro UPE - Università di Padova per l&#039;Europa.</dc:description>
     </oai_dc:dc>
    </setDescription>
   </set>
   <set>
    <setSpec>IT-PD0285</setSpec>
    <setName>Biblioteca del Dipartimento di Scienze medico diagnostiche e terapie speciali - Anatomia patologica</setName>
   </set>
  </ListSets>
</OAI-PMH>
```

***

### 5. ListRecords

Restituisce tutti i record esposti dal Data provider.

| nome_parametro | valore_parametro       |
|:----------------:|:------------------------:|
| verb           | listRecords            |
| metadataPrefix | oai_dc                 |

###### PHAIDRA
`http://fc.cab.unipd.it/oaiprovider/?verb=ListRecords&metadataPrefix=oai_dc`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<OAI-PMH xmlns="http://www.openarchives.org/OAI/2.0/"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://www.openarchives.org/OAI/2.0/
                             http://www.openarchives.org/OAI/2.0/OAI-PMH.xsd">
  <responseDate>2017-11-20T17:05:41Z</responseDate>
  <request verb="ListRecords" metadataPrefix="oai_dc">http://fc.cab.unipd.it/oaiprovider/</request>
<ListRecords>
<record>
  <header>
    <identifier>info:fedora/oai:cab.unipd.it:o:100074</identifier>
    <datestamp>2016-07-04T08:17:53Z</datestamp>
  </header>
  <metadata>

<oai_dc:dc xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://www.openarchives.org/OAI/2.0/oai_dc/ http://www.openarchives.org/OAI/2.0/oai_dc.xsd" xmlns:dc="http://purl.org/dc/elements/1.1/" xmlns:oai_dc="http://www.openarchives.org/OAI/2.0/oai_dc/">
  <dc:rights>http://creativecommons.org/licenses/by-nc-nd/4.0/legalcode</dc:rights>
  <dc:coverage xml:lang="ita">Palermo</dc:coverage>
  <dc:coverage xml:lang="ita">1870</dc:coverage>
  <dc:language>ita</dc:language>
  <dc:creator>Perez, G. (Giuseppe)</dc:creator>
  <dc:date>2016-02-04T14:24:47.000Z</dc:date>
  <dc:subject xml:lang="ita">BELF</dc:subject>
  <dc:description xml:lang="ita">Palermo : Stab. tip. F. Lao, 1870

http://catalogo.unipd.it/F?func=find-c&amp;ccl_term=IDN=PAL0051674&amp;local_base=SBP01</dc:description>
  <dc:identifier>http://phaidra.cab.unipd.it/o:100074</dc:identifier>
  <dc:format>image/jpeg</dc:format>
  <dc:format.extent>451885 bytes</dc:format.extent>
  <dc:type>Page</dc:type>
  <dc:title xml:lang="ita">Vocabolario siciliano-italiano</dc:title>
  <dc:publisher>Stab. tip. F. Lao</dc:publisher>
</oai_dc:dc>
  </metadata>
</record>
[...]
<record>
  <header>
    <identifier>info:fedora/oai:cab.unipd.it:o:100190</identifier>
    <datestamp>2016-07-04T08:17:58Z</datestamp>
  </header>
  <metadata>

<oai_dc:dc xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://www.openarchives.org/OAI/2.0/oai_dc/ http://www.openarchives.org/OAI/2.0/oai_dc.xsd" xmlns:dc="http://purl.org/dc/elements/1.1/" xmlns:oai_dc="http://www.openarchives.org/OAI/2.0/oai_dc/">
  <dc:rights>http://creativecommons.org/licenses/by-nc-nd/4.0/legalcode</dc:rights>
  <dc:coverage xml:lang="ita">Palermo</dc:coverage>
  <dc:coverage xml:lang="ita">1870</dc:coverage>
  <dc:language>ita</dc:language>
  <dc:creator>Perez, G. (Giuseppe)</dc:creator>
  <dc:date>2016-02-04T14:36:04.000Z</dc:date>
  <dc:subject xml:lang="ita">BELF</dc:subject>
  <dc:description xml:lang="ita">Palermo : Stab. tip. F. Lao, 1870

http://catalogo.unipd.it/F?func=find-c&amp;ccl_term=IDN=PAL0051674&amp;local_base=SBP01</dc:description>
  <dc:identifier>http://phaidra.cab.unipd.it/o:100190</dc:identifier>
  <dc:format>image/jpeg</dc:format>
  <dc:format.extent>448583 bytes</dc:format.extent>
  <dc:type>Page</dc:type>
  <dc:title xml:lang="ita">Vocabolario siciliano-italiano</dc:title>
  <dc:publisher>Stab. tip. F. Lao</dc:publisher>
</oai_dc:dc>
  </metadata>
</record>
<resumptionToken cursor="0">X43109165/1</resumptionToken>
</ListRecords>
</OAI-PMH>
```

***

### ListRecords (di un Set)

Restituisce tutti i record membri di un Set.

| nome_parametro | valore_parametro       |
|:----------------:|:------------------------:|
| verb           | listRecords            |
| metadataPrefix | oai_dc               |
| set            | valore_setSpec         |       

###### PHAIDRA
`http://fc.cab.unipd.it/oaiprovider/?verb=ListRecords&set=PSMC&metadataPrefix=oai_dc`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<OAI-PMH xmlns="http://www.openarchives.org/OAI/2.0/"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://www.openarchives.org/OAI/2.0/
                             http://www.openarchives.org/OAI/2.0/OAI-PMH.xsd">
  <responseDate>2017-11-20T17:07:26Z</responseDate>
  <request verb="ListRecords" metadataPrefix="oai_dc" set="PSMC">http://fc.cab.unipd.it/oaiprovider/</request>
<ListRecords>
<record>
  <header>
    <identifier>info:fedora/oai:cab.unipd.it:o:145514</identifier>
    <datestamp>2017-10-23T08:14:59Z</datestamp>
    <setSpec>PSMC</setSpec>
  </header>
  <metadata>

<oai_dc:dc xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://www.openarchives.org/OAI/2.0/oai_dc/ http://www.openarchives.org/OAI/2.0/oai_dc.xsd" xmlns:dc="http://purl.org/dc/elements/1.1/" xmlns:oai_dc="http://www.openarchives.org/OAI/2.0/oai_dc/">
  <dc:rights>All rights reserved</dc:rights>
  <dc:source>Biblioteca di Storia, Perg.Sto.4</dc:source>
  <dc:coverage xml:lang="ita">XIII, 1200, Italia, Veneto, Padova</dc:coverage>
  <dc:language>lat</dc:language>
  <dc:subject xml:lang="ita">Pergamena, Uberto, S. Maria di Montagnana, Gerardo, Padova, S. Maria delle Carceri, Giovanni, Livaldo</dc:subject>
  <dc:description xml:lang="ita">Recto.

Uberto chierico, sindaco e procuratore della chiesa di S. Maria di Montagnana, con il consenso dei suoi fratres, rinuncia all’appello da lui stesso presentato contro la sentenza emanata da Gerardo, vescovo di Padova, a favore della chiesa di S. Maria delle Carceri sulle decime novalium di Montagnana, riservandosi tuttavia lo ius in quartisio e ne promette l’osservanza a don Giovanni, preposto della controparte, con la fideiussione di prete Damiano. Lo stesso giorno, il medesimo ripete l’identico atto a d. Livaldo, priore della chiesa di S. Maria delle Carceri. Il 12 aprile successivo confermano e consentono due altri chierici di S. Maria di Montagnana.

Originale  (A).

“Le pergamene del Dipartimento di Storia dell’Università di Padova 1199-1236” p. 32-34
http://catalogo.unipd.it/F?func=find-c&amp;ccl_term=IDN=PUV0777252&amp;local_base=SBP01</dc:description>
  <dc:identifier>hdl:11168/11.145514</dc:identifier>
  <dc:identifier>http://phaidra.cab.unipd.it/o:145514</dc:identifier>
  <dc:format>image/jpeg (467030 bytes)</dc:format>
  <dc:format>manuscript (width: 160 mm, height: 270 mm)</dc:format>
  <dc:relation>http://phaidra.cab.unipd.it/o:145556</dc:relation>
  <dc:relation>http://phaidra.cab.unipd.it/o:152073</dc:relation>
  <dc:title xml:lang="ita">1200 marzo 8, S. Maria delle Carceri, in capitulo </dc:title>
  <dc:type xml:lang="eng">Image</dc:type>
  <dc:publisher>PHAIDRA University of Padova</dc:publisher>
  <dc:contributor>Università di Padova - Biblioteca di Storia (Digitiser)</dc:contributor>
</oai_dc:dc>
  </metadata>
</record>
[...]
<record>
  <header>
    <identifier>info:fedora/oai:cab.unipd.it:o:152071</identifier>
    <datestamp>2017-10-23T08:14:59Z</datestamp>
    <setSpec>PSMC</setSpec>
  </header>
  <metadata>

<oai_dc:dc xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://www.openarchives.org/OAI/2.0/oai_dc/ http://www.openarchives.org/OAI/2.0/oai_dc.xsd" xmlns:dc="http://purl.org/dc/elements/1.1/" xmlns:oai_dc="http://www.openarchives.org/OAI/2.0/oai_dc/">
  <dc:rights>All rights reserved</dc:rights>
  <dc:source>Biblioteca di Storia, Perg.Sto.29</dc:source>
  <dc:coverage xml:lang="ita">XIV, Italia, Veneto, Padova</dc:coverage>
  <dc:language>lat</dc:language>
  <dc:subject xml:lang="ita">Pergamena, S. Maria delle Carceri</dc:subject>
  <dc:description xml:lang="ita">Verso.

Attergato.

“Le pergamene del Dipartimento di Storia dell’Università di Padova 1199-1236” p. 105-106
http://catalogo.unipd.it/F?func=find-c&amp;ccl_term=IDN=PUV0777252&amp;local_base=SBP01</dc:description>
  <dc:identifier>hdl:11168/11.152071</dc:identifier>
  <dc:identifier>http://phaidra.cab.unipd.it/o:152071</dc:identifier>
  <dc:format>image/jpeg (483826 bytes)</dc:format>
  <dc:format>manuscript (width: 160 mm, height: 150 mm)</dc:format>
  <dc:relation>http://phaidra.cab.unipd.it/o:152070</dc:relation>
  <dc:relation>http://phaidra.cab.unipd.it/o:152073</dc:relation>
  <dc:title xml:lang="lat">1236 aprile 21, Montagnana, in contrata Canalis</dc:title>
  <dc:type xml:lang="eng">Image</dc:type>
  <dc:publisher>PHAIDRA University of Padova</dc:publisher>
  <dc:contributor>Università di Padova - Biblioteca di Storia (Digitiser)</dc:contributor>
</oai_dc:dc>
  </metadata>
</record>
</ListRecords>
</OAI-PMH>
```

***

### 6. GetRecord

Restituisce uno specifico record individuato dal suo identificatore.

| nome_parametro | valore_parametro       |
|:----------------:|:------------------------:|
| verb           | listRecords            |
| metadataPrefix | oai_dc                 |
| identifier     | `info:fedora/oai:cab.unipd.it:o:nnnnnnn`|

###### PHAIDRA
`http://fc.cab.unipd.it/oaiprovider/?verb=GetRecord&metadataPrefix=oai_dc&identifier=info:fedora/oai:cab.unipd.it:o:145514`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<OAI-PMH xmlns="http://www.openarchives.org/OAI/2.0/"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://www.openarchives.org/OAI/2.0/
                             http://www.openarchives.org/OAI/2.0/OAI-PMH.xsd">
  <responseDate>2017-11-17T17:28:18Z</responseDate>
  <request verb="GetRecord" identifier="info:fedora/oai:cab.unipd.it:o:145514" metadataPrefix="oai_dc">http://fc.cab.unipd.it/oaiprovider/</request>
<GetRecord>
<record>
  <header>
    <identifier>info:fedora/oai:cab.unipd.it:o:145514</identifier>
    <datestamp>2017-10-23T08:14:59Z</datestamp>
    <setSpec>PSMC</setSpec>
  </header>
  <metadata>

<oai_dc:dc xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://www.openarchives.org/OAI/2.0/oai_dc/ http://www.openarchives.org/OAI/2.0/oai_dc.xsd" xmlns:dc="http://purl.org/dc/elements/1.1/" xmlns:oai_dc="http://www.openarchives.org/OAI/2.0/oai_dc/">
  <dc:rights>All rights reserved</dc:rights>
  <dc:source>Biblioteca di Storia, Perg.Sto.4</dc:source>
  <dc:coverage xml:lang="ita">XIII, 1200, Italia, Veneto, Padova</dc:coverage>
  <dc:language>lat</dc:language>
  <dc:subject xml:lang="ita">Pergamena, Uberto, S. Maria di Montagnana, Gerardo, Padova, S. Maria delle Carceri, Giovanni, Livaldo</dc:subject>
  <dc:description xml:lang="ita">Recto.

Uberto chierico, sindaco e procuratore della chiesa di S. Maria di Montagnana, con il consenso dei suoi fratres, rinuncia all’appello da lui stesso presentato contro la sentenza emanata da Gerardo, vescovo di Padova, a favore della chiesa di S. Maria delle Carceri sulle decime novalium di Montagnana, riservandosi tuttavia lo ius in quartisio e ne promette l’osservanza a don Giovanni, preposto della controparte, con la fideiussione di prete Damiano. Lo stesso giorno, il medesimo ripete l’identico atto a d. Livaldo, priore della chiesa di S. Maria delle Carceri. Il 12 aprile successivo confermano e consentono due altri chierici di S. Maria di Montagnana.

Originale  (A).

“Le pergamene del Dipartimento di Storia dell’Università di Padova 1199-1236” p. 32-34
http://catalogo.unipd.it/F?func=find-c&amp;ccl_term=IDN=PUV0777252&amp;local_base=SBP01</dc:description>
  <dc:identifier>hdl:11168/11.145514</dc:identifier>
  <dc:identifier>http://phaidra.cab.unipd.it/o:145514</dc:identifier>
  <dc:format>image/jpeg (467030 bytes)</dc:format>
  <dc:format>manuscript (width: 160 mm, height: 270 mm)</dc:format>
  <dc:relation>http://phaidra.cab.unipd.it/o:145556</dc:relation>
  <dc:relation>http://phaidra.cab.unipd.it/o:152073</dc:relation>
  <dc:title xml:lang="ita">1200 marzo 8, S. Maria delle Carceri, in capitulo </dc:title>
  <dc:type xml:lang="eng">Image</dc:type>
  <dc:publisher>PHAIDRA University of Padova</dc:publisher>
  <dc:contributor>Università di Padova - Biblioteca di Storia (Digitiser)</dc:contributor>
</oai_dc:dc>
  </metadata>
</record>

</GetRecord></OAI-PMH>
```