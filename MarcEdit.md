# 3. MarcEdit

**Obiettivi**
- Avvio all'uso di un editor di metadati
- 
- 

***

**Sommario**
- [Introduzione a MarcEdit](#Cos'è)
- [Funzioni](#Funzioni)
- [Esercitazioni](#Proviamoci-insieme)
 -[Harvesting e conversione](#Harvesting-e-conversioni)



## Cos'è 

[MarcEdit](http://marcedit.reeset.net/) è un editor di metadati sviluppato a partire dal 1999 da Terry Reese nell'ambito di un progetto di bonifica del catalogo della Oregon University.

MarcEdit 7 (versione in uso MarcEdit 6)

## Cosa fa

* **MARC Editing**  
* **MarcEditor**:  include molteplici funzioni di editing globale, espressioni regolari, supporto UTF-8 come anche la possibilità di configurare l'editor per l'uso di ogni set di caratteri supportato dal sistema
* **RDA Helper**: disponibile sia come servizio stand alone sia come strumento integrato che di generare in automatico dati RDA a partire da set di metadati
* **Delimited Text Translator**:  è uno strumento che permette di convertire in MARC dati da fogli di calcolo, Access ecc.
* **Export as Tab Delimited**:  è uno strumento che permette l'esportazione di dati in csv ecc. --> verificare
* **Harvest OAI Data**:  è possibile raccogliere/harvest metadati da un Data Provider OAI con conversione diretta dei record in record MARC. I formati sorgente supportati sono MARCXML, oaimarc, oai_dc, and MODS (ma è possibile introdurre anche proprie conversioni) 
* **XML Translations**:  supporta lo scambio e la conversione di metadati da formati XML a formati non-XML, formati MARC incluso
* **Characterset conversion**:  supporta la possibilità di convertire record MARC da set di caratteri differenti come MARC-8 (ANSEL) e UTF-8, ma supporta anche ogni altro set di caratteri in uso. Per esempio dati MARC in cinese classico possono essere convertiti in UTF-8 con MarcEdit
* **Z39.50/SRU Client**:  include un built client Z39.50 and SRU per l'interazione con altri library system
* **MARC SQL Explorer**:  include un SQL Explorer — uno strumento che consente di esportare dati nel proprio SQLite o dati MySQL e attivare queries SQL per estrarre informazioni
* **MARC validator**:  include strumenti di validazione dei dati MARC e di identificazione di dati MARC strutturati non correttamente 
* In più:  ogni azione di divisione, unione e organizzazione dei dati in formati eterogenei
* --> aggiungere BIBFRAME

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
1. OAI Data Provider PHAIDRA - BaseURL: https://fc.cab.unipd.it/oaiprovider/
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
* Set Name = il codice setSpec della collezione PHAIDRA che si intende "harvestare"
* Metadata = lo schema di metadati dell'OAI, nel caso PHAIDRA &metadataPrefix=oai_dc, quindi Dublin Core

_Provare con harvesting da data provider polo VEA che espone i metadati anche in oai_unimarc_

* in Crosswalk selezionare il codice di conversione "OAIDCtoMARCXML.xsl"
* aprire la directory MarcEdit XSLT e scorrere i diversi schemi di conversione
* Nota: file xsl, eXtensible Stylesheet Language, è il linguaggio di descrizione dei fogli di stile XML sviluppato e mantenuto dal consorzio W3C: https://en.wikipedia.org/wiki/XSL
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
8. Esito della conversione e analisi del tracciato MARC target
* illustrare azioni di editing

9. Utilizzare UNIMARC tool per la conversione dei dati MARC212UNIMARC

10. Salvare il fileMARC21.mrc

11. Da Tools aprire UNIMARC tools e processare la conversione MARC212UNIMARC

12. Aprire il file UNIMARC in MarcEditor e analizzare il tracciato convertito

13. Visualizzare il file UNIMARC in ALeph

14. Domanda: è possibile perfezionare/personalizzare oppure correggere lo schema di conversione OAIDCtoMARCXML?

15. Predisporre OAIDCtoUNIMARCXML.xsl e ripetere la procedura di Harvesting

16: Paragonare l'esito della conversione MARC212UNIMARC di MarcEdit con la procedura di conversione Aleph

Discussione


### Esempio: Generare record MARC da dati NON-MARC (La mia biblioteca, La mia biblioteca tecnica)


### Esempio: Editare record MARC (illustrato in parte in Esempio Harvesting&Conversione)






