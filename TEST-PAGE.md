# TEST PAGE

```xml
<ns1:title language="it">
Foglio n° 1 de La Gran Carta del Padovano: mappa della città di Padova
</ns1:title>

<identifiers/>
<identifiers></identifiers>
```

```xml
<ns0:uwmetadata xmlns:ns0="http://phaidra.univie.ac.at/XML/metadata/V1.0"
 xmlns:ns1="http://phaidra.univie.ac.at/XML/metadata/lom/V1.0"
 xmlns:ns10="http://phaidra.univie.ac.at/XML/metadata/provenience/V1.0">
  
  <ns1:technical>
    <ns1:format>image/tiff</ns1:format>
    <ns1:location>o:268281</ns1:location>
  </ns1:technical>
  
  <ns10:provenience>
    <ns10:contribute>
      <ns10:location language="it">Biblioteca di Geografia - MAP.1.1</ns10:location>
    </ns10:contribute>
  </ns10:provenience>
  
</ns0:uwmetadata>
```

```xml
<dc:title>Titolo
<dc:description>Descrizione<dc:description>
</dc:title>
```

```xml
<dc:title>Titolo</dc:title>
<dc:description>Descrizione</dc:description>
```

```xml
<!DOCTYPE nota SYSTEM "nota.dtd">
```

```xml
https://phaidra.cab.unipd.it/api/object/o:268281/dc?format=xml 
```

```json
{
  "metadata":
  {
    "dc":
    [
      {
        "ui_value":"Foglio n° 1 de La Gran Carta del Padovano: mappa della città di Padova",
        "xmlname":"title"
      },
      {
        "ui_value":"map (width: 67 cm, height: 53 cm)",
        "xmlname":"format"
      }
    ]
  }
}
```

`https://phaidra.cab.unipd.it/api/object/o:268281/dc?format=xml`

```xml
<oai_dc:dc xmlns:dc="http://purl.org/dc/elements/1.1/"
           xmlns:oai_dc="http://www.openarchives.org/OAI/2.0/oai_dc/">
  <dc:format>image/tiff (415436484 bytes)</dc:format>
  <dc:format>map (width: 67 cm, height: 53 cm)</dc:format>
  <dc:relation>http://phaidra.cab.unipd.it/o:268280</dc:relation>
  <dc:type xml:lang="eng">Image</dc:type>
  <dc:title xml:lang="ita">Foglio n° 1 de La Gran Carta del Padovano: mappa della città di Padova</dc:title>
  <dc:publisher>(Filippo Angeli)</dc:publisher>
  <dc:publisher>PHAIDRA University of Padova</dc:publisher>
  <dc:contributor>Rizzi Zannoni, Giovanni Antonio (Cartographer)</dc:contributor>
  <dc:contributor>Colombo, Ignazio  (Engraver)</dc:contributor>
  <dc:contributor>Buttafoco, Antonio (Engraver)</dc:contributor>
  <dc:contributor>Formaleoni, Vincenzo (Illustrator)</dc:contributor>
  <dc:contributor>Biblioteca di Geografia - Università di Padova (Digitiser)</dc:contributor>
  [...]
</oai_dc:dc>
```

`http://fc.cab.unipd.it/oaiprovider/?verb=ListRecords&metadataPrefix=oai_dc`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<OAI-PMH xmlns="http://www.openarchives.org/OAI/2.0/"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://www.openarchives.org/OAI/2.0/
                             http://www.openarchives.org/OAI/2.0/OAI-PMH.xsd">
  <responseDate>2017-11-22T09:32:48Z</responseDate>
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
```

```xml
<schede>
  <OA>
    <CD hint="CODICI">
      <TSK hint="Tipo scheda">OA</TSK>
    </CD>
    <AC hint="ALTRI CODICI">
      <ACC hint="Altro codice bene">MB5</ACC>
    </AC>
    <OG hint="OGGETTO">
      <OGT hint="OGGETTO">
        <OGTD hint="Definizione">Statuetta</OGTD>
      </OGT>
      <SGT hint="SOGGETTO">
        <SGTI hint="Identificazione">San Giovanni Battista</SGTI>
      </SGT>
    </OG>
    <LC hint="LOCALIZZAZIONE GEOGRAFICO-AMMINISTRATIVA">
      <LDC hint="COLLOCAZIONE SPECIFICA">
        <LDCM hint="Denominazione raccolta">Museo di Scienze Archeologiche e d&apos;Arte</LDCM>
      </LDC>
    </LC>

    <MT hint="DATI TECNICI">
      <MTC hint="Materia e tecnica">Marmo/ scalpellatura/ levigatura</MTC>
      <MIS hint="MISURE">
        <MISU hint="Unità">cm</MISU>
        <MISA hint="Altezza">54</MISA>
        <MISL hint="Larghezza">20.5</MISL>
      </MIS>
    </MT>
```

```xml
<ns0:uwmetadata>
  <ns1:general>
    <ns1:identifier>o:333565</ns1:identifier>
    <ns1:title language="it">Statuetta - San Giovanni Battista</ns1:title>
    <ns1:language>xx</ns1:language>
    <ns1:description language="it">Statua maschile stante conservata in due parti. Il personaggio rappresentato è San Giovanni Battista. Il santo è rappresentato stante: il vestito di pelle appare allo stato di abbozzo, ugualmente è abbozzato il braccio sinistro che, forse, reggeva un oggetto. Sempre sulla sinistra, addossata alla veste, resta piccola parte di una pianta (palma?) di cui si intravvede sul basamento, a lato del piede sinistro, un piccolo tratto del tronco. La critica, approfondendo l&apos;analisi dell&apos;opera e i confronti con altre opere di sicura attribuzione, è arrivata a proporne la realizzazione alla bottega dei Lombardo.</ns1:description>
    <ns1:keyword language="it">Statuetta, San Giovanni Battista</ns1:keyword>
    <ns1:coverage language="it">Inizio, sec. XVI</ns1:coverage>
    <ns2:irdata>no</ns2:irdata>
    <ns2:identifiers>
      <ns2:identifier>ACC MB5</ns2:identifier>
    </ns2:identifiers>
  </ns1:general>
  <ns1:lifecycle>
    <ns1:upload_date>2017-07-15T08:03:35.000Z</ns1:upload_date>
    <ns1:status>44</ns1:status>
    <ns2:peer_reviewed>no</ns2:peer_reviewed>
    <ns1:contribute seq="0">
      <ns1:role>1561147</ns1:role>
      <ns1:entity seq="0">
        <ns3:institution>Università di Padova - museo di scienze archeologiche e d&apos;arte</ns3:institution>
        <ns3:type>institution</ns3:type>
      </ns1:entity>
    </ns1:contribute>
  </ns1:lifecycle>
```

```xml
<ns0:uwmetadata>
  <ns1:general>
    <ns1:identifier>o:144939</ns1:identifier>
    <ns1:title language="it">XII secolo (prima del 1199 novembre 5) - (A )</ns1:title>
    <ns1:language>la</ns1:language>
    <ns1:description language="it">Recto. Sommario degli argomenti [in favore di S. Maria delle  Carceri] da provare in giudizio, relativi soprattutto all’appartenenza di Montagnana alla Scodosia, con i nominativi dei relativi testimoni. Scrittura semplice [A]. Il documento era stato realizzato in due fogli (A e B), originariamente cuciti a formare un rodulus, come attestato da una nota tergale, ed oggi separati. “Le pergamene del Dipartimento di Storia dell’Università di Padova 1199-1236”, p.3-7. http://catalogo.unipd.it/F?func=find-c&amp;ccl_term=IDN=PUV0777252&amp;local_base=SBP01</ns1:description>
    <ns1:keyword language="it">Pergamena, S. Maria delle Carceri, Montagnana, Scodosia</ns1:keyword>
    <ns1:coverage language="it">XII, Italia, Veneto, Padova </ns1:coverage>
    <ns2:identifiers></ns2:identifiers>
  </ns1:general>
  <ns1:lifecycle>
    <ns1:upload_date>2016-03-08T09:22:18.565Z</ns1:upload_date>
    <ns1:status>44</ns1:status>
    <ns2:peer_reviewed>no</ns2:peer_reviewed>
    <ns1:contribute seq="0">
      <ns1:role>1552154</ns1:role>
      <ns1:entity seq="0">
        <ns3:institution>Università di Padova - Biblioteca di Storia</ns3:institution>
        <ns3:type>institution</ns3:type>
      </ns1:entity>
    </ns1:contribute>
  </ns1:lifecycle>
  <ns1:technical>
    <ns1:format>image/jpeg</ns1:format>
    <ns1:size>1348603</ns1:size>
    <ns1:location>http://phaidra.cab.unipd.it/o:144939</ns1:location>
    <ns1:requirement>
      <ns1:orcomposite></ns1:orcomposite>
    </ns1:requirement>
  </ns1:technical>
```
```xml
<oai_dc:dc xmlns:dc="http://purl.org/dc/elements/1.1/" xmlns:oai_dc="http://www.openarchives.org/OAI/2.0/oai_dc/">
  <dc:rights>All rights reserved</dc:rights>
  <dc:source>Biblioteca di Storia, Perg.Sto.1/A</dc:source>
  <dc:coverage xml:lang="ita">XII, Italia, Veneto, Padova </dc:coverage>
  <dc:language>lat</dc:language>
  <dc:subject xml:lang="ita">Pergamena, S. Maria delle Carceri, Montagnana, Scodosia</dc:subject>
  <dc:description xml:lang="ita">Recto. Sommario degli argomenti [in favore di S. Maria delle  Carceri] da provare in giudizio, relativi soprattutto all’appartenenza di Montagnana alla Scodosia, con i nominativi dei relativi testimoni. Scrittura semplice [A]. Il documento era stato realizzato in due fogli (A e B), originariamente cuciti a formare un rodulus, come attestato da una nota tergale, ed oggi separati. “Le pergamene del Dipartimento di Storia dell’Università di Padova 1199-1236”, p.3-7. http://catalogo.unipd.it/F?func=find-c&amp;ccl_term=IDN=PUV0777252&amp;local_base=SBP01</dc:description>
  <dc:identifier>hdl:11168/11.144939</dc:identifier>
  <dc:identifier>http://phaidra.cab.unipd.it/o:144939</dc:identifier>
  <dc:format>image/jpeg (1348603 bytes)</dc:format>
  <dc:format>manuscript (width: 150 mm, height: 450 mm)</dc:format>
  <dc:relation>http://phaidra.cab.unipd.it/o:145104</dc:relation>
  <dc:relation>http://phaidra.cab.unipd.it/o:152073</dc:relation>
  <dc:title xml:lang="ita">XII secolo (prima del 1199 novembre 5) - (A )</dc:title>
  <dc:type xml:lang="eng">Image</dc:type>
  <dc:publisher>PHAIDRA University of Padova</dc:publisher>
  <dc:contributor>Università di Padova - Biblioteca di Storia (Digitiser)</dc:contributor>
</oai_dc:dc>
```

```xml
<ns0:uwmetadata>
  <ns1:general>
    <ns1:identifier>o:268281</ns1:identifier>
    <ns1:title language="it">
    Foglio n° 1 de La Gran Carta del Padovano: mappa della città di Padova
    </ns1:title>
    <ns1:language>it</ns1:language>
    <ns1:description language="it">Mappa della città di Padova e dei territori limitrofi (Sarmeola, Altichiero, Vigodarzere, Meianiga, Torre, Cadoneghe, Ponte di Brenta, Chiesanuova, Voltabrusegana, Camin). Link al catalogo: 
http://catalogo.unipd.it/F?func=find-c&amp;ccl_term=IDN=CFI0908263&amp;local_base=SBP01
    </ns1:description>
    <ns1:keyword language="it">TEDEMO, Padova, Sarmeola, Altichiero, Vigodarzere, Meianiga, Torre, Cadoneghe, Ponte di Brenta, Chiesanuova, Voltabrusegana, Camin.
    </ns1:keyword>
    <ns2:identifiers>
      <ns2:resource>1552151</ns2:resource>
      <ns2:identifier>PUV1426805</ns2:identifier>
    </ns2:identifiers>
  </ns1:general>
  <ns1:lifecycle>
    <ns1:upload_date>2016-09-09T07:30:11.681Z</ns1:upload_date>
    <ns1:status>44</ns1:status>
    <ns2:peer_reviewed>no</ns2:peer_reviewed>
    <ns1:contribute seq="0">
      <ns1:role>1557107</ns1:role>
      <ns1:entity seq="0">
        <ns3:firstname>Giovanni Antonio</ns3:firstname>
        <ns3:lastname>Rizzi Zannoni</ns3:lastname>
      </ns1:entity>
    </ns1:contribute>
```

```xml
<oai_dc:dc xmlns:dc="http://purl.org/dc/elements/1.1/" xmlns:oai_dc="http://www.openarchives.org/OAI/2.0/oai_dc/">
  <dc:coverage xml:lang="deu">Cassel, [1879-1901]</dc:coverage>
  <dc:language>lat</dc:language>
  <dc:creator>Zittel, K. (Karl Alfred)</dc:creator>
  <dc:date>2013-05-08T08:47:43.629Z</dc:date>
  <dc:subject xml:lang="ita">Paleontologia, Molluschi, Cefalopodi</dc:subject>
  <dc:description xml:lang="ita">Tavola 24
La tavola parietale contiene 10 figure con didascalia</dc:description>
  <dc:identifier>http://phaidra.cab.unipd.it/o:12566</dc:identifier>
  <dc:format>carta murale</dc:format>
  <dc:format>image/jpeg</dc:format>
  <dc:title xml:lang="lat">Mollusca. Cephalopoda. Tetrabranchiata</dc:title>
  <dc:type>Image</dc:type>
  <dc:publisher>Fischer, T. (Th.)</dc:publisher>
  <dc:relation>Palaeontologische Wandtafel. Raccolta di n. 64 tavole parietali della Biblioteca di Geoscienze. In origine erano montate su asticelle di legno e utilizzate per la didattica. La collezione completa è costituita da 74 tavole.
{link}http://catalogo.unipd.it/F?func=find-c&amp;ccl_term=IDN=PUV1363635&amp;local_base=SBP01{/link}</dc:relation>
  <dc:source>Biblioteca di Geoscienze. Cassettiera TVP</dc:source> 
</oai_dc:dc>
```


```xml
<oai_dc:dc xmlns:dc="http://purl.org/dc/elements/1.1/" xmlns:oai_dc="http://www.openarchives.org/OAI/2.0/oai_dc/">
  <dc:coverage xml:lang="deu">Cassel, [1879-1901]</dc:coverage>
  <dc:language>lat</dc:language>
  <dc:creator>Zittel, K. (Karl Alfred)</dc:creator>
  <dc:date>2013-05-08T08:47:43.629Z</dc:date>
  <dc:subject xml:lang="ita">Paleontologia, Molluschi, Cefalopodi</dc:subject>
  <dc:description xml:lang="ita">Tavola 24
La tavola parietale contiene 10 figure con didascalia</dc:description>
  <dc:identifier>http://phaidra.cab.unipd.it/o:12566</dc:identifier>
  <dc:format>carta murale</dc:format>
  <dc:format>image/jpeg</dc:format>
  <dc:title xml:lang="lat">Mollusca. Cephalopoda. Tetrabranchiata</dc:title>
  <dc:type>Image</dc:type>
  <dc:publisher>Fischer, T. (Th.)</dc:publisher>
  <dc:source>Biblioteca di Geoscienze. Cassettiera TVP</dc:source> 
</oai_dc:dc>
```


```xml
<oai_dc:dc xmlns:dc="http://purl.org/dc/elements/1.1/" xmlns:oai_dc="http://www.openarchives.org/OAI/2.0/oai_dc/">
  <dc:rights>All rights reserved</dc:rights>
  <dc:source>http://catalogo.unipd.it/F?func=find-c&amp;ccl_term=IDN=PUVE004291&amp;local_base=SBP01</dc:source>
  <dc:coverage xml:lang="ita">1751-1800</dc:coverage>
  <dc:language>ita</dc:language>
  <dc:subject xml:lang="ita">Marco Carburi (1731-1808), ex libris, aquila coronata, ulivo, spada, stelle</dc:subject>
  <dc:description xml:lang="ita">&quot;Pleraque videntur&quot; &quot;Le Comte de Carburi&quot;.

Ex libris araldico.

Marco Carburi (Cefalonia 1731 - Padova 1808) primo professore di Chimica presso l&apos;Università di Padova (1759). 

Riferimenti: Bragaglia 793; Gelli p.79; Virtueller Kupferstichkabinett  http://diglib.hab.de/?grafik=exlib-berlepsch-18-2-00533
.

catalogo in linea: http://catalogo.unipd.it/F?func=find-c&amp;ccl_term=IDN=PUVE001581&amp;local_base=SBP01
</dc:description>
  <dc:description xml:lang="ita">Ex libris di Marco Carburi (Cefalonia 1731 - Padova 1808) primo professore di Chimica presso l&apos;Università di Padova (1759)</dc:description>
  <dc:identifier>hdl:11168/11.58709</dc:identifier>
  <dc:identifier>http://phaidra.cab.unipd.it/o:58709</dc:identifier>
  <dc:format>image/jpeg (488578 bytes)</dc:format>
  <dc:format>other (depth: 74 mm, height: 92 mm)</dc:format>
  <dc:relation>http://phaidra.cab.unipd.it/o:58715</dc:relation>
  <dc:title xml:lang="ita">Ex libris di Marco Carburi </dc:title>
  <dc:type xml:lang="eng">Image</dc:type>
  <dc:publisher>PHAIDRA University of Padova</dc:publisher>
  <dc:contributor>Università di Padova - Biblioteca medica &apos;Vincenzo Pinali&apos; antica (Digitiser)</dc:contributor>
</oai_dc:dc>
```

```xml
<oai_dc:dc xmlns:dc="http://purl.org/dc/elements/1.1/" xmlns:oai_dc="http://www.openarchives.org/OAI/2.0/oai_dc/">
  <dc:rights>All rights reserved</dc:rights>
  <dc:source>Museo Botanico, cassettiera</dc:source>
  <dc:coverage xml:lang="ita">Fine Ottocento-primi Novecento</dc:coverage>
  <dc:language>deu</dc:language>
  <dc:creator>Zippel, H.</dc:creator>
  <dc:creator>Thomé, W.</dc:creator>
  <dc:creator>Bollmann, C.</dc:creator>
  <dc:subject xml:lang="ita">Cotone, Botanica</dc:subject>
  <dc:description xml:lang="ita">Ausländische Kulturpflanzen in farbigen Wandtafeln. Abteilung I. Tafel 1. La tavola raffigura la pianta intera, particolari dei fiori, il frutto e i semi </dc:description>
  <dc:description xml:lang="ita">Pulito nel 2014</dc:description>
  <dc:identifier>hdl:11168/11.59367</dc:identifier>
  <dc:identifier>http://phaidra.cab.unipd.it/o:59367</dc:identifier>
  <dc:format>image/jpeg (1713687 bytes)</dc:format>
  <dc:format>wallchart (width: 50 cm, height: 70 cm)</dc:format>
  <dc:relation>http://phaidra.cab.unipd.it/o:62504</dc:relation>
  <dc:title xml:lang="deu">Krautige Baumwolle (Gossypium herbaceum L. var.hirsutum)</dc:title>
  <dc:type xml:lang="eng">Image</dc:type>
  <dc:publisher>Friedrich Vieweg &amp; Sohn</dc:publisher>
  <dc:publisher>PHAIDRA University of Padova</dc:publisher>
  <dc:contributor>Barollo, Michele (Digitiser)</dc:contributor>
  <dc:contributor>Citon, Simone (Digitiser)</dc:contributor>
  <dc:contributor>Marcucci, Rossella (Editor of compilation)</dc:contributor>
</oai_dc:dc>
```


```xml
<oai_dc:dc xmlns:dc="http://purl.org/dc/elements/1.1/" xmlns:oai_dc="http://www.openarchives.org/OAI/2.0/oai_dc/">
  <dc:rights>http://creativecommons.org/licenses/by-nc-nd/4.0/legalcode</dc:rights>
  <dc:source>P0503 - Biblioteca Maldura ITAL.B.II.H.  15</dc:source>
  <dc:source>P0503 - Biblioteca Maldura LING.LAR.109.1</dc:source>
  <dc:source>P0503 - Biblioteca Maldura ST.LING.IT..A.IV.  28</dc:source>
  <dc:source>Fanfani, Pietro, et al., 1: Vocabolario domestico. Milano, P. Carrara, 1883, VII, 576 p. ; 21 cm..</dc:source>
  <dc:source>http://catalogo.unipd.it/F?func=find-c&amp;ccl_term=IDN=CAG0090572&amp;local_base=SBP01</dc:source>
  <dc:coverage xml:lang="ita">Milano</dc:coverage>
  <dc:coverage xml:lang="ita">stampa 1883</dc:coverage>
  <dc:language>ita</dc:language>
  <dc:creator>Fanfani, Pietro</dc:creator>
  <dc:creator>Frizzi, Giuseppe</dc:creator>
  <dc:subject xml:lang="ita">BELF</dc:subject>
  <dc:date>1883</dc:date>
  <dc:description xml:lang="ita">Milano : P. Carrara, stampa 1883

Fa parte di: Nuovo vocabolario metodico della lingua italiana

http://catalogo.unipd.it/F?func=find-c&amp;ccl_term=IDN=CAG0090572&amp;local_base=SBP01</dc:description>
  <dc:identifier>hdl:11168/11.100687</dc:identifier>
  <dc:identifier>http://phaidra.cab.unipd.it/o:100687</dc:identifier>
  <dc:format>application/pdf (175417522 bytes)</dc:format>
  <dc:relation>http://phaidra.cab.unipd.it/o:109550</dc:relation>
  <dc:title xml:lang="ita">1: Vocabolario domestico</dc:title>
  <dc:type xml:lang="eng">Book</dc:type>
  <dc:publisher>P. Carrara</dc:publisher>
  <dc:publisher>PHAIDRA University of Padova</dc:publisher>
</oai_dc:dc>
```