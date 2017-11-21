## Cos'è 

[MarcEdit](http://marcedit.reeset.net/) è un editor di metadati sviluppato a partire dal 1999 da Terry Reese nell'ambito di un progetto di bonifica del catalogo della Oregon University.

MarcEdit 7 (versione in uso MarcEdit 6)

## Cosa fa

* **MARC Editing**  
* **MarcEditor**:  include molteplici funzioni di editing globale, espressioni regolari, supporto UTF-8 come anche la possibilità di configurare l'editor per l'uso di ogni set di caratteri supportati dal sistema
* **RDA Helper**: disponibile sia come servizio stand alone sia come strumento integrato che permette agli utenti di prendere un set di metadati e generare automaticamente dati RDA specifici.
* **Delimited Text Translator**:  è uno strumento che permette di convertire in MARC dati da fogli di calcolo, Access ecc.
* **Export as Tab Delimited**:  è uno strumento che permette l'esportazione di dati come delimited text
* **Harvest OAI Data**:  è possibile raccogliere/harvest metadati dal un Data Provider OAI e convertire i record direttamente in record MARC. I formati supportati sono MARCXML, oaimarc, oai_dc, and MODS (ma è possibile introdurre anche proprie conversioni) 
* **XML Translations**:  supporta lo scambio di metadati da formati XML a formati non-XML, MARC incluso
* **Characterset conversion**:  MarcEdit supports the ability to convert MARC records from one characterset to another.  This includes the traditional charactersets like MARC-8 (ANSEL) and UTF-8.  But it also includes support for any characterset currently supported by the operating system.  So users with MARC data in Traditional Chinese can utilize MarcEdit to convert that data to UTF-8.
* Z39.50/SRU Client:  MarcEdit includes a built in Z39.50 and SRU client for interaction with other library systems.
MARC SQL Explorer:  MarcEdit includes an SQL Explorer — a tool that allows users to export their data into either an SQLite or MySQL data and run SQL queries directly on the data to mine for information.
* MARCValidator:  MarcEdit includes a number of tools to help users validate data and identify incorrectly structured MARC record data.
* Many more features:  Like the ability to split, join, sort, etc. data in various formats.

## Documentazione

Blog di Terry Reese: http://blog.reeset.net

Tutorial: http://marcedit.reeset.net/tutorials

LibGuide MarcEdit, a cura della University of Illinois: http://guides.library.illinois.edu/MarcEdit
...

## Funzioni

## Proviamoci insieme

### Iniziare

**Inserire immagine con set di programmi MarcEdit**

* E' possibile selezionare fino a max 4 programmi
* Selezionare: Harvest OAI record (raggiungibile anche da Add-ins)


### Esempio: Harvesting e conversione
1. OAI Data Provider PHAIDRA- BaseURL: https://fc.cab.unipd.it/oaiprovider/
2. Richiamare la lista dei record del dataset Pergamene di Santa Maria delle Carceri: https://fc.cab.unipd.it/oaiprovider/?verb=ListRecords&set=PSMC&metadataPrefix=oai_dc

```
<OAI-PMH xsi:schemaLocation="http://www.openarchives.org/OAI/2.0/                              http://www.openarchives.org/OAI/2.0/OAI-PMH.xsd"><responseDate>2017-11-21T17:19:08Z</responseDate><request verb="ListRecords" metadataPrefix="oai_dc" set="PSMC">https://fc.cab.unipd.it/oaiprovider/</request><ListRecords><record><header><identifier>info:fedora/oai:cab.unipd.it:o:145514</identifier><datestamp>2017-10-23T08:14:59Z</datestamp>
<setSpec>PSMC</setSpec>
</header><metadata><oai_dc:dc xsi:schemaLocation="http://www.openarchives.org/OAI/2.0/oai_dc/ http://www.openarchives.org/OAI/2.0/oai_dc.xsd">
<dc:rights>All rights reserved</dc:rights>
<dc:source>Biblioteca di Storia, Perg.Sto.4</dc:source>
<dc:coverage xml:lang="ita">XIII, 1200, Italia, Veneto, Padova</dc:coverage>
<dc:language>lat</dc:language>
<dc:subject xml:lang="ita">Pergamena, Uberto, S. Maria di Montagnana, Gerardo, Padova, S. Maria delle Carceri, Giovanni, Livaldo</dc:subject>
<dc:description xml:lang="ita">Recto.

Uberto chierico, sindaco e procuratore della chiesa di S. Maria di Montagnana, con il consenso dei suoi fratres, rinuncia all’appello da lui stesso presentato contro la sentenza emanata da Gerardo, vescovo di Padova, a favore della chiesa di S. Maria delle Carceri sulle decime novalium di Montagnana, riservandosi tuttavia lo ius in quartisio e ne promette l’osservanza a don Giovanni, preposto della controparte, con la fideiussione di prete Damiano. Lo stesso giorno, il medesimo ripete l’identico atto a d. Livaldo, priore della chiesa di S. Maria delle Carceri. Il 12 aprile successivo confermano e consentono due altri chierici di S. Maria di Montagnana.

Originale  (A).

“Le pergamene del Dipartimento di Storia dell’Università di Padova 1199-1236” p. 32-34
http://catalogo.unipd.it/F?func=find-c&ccl_term=IDN=PUV0777252&local_base=SBP01</dc:description><dc:identifier>hdl:11168/11.145514</dc:identifier>
<dc:identifier>http://phaidra.cab.unipd.it/o:145514</dc:identifier>
<dc:format>image/jpeg (467030 bytes)</dc:format>
<dc:format>manuscript (width: 160 mm, height: 270 mm)</dc:format>
<dc:relation>http://phaidra.cab.unipd.it/o:145556</dc:relation>
<dc:relation>http://phaidra.cab.unipd.it/o:152073</dc:relation>
<dc:title xml:lang="ita">1200 marzo 8, S. Maria delle Carceri, in capitulo </dc:title>
<dc:type xml:lang="eng">Image</dc:type>
<dc:publisher>PHAIDRA University of Padova</dc:publisher>
<dc:contributor>Università di Padova - Biblioteca di Storia (Digitiser)</dc:contributor>
</oai_dc:dc></metadata>
</record>
```
3. Aprire MarcEdit
4. Selezionare Harvest OAI Record

inserire immagine

5. Nella maschera Harvest OAI Data inserire:
* Server = BaseURL OAI PHAIDRA
* Set NAme = il codice setSpec della collezione PHAIDRA che si intende "harvestare"
* Metadata = lo schema di metadati dell'OAI, nel caso PHAIDRA &metadataPrefix=oai_dc, quindi Dublin Core

_Provare con harvesting da data provider polo VEA che espone i metadati anche in oai_unimarc_

* in Crosswalk selezionare il codice di conversione "OAIDCtoMARCXML.xsl"
* aprire la directory MarcEdit XSLT e scorrere i diversi schemi di conversione
* confermare OK e avvio harvesting

6.  Si apre il MarcEditor visualizzando i record sorgente oai_dc convertiti in MARC21
```
=LDR  01686 am a  002053u     
=042  \\$adc
=245  00$a1200 marzo 8, S. Maria delle Carceri, in capitulo 
=260  \\$bPHAIDRA University of Padova.
=035  \\$ahdl:11168/11.145514
=520  \\$aRecto. Uberto chierico, sindaco e procuratore della chiesa di S. Maria di Montagnana, con il consenso dei suoi fratres, rinuncia all’appello da lui stesso presentato contro la sentenza emanata da Gerardo, vescovo di Padova, a favore della chiesa di S. Maria delle Carceri sulle decime novalium di Montagnana, riservandosi tuttavia lo ius in quartisio e ne promette l’osservanza a don Giovanni, preposto della controparte, con la fideiussione di prete Damiano. Lo stesso giorno, il medesimo ripete l’identico atto a d. Livaldo, priore della chiesa di S. Maria delle Carceri. Il 12 aprile successivo confermano e consentono due altri chierici di S. Maria di Montagnana. Originale (A). “Le pergamene del Dipartimento di Storia dell’Università di Padova 1199-1236” p. 32-34 http://catalogo.unipd.it/F?func=find-c&ccl_term=IDN=PUV0777252&local_base=SBP01
=540  \\$aAll rights reserved
=546  \\$alat
=690  \\$aPergamena, Uberto, S. Maria di Montagnana, Gerardo, Padova, S. Maria delle Carceri, Giovanni, Livaldo
=691  \\$aXIII, 1200, Italia, Veneto, Padova
=655  7\$aImage$2local
=100  10$aUniversità di Padova - Biblioteca di Storia $q                 (Digitiser)              $econtributor
=786  0\$nBiblioteca di Storia, Perg.Sto.4
=787  0\$nhttp://phaidra.cab.unipd.it/o:145556
=787  0\$nhttp://phaidra.cab.unipd.it/o:152073
=856  41$uhttp://phaidra.cab.unipd.it/o:145514$zConnect to this object online.

=LDR  00973 am a  002053u     
=042  \\$adc
=245  00$a1200 marzo 8, S. Maria delle Carceri, in capitulo
=260  \\$bPHAIDRA University of Padova.
=035  \\$ahdl:11168/11.145556
=520  \\$aVerso. Attergati di mani e di epoche differenti. “Le pergamene del Dipartimento di Storia dell’Università di Padova 1199-1236” p. 32-34 http://catalogo.unipd.it/F?func=find-c&ccl_term=IDN=PUV0777252&local_base=SBP01
=540  \\$aAll rights reserved
=546  \\$alat
=690  \\$aPergamena, S. Maria delle Carceri
=691  \\$aXV-XVI, Italia, Veneto, Padova
=655  7\$aImage$2local
=100  10$aUniversità di Padova - Biblioteca di Storia $q                 (Digitiser)              $econtributor
=786  0\$nBiblioteca di Storia, Perg.Sto.4
=787  0\$nhttp://phaidra.cab.unipd.it/o:145514
=787  0\$nhttp://phaidra.cab.unipd.it/o:152073
=856  41$uhttp://phaidra.cab.unipd.it/o:145556$zConnect to this object online.
```
7. file xsl, eXtensible Stylesheet Language, è il linguaggio di descrizione dei fogli di stile XML sviluppato e mantenuto dal consorzio W3C: https://en.wikipedia.org/wiki/XSL

8. Esito della conversione e analisi del tracciato MARC

9. E' possibile perfezionare/correggere OAIDCtoMARCXML.xsl?

10. Predisporre OAIDCtoUNIMARCXML.xsl e ripetere la procedura di Harvesting

11. Utilizzare UNIMARC tool

12. Salvare il file.mrc

13. Da Tools aprire UNIMARC tools e processare la conversione

14. Aprire il file UNIMARC in MarcEditor e analizzare il tracciato convertito

15. Visualizzare il file UNIMARC in ALeph

16: Paragonare l'esito della conversione MARC212UNIMARC di MarcEdit con la procedura di conversione Aleph

Discussione


### Esempio: Generare record MARC da dati NON-MARC (La mia biblioteca, La mia biblioteca tecnica)


### Esempio: Editare record MARC (illustrato in parte in Esempio Harvesting&Conversione)






