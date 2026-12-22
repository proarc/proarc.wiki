# Obsah #
* [Konfigurace systému](#konfigurace-syst%C3%A9mu)
* [Přihlášení a Keycloak](#přihlášení-a-keycloak)
* [Úložiště Fedora Commons](#%C3%9Alo%C5%BEi%C5%A1t%C4%9B-fedora-commons)
* [Uložiště Akubra a Solr](#Akubra-a-Solr)
* [Využití disků serveru](#využití-disků-serveru)
* [Propojení do nového klienta](#nový-klient)
* [Katalogy s metadaty](#katalogy-s-metadaty)
  * [Registr digitalizace](#registr-digitalizace)
  * [Aleph - XServer](#aleph---xserver)
  * [Aleph - Z39.50](#aleph---z3950)
  * [OAI](#oai)
  * [Alma](#alma)
* [Upload informací o zdigitalizování do katalogů](#update-záznamů-v-katalogu)
  * [Verbis katalog](#verbis-katalog)
  * [Aleph XML katalog](#aleph-xml-katalog)
* [Import](#import)
  * [Import skenů](#import-sken%C5%AF)
    * [JPEG](#kopie-jpeg)
    * [JPEG2000](#kopie-jpeg2000)
    * [Konverze vstupních obrazových dat bez originálu TIFF](#konverze-vstupn%C3%ADch-obrazov%C3%BDch-dat-bez-origin%C3%A1lu-tiff)
      * [JPEG malé soubory](#jpg-small)
      * [JPEG velké soubory](#jpg-large)
      * [JPEG2000](#jp2000)
  * [Import pdf](#import-pdf)
  * [Importní profily](#importn%C3%AD-profily)
    * [Staré tisky](#staré-tisky)
    * [NDK import](#ndk-import)
    * [Zvuk import](#zvuk-import)
      * [Automatická struktura](#Automatická-struktura)
    * [Kramerius reimport](#kramerius-reimport)
      * [Foxml s odkazy na imageserver](#Import-foxml-s-odkazy-na-imageserver)
    * [Doplnění / nahrazení datastreamů](#doplněnínahrazování-datastreamů)
  * [Automatizace importu](#automatizace-importu)
* [Pluginy](#pluginy)
* [OCR](#ocr)
* [Pero](#pero)
* [URN:NBN](#urnnbn)
* [Exporty](#exporty)
  * [Souborová oprávnění exportů](#souborová-oprávnění-exportů)
* [Instance Krameria](#instance-krameria)
* [Metadata MODS](#metadata)
* [Workflow](#workflow)
  * [Material - cesty](#Material-cesty)
* [Vyhledavání objektů](#Vyhledávání-objektů)
* [Další properties z Java tříd](#dal%C5%A1%C3%AD-properties-z-java-t%C5%99%C3%ADd)

# Konfigurace systému #

Po spuštění aplikačního serveru se v adresáři `$PROARC_HOME` vytvoří soubor [proarc.cfg.template](https://github.com/proarc/proarc/blob/master/proarc-common/src/main/resources/cz/cas/lib/proarc/common/config/proarc.properties) s přednastavenými parametry systému. Pro vlastní nastavení vytvořte soubor `proarc.cfg` s parametry, které chcete změnit. Případné změny souboru `proarc.cfg.template` budou přepsány.

**Číslo v závorkách** znamená verzi, od které lze nastavení použít.

Nastavení na této stránce bylo ověřeno proti větvi `master` k verzi 5.1.5 (commit `ff1c9fd99`). U starších instalací ověřte dostupnost nastavení v šabloně a zdrojovém kódu příslušné verze.

## Přihlášení a Keycloak ##

Výchozí místní přihlášení používá `authenticators=proarc`. Verze 5.1.5 podporuje také `authenticators=keycloak`; vždy se nastavuje právě jedna hodnota. Postup přípravy realmu, klienta, rolí, propojení místních účtů a úplný přehled `keycloak.*` properties je na stránce [Přihlášení přes Keycloak](Keycloak).

## Úložiště Fedora Commons ##

Parametry pro připojení k úložišti Fedora.

Tato část platí pro starší verze podporující Fedoru. Verze 5.1.5 používá úložiště Akubra a hodnotu `proarc.storage=FEDORA` již nepodporuje.
```properties
fedora.client.url=http://localhost:8080/fedora
fedora.client.username=fedoraAdmin
fedora.client.password=fedoraAdmin
```

## Akubra a Solr ##

Verze 5.1.5 používá úložiště Akubra, které je nastavené již ve výchozí šabloně. Ve starší konfiguraci případně změňte hodnotu `proarc.storage` na `AKUBRA`.
```
# Úložiště aplikace; aktuální výchozí hodnota je AKUBRA.
proarc.storage=AKUBRA
```

!! Pozor, dále v tomto bodě se nekonfiguruje soubor proarc.cfg ale soubor akubra.cfg !!

Pokud složka $PROARC_HOME neobsahuje soubor akubra.cfg je nutn0 ho vytvořit. Šablonou pro něj je soubor [zde](https://github.com/proarc/proarc/blob/development/proarc-common/src/main/resources/cz/cas/lib/proarc/common/config/akubra.properties)

V souboru je nutné vyplnit správnou cestu k uložišti a struktuře datastreamStoru a objectStoru.
```
objectStore.path=${sys:user.home}/.proarc/data/objectStore
objectStore.pattern=##/##
datastreamStore.path=${sys:user.home}/.proarc/data/datastreamStore
datastreamStore.pattern=##/##
```

Poté je nutné nakonfigurovat adresu, kde běží hledací solr + jeho název indexu.
```
solrSearchHost=http://localhost:8983/solr/searchCore
```

Od verze 4.1.3 je nutné nakonfigurovat adresu, kde běží logovací solr + jeho název indexu.
```
solrLogHost=http://localhost:8983/solr/loggingCore
```

## Využití disků serveru ##

Aktuální kapacitu a obsazenost disků i jejich historii dodává externí sběrač. Postup pro Linux a Windows, plánování měření, Docker a zobrazení v klientovi popisuje stránka [Využití disků serveru](Využití-disků-serveru).

V `proarc.cfg` lze změnit cesty ke vstupním souborům; výchozí hodnoty jsou:

```properties
statistics.serverUsage.actualFile=server-usage-actual.json
statistics.serverUsage.historicalFile=server-usage-historical.json
```

Relativní cesty se vyhodnocují vůči konfiguračnímu adresáři `PROARC_HOME`, lze použít i absolutní cesty. Sběrač zapisuje pevné názvy souborů do zvoleného výstupního adresáře. API soubory pouze čte; pravidelné měření je nutné nastavit samostatně.

## Odložené procesy ##

Od verze 4.3.2 je možné odkládat procesy na běh mimo pracovní dobu. Defaultní konfigurace udává okno 18:00 - 6:00 následujícího dne. Pokud někdo vyžaduje změnu, je potřeba změnit tyto konfigurační klíře.
```properties
# (4.3.2) naplanovani procesu na beh mimo pracovni dobu.
batch.scheduler.startTime=18:00
batch.scheduler.endTime=06:00
```


## Nový klient ##

Abychom dokázali uživatele v pořádku odhlásit, pokud je neaktivní, je v proarcu od verze 4.2.2. nová properta, která definuje maximální dobu session.
```properties
# (4.2.2) tomcat session timeout in seconds
# default value 60 seconds * 15 minute
proarc.sessionTimeout=900
```

Pro přepnutí ze starého do nového klienta je nutné definovat adresu, na které běží nový klient.
```properties
## (4.1.1) Url cesta k novému klientovi
proarc.client.url=https://proarc-master.inovatika.dev/
```

Aby se při každém nasazení nového klienta nepřepsal konfigurační soubor klienta s jazykové mutace, je možné definovat sv0 souboury, které mají přednost před dodávanými soubory. Je proto nutné definovat následující property.
```properties
## (4.2) Cesta k externe referencovanemu configu klienta
proarc.client.path.config=/var/www/proarc.{{organizace}}.cz/stable/assets/shared/globals.js
## (4.2) Cesta k externe referencovanemu lokalizacnimu souboru cs klienta
proarc.client.path.languageCs=/var/www/proarc.{{organizace}}.cz/stable/assets/i18n/cs.json
## (4.2) Cesta k externe referencovanemu lokalizacnimu souboru cs-en klient
proarc.client.path.languageCsEn=/var/www/proarc.{{organizace}}.cz/stable/assets/i18n/cs-en.json
## (4.2) Cesta k externe referencovanemu lokalizacnimu souboru en klient
proarc.client.path.languageEn=/var/www/proarc.{{organizace}}.cz/stable/assets/i18n/en.json
```


## Katalogy s metadaty ##

Při vytváření nových digitálních objektů lze využít existující popisná metadata z různých katalogů.

Seznam ID deklarovaných katalogů oddělených čárkou.
```properties
## Bibliographic metadata catalogs
catalogs=aleph_nkp,rdcz,z3950,oai
```

Seznam ID deklarovaných katalogů oddělených čárkou, ve kterým smí uživatelé upravovat záznamy
```properties
## Bibliographic metadata catalogs, that allow update record
validationCatalogs=aleph_nkp
```

Pro stahování metadat z katalogu lze použít vlastní šablonu. Slouží pro transformaci MARC21 do MODSu.
```properties
## (3.8) Cesta k souboru marc21slim2mods.custom.xsl pro custom transformacni sablonu z MARC21 do MODS
## (3.8) Pokud neni pouzito, pouziva se defualtni sablona ProArcu
catalogs.customTemplate.path=${proarc.home}/marc21slim2mods.custom.xsl
```

Deklarace daného katalogu je prefixovaná pomocí `catalog.<ID>`. Názvy katalogů (parametr `name`) se zobrazí uživateli.

#### Registr digitalizace ####
```properties
catalog.rdcz.url=http://registrdigitalizace.cz/soapservices
catalog.rdcz.name=registrdigitalizace.cz
catalog.rdcz.user=
catalog.rdcz.password=
catalog.rdcz.type=DigitizationRegistryCatalog
# (2.0) fields - seznam všech možných polí: barcode, ccnb, isbn, issn, signature, title
catalog.rdcz.fields=isbn
# (2.0) title - změna názvu pole v UI
catalog.rdcz.field.isbn.title=International Standard Book Number
```

#### Aleph - XServer ####

Pozn: Pro Xserver NKP platí, že je potřeba mít povolený přístup na straně NKP pro server, ze kterého se přistupuje.

```properties
# Aleph NKP
catalog.aleph_nkp.url=http://aleph.nkp.cz/X?base=nkc
catalog.aleph_nkp.name=Aleph NKP
catalog.aleph_nkp.type=AlephXServer
```
Volitelné rozšíření katalogu s vlastním definováním polí:

```properties
# (3.4)
catalog.aleph_nkp.fields=bar, cnb, ssn, sbn, sg, sig
catalog.aleph_nkp.field.sig.query=sig
catalog.aleph_nkp.field.sig.title=Signatura
catalog.aleph_nkp.field.bar.query=bar
catalog.aleph_nkp.field.bar.title=\u010C\u00E1rov\u00FD k\u00F3d
catalog.aleph_nkp.field.cnb.query=cnb
catalog.aleph_nkp.field.cnb.title=CCNB
catalog.aleph_nkp.field.ssn.query=ssn
catalog.aleph_nkp.field.ssn.title=ISSN
catalog.aleph_nkp.field.sbn.query=sbn
catalog.aleph_nkp.field.sbn.title=ISBN
catalog.aleph_nkp.field.sg.query=sg
catalog.aleph_nkp.field.sg.title=Zkr\u00E1cen\u00E1 signatura
```

Poslední pole "Zkrácená signatura" (sg) označuje: 

> část signatury bez prefixu označujícího lokaci podle formátu a bez části označující doplňky jako pořadí dílů, rozmezí let atd., které jsou za ní - napřl 1. díl publikace: 2-1250.175,1 - zkrácená sig. 1250.175. Příklad celé signatury 2-1300.905, zkrácená pouze 1300.905. Umožňuje vyhledání tam, kde lokaci neznáme. Úplný přehled lokací je uveden v příloze číslo 2 směrnice Sm NŘ 01/2015 Doplňování a zpracování fondu na intranetu.



#### Aleph - Z39.50 ####
```properties
# Z39.50
# <port> is mandatory!
catalog.z3950.url=<hostname>:<port>
catalog.z3950.base=DATABASE_ID
catalog.z3950.name=Z39.50 Catalog
catalog.z3950.type=Z3950Catalog
# recordCharset is optional; use in case the server returns records with unexpected charset
# http://docs.oracle.com/javase/6/docs/api/java/nio/charset/Charset.html
#catalog.z3950.recordCharset=UTF-8

# fields - seznam polí zobrazených uživateli v daném pořadí
catalog.z3950.fields=issn, isbn
# query - RPN dotaz poslaný Aleph serveru. %s je nahrazeno hledaným textem
#         viz. http://www.indexdata.com/zebra/doc/querymodel-rpn.html
catalog.z3950.field.issn.query=@attrset bib-1 @attr 1=8 "%s"
## (2.0) title - název pole zobrazený v UI
catalog.z3950.field.issn.title=International Standard Serial Number
catalog.z3950.field.isbn.query=@attrset bib-1 @attr 1=7 "%s"
```

#### OAI ####
OAI katalog umožňuje převzít popisná metadata pomocí protokolu [OAIPMH](http://www.openarchives.org/OAI/openarchivesprotocol.html).
```properties
# (2.1) povinné URL OAI serveru
catalog.oai.url=http://arXiv.org/oai2
# (2.1) povinné označení katalogu
catalog.oai.type=OAICatalog
# (2.1) název katalogu zobrazený uživateli
catalog.oai.name=OAI Katalog
# (2.1) povinný OAI metadata prefix pro data ve formátu http://www.loc.gov/standards/marcxml/schema/MARC21slim.xsd
catalog.oai.metadataPrefix=marc21
# (2.1) nepovinný prefix identifikátoru, který se přidá před hodnotu vyplněnou uživatelem
catalog.oai.identifierPrefix=oai:arXiv.org:
# (2.1) povolená pole: id
catalog.oai.fields=id
# (2.1) název pole zobrazený uživateli
catalog.oai.field.id.title=Identifikátor
# (4.2.1) Typ katalogu, ktery aktualizuje zaznamy (mozne hodnoty VERBIS, ALEPH_XML)
catalog.oai.updateType=type
# (4.1.0) Potrebne pro autentizaci pri editaci
catalog.oai.authorizationUrl=http://arXiv.org/oai2/token
# (4.1.0) Potrebne pro autentizaci pri editaci zaznamu v katalogu, jinak nechat prazdne
catalog.oai.username=OaiUser
# (4.1.0) Potrebne pro autentizaci pri editaci zaznamu v katalogu, jinak nechat prazdne
catalog.oai.password=OaiUserPassword
# (4.1.0) Potrebne pro editaci zaznamu v katalogu, jinak nechat prazdne
catalog.oai.updateRecordUrl=http://arXiv.org/oai2/updateBulk
# (4.1.0) Potrebne pouze pro editaci zaznamu v katalogu, pole kam se pise uuid a info o zdigitalizovani
catalog.oai.recordField=856
#(4.1.0) Potrebne pouze pro editaci zaznamu v katalogu, podpole kam se pise identifikator aplikace
catalog.oai.recordSubfieldAppIdentifier=x
#(4.1.0) Potrebne pouze pro editaci zaznamu v katalogu, podpole kam se pise identifikator objektu
catalog.oai.recordSubfieldObjectIdentifier=y
#(4.1.0) Potrebne pouze pro editaci zaznamu v katalogu, podpole kam se pise info o zdigitalizovani
catalog.oai.recordSubfieldDigitalizated=d
```

Od verze 4.1.0 katalog OAI podporuje update zdrojoveho zaznamu v katalogu - uuid zdigitalizovaneho objektu v Krameriovi. Zatim udelana podpora pro Katalogy Verbis. Nicméně je připraveno rozhraní pro podporu i u dalších typů katalogů.

#### ALMA ####
ALMA katalog umožňuje převzít popisná metadata pomocí z api-eu.hosted.exlibrisgroup.com.
```properties
# (3.7.2) povinné URL serveru
catalog.alma_uk.url=https://api-eu.hosted.exlibrisgroup.com/almaws/v1/bibs
# (3.7.2) povinné APIKEY pro přístup k datům
catalog.alma_uk.apikey=
# (3.7.2) název katalogu zobrazený uživateli
catalog.alma_uk.name=Alma
# (3.7.2) povinné označení katalogu
catalog.alma_uk.type=ALMA
# (3.7.2) kódování dat
catalog.alma_uk.recordCharset=UTF-8
# (3.7.2) seznam polí, ve kterých se hledá
catalog.alma_uk.fields=mms_id
# (3.7.2) title - název pole zobrazený uživateli
catalog.alma_uk.field.mms_id.title=ID
```

## Update záznamů v katalogu ##
Od verze 4.1.0 je podporována změna v katalogu od společnosti Verbis, od verze 4.2.1 je podporována změna v Alephu pomocí XML souboru.

### Verbis katalog ###
Pro upravu v katalogu Vebris je nutné doplnit do konfigurace katalogu následující:

``` properties
# (4.2.1) Typ katalogu, ktery aktualizuje zaznamy (mozne hodnoty VERBIS, ALEPH_XML)
catalog.oai.updateType=VERBIS
# (4.1.0) url, ze ktere se ziska token pro autentizaci
catalog.oai.authorizationUrl=https://{katalog}/oauth/token
# (4.1.0) jméno uživatele, který se oprávněn měnit data
catalog.oai.username=FIXME
# (4.1.0) heslo uživatele, který se oprávněn měnit data
catalog.oai.password=FIXME
# (4.1.0) url, které přijímá změnu metadat
catalog.oai.updateRecordUrl=https://{katalog}/api/records/fields/bulkedit/complex
# (4.1.0) pole, který se bude měnit, zapisuje se uuid a info o zdigitalizovaném dokumentu
catalog.oai.recordField=856
# (4.1.0) podpole kam se pise identifikator aplikace
catalog.oai.recordSubfieldAppIdentifier=x
# (4.1.0) podpole kam se pise identifikator objektu
catalog.oai.recordSubfieldObjectIdentifier=y
# (4.1.0) podpole kam se pise info o zdigitalizovani
catalog.oai.recordSubfieldDigitalizated=d
```

Vzhledem k tomu, že Verbis katalog komunikuje pomocí OAI, je ukázka i součístí OAI konfigurace katalogu.

### Aleph XML katalog ###
Pro upravu v katalogu Aleph je zatím podporována změna pomocí XML souboru. Do konfigu je nutné doplnit:

``` properties
# (4.2.1) Typ katalogu, ktery aktualizuje zaznamy (mozne hodnoty VERBIS, ALEPH_XML)
# catalog.aleph_nkp.updateType=ALEPH_XML
# (4.2.1) Cesta do Alephu, odkud si Crowler Alephu sam stahuje data
# catalog.aleph_nkp.catalogDirectory=/data/aleph/
# (4.2.1) Odkaz, kde je zverejneno (aplikace doplni nakonec pid objektu)
# catalog.aleph_nkp.catalogUrlLink=http://digitalniknihovna.cz/nkp/view/
# (4.2.1) Delka báze Alephu, ktere je na zacatku pole 001, defaultni hodnota je 0
# catalog.aleph_nkp.baseLenght=5
# (4.2.1) Delka sysna Alephu, ktere je na konci pole 001, defaultni hodnota je 0, pokud se nema kontrolovat delka sysna pouzit hodnotu -1
# catalog.aleph_nkp.sysnoLenght=9
# (4.2.4) Kontrola před upravenim zaznamu (vytvořením souboru), že sysno existuje v katalogu a zda již u sebe má hodnotu o zdigitalizování, defaultni hodnota false
# catalog.aleph_nkp.checkSysnoBeforeUpdate=true
# (4.2.4) Proti jakemu poli me ma hledat sysno, jedna z hodnot v elementu catalog.aleph_nkp.fields
# catalog.aleph_nkp.defaultSearchField=sys
```

Tento druh exportu je podporován u katalogů Aleph, komunikující pomocí X serveru nebo pomocí Z39.50.



# Import #
K nastavení importů je nutné nastavit import skenů a importní profily. Kromě toho, je možné nastavit několik dalších věcí.

Nejprve je nutné vybrat, zda se importují strany (starší nastavení) nebo Ndk strany dle standardu NDK.
Od verze 3.5.15 je doporučeno importovat jako NDK strany.
```properties
# The model ID of new pages created with the batch import.
# Supported values: model:page and model:ndkpage
import.page.modelId=model:ndkpage
```
Pokud chtete v jiných profilech (např. Staré tisky) využívat stále pro import model strana, je nutné v konfiguračním souboru daného profilu přenastavit tuto hodnotu na požadovaný model.

Pro import je také možné nastavit, zda se u modelů zobrazuje pouze název souboru nebo název včetně cesty k danému souboru.
```properties
# Moznost zvolit, zda se ma do ATM zapisovat jen nazev souboru (v tom pripade zvolit moznost - false)
# nebo nazev vcetne cesty (zvolit moznost true)
# Pokud neni nic vyplnene, pouziva se jen nazev souboru.
import.page.path=false
```

Po úspěšném importu je možné nastavit, aby se automaticky mazala složka proarc_import. Toho se docílí tím, že se do konfiguračního souboru jednotlivých importních profilů přidá položka 
```import.delete_package=true```
Defaultní hodnota je na false, tedy se složky nesmažou.

## Import skenů ##
Import v základním nastavení předpokládá skeny ve formátu TIFF. Z těchto skenů se vytváří kopie, jejichž parametry lze nastavit v následujících odstavcích.

### Kopie JPEG ###
Metoda použitá pro zmenšování obrázků. Metodu lze nastavit pro náhled i ikonu zvlášť viz. níže.
```properties
# Algorithm to scale an image with java.image.
# Supported values:
#   AREA_AVERAGING, BICUBIC_STEPPED, BILINEAR, BICUBIC, BILINEAR_STEPPED,
#   NEAREST_NEIGHBOR, NEAREST_NEIGHBOR_STEPPED, REPLICATE
import.image.java.scalingMethod=BICUBIC_STEPPED
```

Parametry pro vytvoření náhledu z původního skenu / pdf
```properties
## PREVIEW datastream
# max width to scale origin scan
#import.image.preview.maxWidth=
# max height to scale origin scan
import.image.preview.maxHeight=1000
# Algorithm to scale an image.
import.image.preview.java.scalingMethod=${import.image.java.scalingMethod}
```

Parametry pro vytvoření ikony z původního skenu / pdf
```properties
## THUMBNAIL datastream
# max width to scale origin scan
import.image.thumbnail.maxWidth=120
# max height to scale origin scan
import.image.thumbnail.maxHeight=128
# Algorithm to scale an image.
import.image.thumbnail.java.scalingMethod=${import.image.java.scalingMethod}
```

Konverze do formátu JPEG probíhají ve výchozím nastavení interním nástrojem ProArc-u. Je možné definovat vlastní externí nástroj pro konverzi. Pro nastavení je třeba do `proarc.cfg` přidat:

```properties
import.tiff_to_jpg_convertor.processor=conv_jpg_tiff

processor.conv_jpg_tiff.type=gm
processor.conv_jpg_tiff.exec=gm
processor.conv_jpg_tiff.arg=convert
processor.conv_jpg_tiff.timeout=600000
```
(ukázka je pro nástroj GraphicsMagick, instalace je popsána  [zde](#jpg-small))

### Kopie JPEG2000 ###
Parametry pro načtení externě připravených kopií skenu ve formátu JPEG2000 pro standard NDK.
```properties
# (2.0) Koncovka archivní kopie.
import.ndk_archival.file.suffix=.ac.jp2
# (2.0) Koncovka uživatelské kopie.
import.ndk_user.file.suffix=.uc.jp2
```

Pro generování kopií ve formátu JPEG2000, lze použít externí aplikaci [Kakadu](http://kakadusoftware.com) doporučenou NDK (i s parametry) pro převod TIFF/JP2.
```properties
# (2.0) ID profilu externího procesu pro vytvoření archivní kopie.
import.ndk_archival.processor=kdu_ac
# (2.0) ID profilu externího procesu pro vytvoření uživatelské kopie.
import.ndk_user.processor=kdu_uc
```

Profily externího procesu lze definovat následovně:
```properties
KDU_HOME=<KAKADU_HOME>
KDU_EXEC=${KDU_HOME}/kdu_compress
KDU_LIBPATH=${KDU_HOME}/lib

## Ukázka nastavení pro archivní kopii dle NDK.
# (2.0) Plná cesta spustitelného externího procesu.
processor.kdu_ac.exec=${KDU_EXEC}
# (2.0) Plná cesta k adresáři s knihovnami kdu. Nepovinné, pokud jsou knihovny dostupné pro tomcat.
processor.kdu_ac.environment.LD_LIBRARY_PATH=${KDU_LIBPATH}
# (2.0) Typ procesu.
processor.kdu_ac.type=kdu_compress
# (2.0) Parametry externího procesu.
processor.kdu_ac.arg=-quiet
processor.kdu_ac.arg=Cblk\={64\,64}
processor.kdu_ac.arg=Corder\=RPCL
processor.kdu_ac.arg=Stiles\={4096\,4096}
processor.kdu_ac.arg=Cprecincts\={256\,256}\,{256\,256}\,{128\,128}
processor.kdu_ac.arg=ORGtparts\=R
processor.kdu_ac.arg=Creversible\=yes
processor.kdu_ac.arg=Clayers\=1
processor.kdu_ac.arg=Clevels\=5
processor.kdu_ac.arg=Cmodes\={BYPASS}
processor.kdu_ac.arg=Cuse_sop\=yes
processor.kdu_ac.arg=Cuse_eph\=yes

## Podobně se konfiguruje profil pro uživatelskou kopii.
processor.kdu_uc.exec=${KDU_EXEC}
processor.kdu_uc.environment.LD_LIBRARY_PATH=${KDU_LIBPATH}
processor.kdu_uc.type=kdu_compress
...

Při testech na platformě Windows se výjimečně stávalo, že proces `kdu_compress.exe` náhodně zamrzl nebo skončil předčasně. Proto byly přidány následující parametry:
```properties
# (2.0) Maximální očekávaná doba běhu procesu v ms; 0 - znamená že se čeká věčně; standardně se čeká 2 min.
processor.<id>.timeout=120000
# (2.0) počet pokusů opětovného spuštění procesu, pokud skončil neočekávaně; standardně 0
processor.<id>.retry=1
```

### Konverze vstupních obrazových dat bez originálu TIFF ###
Následující možnosti Lze použít v případě kdy chybí původní skeny ve formátu TIFF. Vstupní formát se převede na TIFF a ten se následně zpracuje podle NDK pravidel a [nastavení](#kopie-jpeg2000). Vstupní formát *není* součástí importu a do systému se *neuloží*.

#### JPG small ####
Pro konverzi lze použít nástroj [GraphicsMagick](http://www.graphicsmagick.org/download.html#download-sites).

Nástroj je třeba zkompilovat pomocí GNU make:

```properties
#je možné že budou chybět některé knihovny - následující příkaz provede jejich instalaci na CentOS
yum install libpng libjpeg libpng-devel libjpeg-devel ghostscript libtiff libtiff-devel freetype freetype-devel jasper jasper-devel -y

./configure
make install
```

Do **proarc.cfg** přidáme:

```properties
# (3.4)
import.jpg_small_convertor.processor=conv_sjpg

processor.conv_sjpg.type=gm
processor.conv_sjpg.exec=gm
processor.conv_sjpg.arg=convert
processor.conv_sjpg.arg=-compress
processor.conv_sjpg.arg=none
```

#### JPG large ####
Pro konverzi lze použít nástroj [VIPS](http://www.vips.ecs.soton.ac.uk/index.php?title=Supported).


```properties
#je možné že budou chybět některé knihovny - následující příkaz provede jejich instalaci na CentOS
yum install glib2-devel libexif-devel -y

./configure
make
make install
```

Do **proarc.cfg** přidáme:

```properties
# (3.4)
import.jpg_large_convertor.processor=conv_ljpg

processor.conv_ljpg.type=batch_image_convert
processor.conv_ljpg.exec=batch_image_convert
processor.conv_ljpg.arg=tiff
```

#### JP2000 ####

Pro konverzi je možné použít nástroj Kakadu - základní konfigurace je popsána [výše](#kopie-jpeg2000).

Do **proarc.cfg** přidáme:

```properties
# (3.4)
import.jp2_convertor.processor=conv_jp2

processor.conv_jp2.type=kdu_expand
processor.conv_jp2.exec=kdu_expand
```

## Import pdf ##
Soubory pdf se do aplikace nahrávají přímo z prohlížeče s odkazem na lokální uložiště pracovní stanice. Po importu skenu je možné vygenerovat k pdf souboru jeho pdfA soubor. Pro takovou konverzi je nutné mít nainstalovaný a spustitelný nástroj [Pdf2Archive](https://github.com/matteosecli/pdf2archive). V souboru pdf2archive je nutné přepsat hodnoty na `-dPDFA=2`a upravit cestu k validačnímu nástoroji veraPDF (pdf2Archive používá jen relativní cestu, ProArc při volání pdf2archive používá absolutní cestu). Dále je nutné doplnit do konfigurac následující konfiguraci.

```propertis
# (4.2.1) ID procesu, ktery generuje z pdf soubor pdfa
#generate.pdfA.processor=generatePdfA
# (4.2.1) Umístění spustitelného souboru, který má konverzi na starost
processor.generatePdfA.exec=/opt/pdf2archive/pdf2archive
# (4.2.1) Parametry procesu (aplikace doplní na posledni 2 mista vstupni a vystupni soubor konverze)
#processor.generatePdfA.arg=--validate
```


## Importní profily ##

Importní profily od verze 2.1 umožňují spustit dávkový import se samostatnou konfigurací. Profily se aktivují přidáním  identifikátoru do `import.profiles`
```properties
# (2.1) seznam identifikátorů profilů
import.profiles=profile.name, profile.name2
```
Přednastavený základní profil je `profile.default` a obsahuje vše co je definováno v souboru `proarc.cfg`. Každý profil má název a krátký popis.

```properties
# (2.1) název profilu
profile.name.label=Default
# (2.1) popis profilu
profile.name.description=Default profile
# (2.1) cesta k souboru s definicí profilu. Syntaxe podle URI. Cesta může být absolutní nebo relativní k proarc.cfg
profile.name.file=profile-name.cfg
```
Definice ostatních profilů jsou uloženy v samostatných souborech.

### Staré tisky ###
Ukázka definice profilu pro staré tisky. Do `proarc.cfg` přidat
```properties
import.profiles=profile.default, profile.oldprint
profile.oldprint.label=Staré tisky
profile.oldprint.description=Profil pro staré tisky. Nevyžaduje OCR ani ALTO.
profile.oldprint.file=profile.oldprint.cfg
```
V souboru `profile.oldprint.cfg`
```properties
# model ID stránek starých tisků
import.page.modelId=model:oldprintpage
import.requiredDatastreamId=NDK_ARCHIVAL, NDK_USER
import.text_ocr.file.suffix=.txt
import.text_ocr.file.charset=UTF-8
import.alto.file.suffix=.xml
# ... a další nastavení jako obvykle ...
```

Pro staré tisky je nutné aktivovat také příslušný [plugin](#plugin-star%C3%A9-tisky).

### NDK import ###

Od verze 4.1.1 ProArc podporuje import NDK balíčků. 
Aby vše fungovalo správě je potřeba přidat mezi importní profily hodnotu: `profile.default_ndk_import` a mít nastavené KAKADU pro převod z JP2 na TIF pomocí `kdu_expand`. Konfigurace je [zde](https://github.com/proarc/proarc/wiki/Konfigurace#jp2000). 


### Zvuk import ###
Ukázka definice profilu pro import yvukových dokumentů. Do `proarc.cfg` přidat
```properties
profile.soundrecording_import.label=Zvukove nahravky
profile.soundrecording_import.description= Profil pro zvukové dokumenty.
profile.soundrecording_import.file=profile.soundrecording.cfg
```

V souboru `profile.soundrecording.cfg` je komletní definice nového importu. Ukázka tohoto dokumentu je přebrána z Národního Muzea. 
```
import.requiredDatastreamId=NDK_AUDIO_ARCHIVAL, NDK_AUDIO_USER
import.ndkaudiopage.modelId=model:ndkaudiopage
import.page.modelId=model:page
import.ndk_audio_archival.file.suffix=.wav
import.ndk_audio_user.file.suffix=.mp3
# (4.1) import.ndk_audio_source.file.suffix=.sa.wav
import.ndk_archival.file.suffix=.mc.jp2
import.ndk_user.file.suffix=.uc.jp2
import.alto.file.suffix=.xml
import.alto.file.version=3.0
import.text_ocr.file.suffix=.txt
import.create.models_hierarchy=true
```
Pokud chcete vytvářet usercopy (.uc.jp2) a mastercopy (.mc.jp2) až v ProArcu, je nutné do souboru `profile.soundrecording.cfg` definovat parametry pro kakadu, obdobně jako to je v souboru `proarc.cfg`

U zvukových dokumentů je možné využít funkcionality automatického vytváření hierarchie objektů. Pro její aktivaci se musí do souboru `profile.soundrecording.cfg` přidat řádka import.create.models_hierarchy=true (defualtně je hodnota false).

Pro zvukové dokumenty je nutné aktivovat také příslušný [plugin](#plugin-ndkAudio).

#### Automatická struktura ####
Automaticky vytvořená hierarchie se zakládá na pojmenování souborů. Automatická hierarchie funguje pouze u wav a mp3 souborů. Pro vytvoření je nutné, aby soubor obsahoval číselný kód (například 01-02-03), který je těsně před příponou souboru. 

Číselný kód pro 01-02-03.wav znamená 01 = číslo desky, 02 = číslo skladby, 03 = část skladby. Číselný kód musí obsahovat 6 číslic oddělených pomlčkou vždy po dvou znacích.

Soubory
```
01-01-01.wav
01-01-02.wav
01-02-01.wav
01-02-02.wav
01-02-03.wav
```
Vytvoří následující strukturu:
```
Zvukový dokument (na který se struktura napojuje)
├── Skladba 01
│   ├── Část skladby 01
│   │   └── Zvuková nahrávka
│   └── Část skladby 02
│       └── Zvuková nahrávka
└── Skladba 02
    ├── Část skladby 01
    │   └── Zvuková nahrávka
    ├── Část skladby 02
    │   └── Zvuková nahrávka
    └── Část skladby 03
        └── Zvuková nahrávka
```


### Kramerius reimport ###
Ukázka definice profilu pro import kramerius exportů. Do `proarc.cfg` přidat
Pro import modelů K4:
```properties
# profile.default_kramerius_import is an ID of the default kramerius import profile
# that is based on proarc.cfg
profile.default_kramerius_import.label=Kramerius
profile.default_kramerius_import.description=Kramerius  import profile
```
Pro import modelů NDK monografie:
```properties
# profile.ndk_monograph_kramerius_import is an ID of the NDK monografie import profile
# that is based on proarc.cfg
profile.ndk_monograph_kramerius_import.label=Kramerius NDK Monografie
profile.ndk_monograph_kramerius_import.description= Profil pro Kramerius NDK Monografii
```
Pro import modelů NDK Periodika:
```properties
# profile.ndk_periodical_kramerius_import is an ID of the NDK Periodikum import profile
# that is based on proarc.cfg
profile.ndk_periodical_kramerius_import.label=Kramerius NDK Periodikum
profile.ndk_periodical_kramerius_import.description= Profil pro Kramerius NDK Periodikum
```

A mezi `import.profiles` je nutné doplnit příslušnou hodnotu `default_kramerius_import, ndk_monograph_kramerius_import, ndk_periodical_kramerius_import`

#### Import foxml s odkazy na imageserver ####
V případě, že foxml obsahují odkazy na imageserver je nutné pro importní profil vytvořit speciální importní soubor.
V takovém případě je nutné disk imageserveru přímo připojit k serveru proarcu a dovolit uživateli, pod kterým apliakce běží, aby mohl z tohoto adresáře číst. 

Je nutné nastavit cesty (nahrazuje se část cesty imageserveru za cestu připojeného disku imageserveru.
```properties
## (3.8.1) Konfigurace pro foxml import s odkazy na imageserver (disk imageserveru musi byt propojeny k proarcu)
## (3.8.1) Cesta imageserveru, ktera se ma nahradit
import.foxml.imageServer.path=https:image.cz/path/
## (3.8.1) Cesta do slozky, kde je disk imageserveru namontovany
import.foxml.folder.path=/data/imageserver/
```

Nakonec je nutné nakonfigurovat [Konverze vstupních obrazových dat bez originálu TIFF](#konverze-vstupn%C3%ADch-obrazov%C3%BDch-dat-bez-origin%C3%A1lu-tiff) pro převod z jpg (jpeg) na tiff.

### Generování ALTO a OCR souborů ###
Od verze 4.3.1 je k dispozici importní profil, který jen vygeneruje v importní složce ALTO a OCR soubory. Pro zaktivnění je potřeba mezi importní profily přidat hodnotu `profile.generate`.

Nastavení toho profilu je možné měnit, ale není potřeba. Již v defaultním konfigu jsou všechny parametry připraveny.

```properties
# profile.generate is an ID of the default import profile to generate OCR and ALTO
# that is based on proarc.cfg
profile.generate.label=Generovat OCR a Alto
profile.generate.description=Profil pouze vygeneruje soubory ALTO a OCR
```

Samozřejmě je k tomuto potřeba mít nakonfigurované PERO OCR viz tento [bod](https://github.com/proarc/proarc/wiki/Konfigurace#pero).

### Doplnění/Nahrazování datastreamů ###

Je podporováno od verze 4.1.0. Do konfigurace je nutné doplnit nový importní profil a definovat jeho popisek, název a cestu k jeho konfiguračnímu souboru. V konfiguračním souboru je nutné definovat převod pomocí kakadu (z tiffu na jp2 pro User i Master Copy) a koncovky souborů tak jako v hlavním konfiguračním souboru.

``` properties
profile.replace_stream_import.label=Add/Replace datastream
profile.replace_stream_import.description=Add/Replace datastream import profile
profile.replace_stream_import.file=profile.replace_stream_import.cfg
```

Do zapnutých importních profilů je nutné doplnit profil `profile.replace_stream_import`.

## Automatizace importu ##

V konfiguračním souboru `proarc.cfg` je možné nastavit automatické spouštění importních procesů v určenou dobu. Konfigurace musí obsahovat definici skenerů a seznam povolených profilů pro provedení importu.

V `proarc.cfg` je třeba nastavit skenery (kde **`uuid` musí odpovídat UUID již založeného skeneru** v ProArc-u), které budou v rámci automatického importu rozpoznávány.

Příklad nastavení 2 skenerů:
```properties
job.devices=supra, atiz

job.device.supra.dirname=supraScan
job.device.supra.uuid=device:1111111

job.device.atiz.dirname=atiz
job.device.atiz.uuid=device:2222222
```

Dále je třeba specifikovat samotnou automatickou úlohu:

```properties
job.list=batch1

job.batch1.type=BatchImportJob
job.batch1.schedule=0 0 0 * * ?
job.batch1.path=.proarc/users/autoimport
job.batch1.profiles=default, oldprint
```

kde:
- `type`

určuje typ automatické úlohy, pro import je typ `BatchImportJob`
- `schedule` 

určuje dobu a interval spuštění úlohy (syntaxe je podobná CRON-u, pouze první pozice označuje vteřiny, nikoli minuty - viz [dokumentace](http://www.quartz-scheduler.org/documentation/quartz-2.x/tutorials/crontrigger.html))
- `path`

určuje relativní cestu importního adresáře z pracovního adresáře aplikačního serveru

- `profiles`

určuje seznam povolených importních profilů, **jména musí odpovídat tagům jednotlivých importních profilů** v `import.profiles`

Adresářová struktura pro automatické importy vypadá následovně:
```
path 1. jobu
├── dirname 1. skeneru
│   ├── 1. položka profiles 1. jobu
│   │   └── složka se skeny A
│   └── 2. položka profiles 1. jobu
└── dirname 2. skeneru
    ├── 1. položka profiles 1. jobu
    │   ├── složka se skeny B
    │   ├── složka se skeny C
    │   └── složka se skeny D
    └── 2. položka profiles 1. jobu
```

Uživatel provádí "výběr" skeneru a importního profilu umístěním složky se skeny do výše zmíněné stromové struktury.
(skenům je nastaven importní profil a skener podle adresářů ve kterých jsou umístěny)

## Pluginy ##

Funkcionalitu systému lze ovlivnit aktivací pluginů. Pluginy přidávají do systému
nové typy digitálních objektů. Pořadí pluginů ovlivní pořadí seznamu dostupných typů objektů v UI.
Nastavení v `proarc.cfg`:

```properties
# seznam aktivních ID pluginů
digobject.plugins=ndk, k4
```

[Dostupné pluginy](https://github.com/proarc/proarc/wiki/Modely):

### Plugin NDK ###
Plugin s id `ndk` je určen pro zpracování dat podle standardu NDK.

### Plugin K4 ###
Plugin s id `k4` je určen pro zpracování dat podle formátu, který používal Kramerius před standardem NDK.

### Plugin staré tisky ###
Plugin s id `oldprint` je určen pro zpracování starých tisků.

### Plugin elektronické dokumenty ###
Plugin s id `bdm` je určen pro zpracování born-digital materiálů.

### Plugin DESA ###
Pluginy s id `desa-der` a `desa-des` aktivují podporu dokumentů určených pro úložiště DESA.

### Plugin ndkAudio ###
Pluginy s id `ndkAudio` je určen pro zpracování zvukových dokumentů.

### Plugin collectionOfClippings ###
Pluginy s id `collectionOfClippings` je určen pro zpracování výstřižků.

### Plugin graphic ###
Pluginy s id `graphic` je určen pro zpracování grafik.

## OCR ##

Při importu skenů lze k nově vytvářeným digitálním objektům přiřadit předem připravené OCR jako neformátovaný text nebo [ALTO](http://www.loc.gov/alto). Pro správné spárování skenu a OCR je potřeba dodržet formát `<název_skenu>.tif` a `<název_skenu>.<ocr_koncovka>`, kde koncovka OCR je konfigurovatelná.
```properties
# Koncovka pro textový obsah.
import.text_ocr.file.suffix=.ocr.txt
# (2.0) Koncovka pro obsah s ALTO.
import.alto.file.suffix=.ocr.xml
```

Pokud předem připravené OCR je v jiném kódování než UTF-8, je potřeba změnit následující parametr. Do úložiště je OCR uloženo vždy v kódování UTF-8. Popis možných hodnot na [zde](http://docs.oracle.com/javase/6/docs/api/java/nio/charset/Charset.html).
```properties
import.text_ocr.file.charset=UTF-8
```

## PERO ##

Od verze 4.3.1 ProArc dovoluje přegenerovat ALTO a OCR pro již existující strany v Uložišti. Je k tomu potřeba do souboru proarc.cfg při dat následující blok konfigurace. Již se neuvyužívá script, jako ve starších verzích.

```properties
# (4.3.1) Generator OCR
import.ocr_generator.processor=peroCmd
processor.peroCmd.key=*****
processor.peroCmd.timeout={{timeout}} - optional (default 10 minus, hodnota je udavana v ms)
processor.peroCmd.url={{url}} - optional (default https://pero-ocr.fit.vutbr.cz/api/)
```


## URN:NBN ##

Pro tvorbu NDK balíčků je nutné získávat identifikátory URN:NBN. Identifikátory přiděluje služba [CZIDLO](https://resolver.nkp.cz), kde se producent balíčků zaregistruje.
```properties
# (2.0) Čárkou oddělený seznam profilů.
urnnbn.resolvers=knav, knav-test

# (2.0) ID registrátora
urnnbn.resolver.knav.registrar=aba007
# (2.0) Nepovinné ID archivátora.
urnnbn.resolver.knav.archiver=18
# (2.0) Uživatelský popis profilu.
urnnbn.resolver.knav.title=KNAV
# (2.0-4.0.x) URL kde běží služba resolveru.
urnnbn.resolver.knav.url=https://resolver-test.nkp.cz/api/v3
# (4.1.0) URL kde běží služba resolveru.
urnnbn.resolver.knav.url=https://resolver-test.nkp.cz/api/v4
# (2.0) Uživatelské jméno pro přihlášení k resolveru.
urnnbn.resolver.knav.user=<username>
# (2.0) Heslo pro přihlášení k resolveru.
urnnbn.resolver.knav.passwd=***

# (2.0) ID registrátora
urnnbn.resolver.knav-test.registrar=aba007
# (2.0) Nepovinné ID archivátora.
urnnbn.resolver.knav-test.archiver=18
# (2.0) Uživatelský popis profilu.
urnnbn.resolver.knav-test.title=KNAV Test
# (2.0-4.0.x) URL kde běží služba resolveru.
urnnbn.resolver.knav-test.url=https://resolver-test.nkp.cz/api/v3
# (4.1.0) URL kde běží služba resolveru.
urnnbn.resolver.knav-test.url=https://resolver-test.nkp.cz/api/v4
# (2.0) Uživatelské jméno pro přihlášení k resolveru.
urnnbn.resolver.knav-test.user=<username>
# (2.0) Heslo pro přihlášení k resolveru.
urnnbn.resolver.knav-test.passwd=***

```

## Exporty ##

### Souborová oprávnění exportů ###

Od verze **5.0.17** lze v souboru `$PROARC_HOME/proarc.cfg` nastavit POSIX oprávnění exportovaných adresářů a souborů. Nastavení souvisí s [issue #1948](https://github.com/proarc/proarc/issues/1948).

| Parametr | Výchozí hodnota | Význam |
| --- | --- | --- |
| `export.permissions.directory` | `755` (`rwxr-xr-x`) | Oprávnění adresářů exportního balíčku včetně jeho kořenového adresáře. |
| `export.permissions.file` | `644` (`rw-r--r--`) | Oprávnění souborů uvnitř exportního balíčku. |

Pokud parametry neuvedete, zůstává zachováno dosavadní chování: adresáře mají oprávnění `755` a soubory `644`. Každý parametr lze změnit samostatně; neuvedený parametr si ponechá výchozí hodnotu.

Pro umožnění zápisu členům skupiny nastavte:

```properties
export.permissions.directory=775
export.permissions.file=664
```

Vlastník i skupina pak mohou soubory číst a upravovat a v adresářích vytvářet a odstraňovat položky. Ostatním zůstává čtení souborů a čtení a průchod adresáři. Pro přístup pouze vlastníka a skupiny lze použít `770` pro adresáře a `660` pro soubory.

Hodnota musí obsahovat **přesně tři osmičkové číslice** (`0`–`7`), například `755`, `775` nebo `664`. Zápis `0755`, symbolický zápis `rwxr-xr-x`, prázdná hodnota ani speciální bity (např. `2775` pro setgid) nejsou podporovány. Neplatná hodnota kteréhokoli parametru zablokuje přípravu exportu; chybová zpráva obsahuje název parametru a neplatnou hodnotu.

Oprávnění se nastavují rekurzivně při dokončování exportu, také při přejmenování chybového balíčku na `error_*`. Nastavení používají exporty NDK, archivní, Kramerius/FOXML, CEJSH, Crossref a export datastreamů. Symbolické odkazy se přeskakují. Změna konfigurace zpětně neupravuje již hotové exporty.

Nastavení mění pouze přístupová práva, nikoli vlastníka nebo skupinu. Pro společnou práci musí správce zajistit odpovídající skupinu exportovaných souborů a průchod nadřazenými adresáři. Nadřazené adresáře mimo exportní balíček se tímto nastavením nemění.

### K4 export ###

Při exportu hierarchie digitálních objektů lze nastavit přístup k daným objektům.
```properties
# default access policy used for exported object. Values: policy:private|policy:public|<empty>
export.kramerius4.policy=policy:private
```

### Archive export ###
K archivnímu balíčku ježné připnout půůvodní (source) skeny, které nejsou uloženy do ProArcu, ale aplikační server na danou složku vidí. V takovém případě, je nutné doplnit do konfigurace: 
```properties
# (4.1.0) Povoleni rozsireneho archivniho balicku o nezpracovane soubory
# Mozne hodnoty true nebo false. Pokud zakomentovano je brana hodnota false
export.archive.extended=false

# (4.1.0) Nazev slozky vytvarene v archivnim baliku
export.archive.archivalCopy.folderName=Original_Tif

# (4.1.0) Nazev soubouru, do ktereho se vyplni zprava od uzivatele v pripade, ze skeny nejsou k dipozici
export.archive.noTif.fileName=No_Tif_available.txt

# (4.1.0) Nazev soubouru, do ktereho se vyplni zprava od uzivatele v pripade, v pripade dalsi textove informace
export.archive.addInfo.fileName=Addition_Info.txt
```
Issue, které se k tomuto vztahuje a je v něm popsáno vše je zde: https://github.com/proarc/proarc/issues/1175

### NDK export ###

Pro tvorbu NDK balíčků je nutné doplnit hotnoty NDK_Creator a NDK_Archivist.
```properties
# A name of the subject that creates the package. The sigla recommended.
export.ndk.agent.creator=

# A name of the subject that owns the package. The sigla recommended.
export.ndk.agent.archivist=
```

Pokud chcete do amdSec doplnit eventType Deletion, tak je potřeba povolit generování tohoto elementu
```properties
# (4.1.0) Pokud se ma do AmdSec generovat i informace o smazani puvodnich skenu
# Default value je false
export.ndk.premis.eventType.deletion=true
```

V případě selhání NDK balíčku z důvodu chybějícího URN:NBN se balíček maže, pokud nechcete, aby se mazal, musí se změnit hodnota na *false*

```properties
# Deleting package if URN:NBN is missing
# Supported values are false, true
export.ndk.deletePackageIfUrnNbnIsMissing=false
```

### Crossref/Cejsh export ###

Pro export Crossref/Cejsh je potřeba nakonfigurovat cestu k souboru, který obsahuje [potřebné informace](https://github.com/proarc/proarc/wiki/Cejsh-a-Crossref-export) k těmto exportům. Defaulně je tento prvek konfigurace vypnut, pro zapnutí je nutné do odkomentovat.
```properties
# Cesta k souboru journalsInfo.xml s informacemi pro CROSSREF and CEJSH export.
# export.cejsh_crossref.journals.path=${proarc.home}/journalsInfo.xml
```

### BAGIT export ###
Od API **5.1.8** lze BagIt vytvářet přímo v Javě, včetně velkých souborů. Python ani pomocný skript nejsou pro tento režim potřeba. Podrobný postup, cílové adresáře a přechod ze starších instalací popisuje [administrátorský návod BagIt a CESNET](BagIt-a-CESNET-administratorsky-navod).

```properties
export.bagit.mode=java
export.bagit_post_processor.processor=bagit
# Volitelné cílové adresáře; upravte podle své instalace.
export.bagit.path=/data/proarc/bagit
export.bagitFoxml.path=/data/proarc/bagit-foxml
```

Režimy `external` a `script` zachovávají možnost použít externí nástroje přes `processor.bagit.*`. **Při přechodu nastavte `export.bagit.mode=java` výslovně v `proarc.cfg`:** pokud režim není uveden a v uživatelské konfiguraci zůstane neprázdný `export.bagit.scriptPath`, zvolí se z důvodu kompatibility režim `script`.

Samostatný BagIt zachová ZIPy k předání. U exportu s odesláním do CESNETu se místní ZIPy a `.sums` po úspěšném přenosu odstraní; při čekání nebo chybě zůstanou pro pokračování. Importní složky se zpracovávají v `${proarc.home}/temp/ltpCesnet` a jejich původní data zůstávají zachována.

### Upload Bagit balíku do LTP Cesnetu ###
Od API **5.1.8** probíhá komunikace s CESNET LTP API v2 přímo v Javě. Starý Python klient a spouštěcí skript se nepoužívají.

```properties
export.ltpCesnet.enable=true
export.ltpCesnet.apiUrl=https://ltp.cesnet.cz/api
export.ltpCesnet.groupToken=DOPLNTE_TOKEN_SKUPINY
export.ltpCesnet.catalogId=
export.ltpCesnet.connectTimeout=30000
export.ltpCesnet.readTimeout=300000
export.ltpCesnet.check.enabled=true
export.ltpCesnet.check.schedule=0 0 3 ? * SUN
```

Výchozí stav je `export.ltpCesnet.enable=false`. Aplikační token uživatele se zadává za běhu; server jej uchovává pouze v paměti nejvýše osm hodin. Export a BagIt mohou proběhnout bez tokenu, přenos pak čeká ve stavu `WAITING_CESNET_TOKEN`. Pověřená obsluha může platným tokenem uvolnit **všechny** čekající přenosy.

Podmínky oprávnění, konfiguraci klienta, kontrolu archivace a volitelný zápis do Verbis najdete v [administrátorském návodu](BagIt-a-CESNET-administratorsky-navod). Postup práce popisuje [uživatelský návod s obrázky](BagIt-a-CESNET-uzivatelsky-navod). Oba návody jsou ověřeny proti API 5.1.8 a klientovi 2.5.9.

## Instance Krameria ##

Od verze 4.0-dev (pokud není uveddeno jinak)

K dispozici je [Import do Krameria](https://github.com/proarc/proarc/issues/1432). Není to omězené na jednu instanci krameria, ale na seznam obdobně jako u registrátorů URN:NBn nebo katalogů metadata.

Nejprve je nutné definovat id instancí

```krameriusInstances=local,kramerius5, kramerius7```

Instance local slouží k exportu do uživatelkého adresáře uživatele, ostatní jsou konfiguracemi přímo konkrétních instancí. Aby vše fungovalo, je potřeba mít k serveru ProArcu připojené importní disky Krameria.

Struktura je vždy `krameriusInstance.[id instance].[pole]`

### Lokální instance ###
```krameriusInstance.local.title=Local```

### Nastavení instancí Krameriů ###

```properties
# Název instance (bez předepsaných hodnot)
krameriusInstance.kramerius5.title=Kramerius 5
krameriusInstance.kramerius7.title=Kramerius 7

# Verze krameria 
# rozhodujíjí je první číslo, ostatní se ignoruje
krameriusInstance.kramerius5.version=5.12.1
krameriusInstance.kramerius7.version=7.0.1

# Test x Produkce (hodnoty test, prod)
krameriusInstance.kramerius5.type=prod
krameriusInstance.kramerius7.type=test

# URL adresa, na které běží Kramerius API (musí být přístupné ze serveru ProArcu)
krameriusInstance.kramerius5.url=urladdress
krameriusInstance.kramerius7.url=urladdress

# URL adresa na keycloak, pokud je jiná než na které běží Kramerius API (musí být přístupná ze serveru ProArcu)
krameriusInstance.kramerius7.urlKeycloak=urlAdressKeycloak

# URL adresa pro přihlášení
# Pouze pro verzi 7 - není třeba měnit
krameriusInstance.kramerius7.urlLogin=/auth/realms/kramerius/protocol/openid-connect/token

# URL dotaz ke spuštění Importu
# Odlišný endpoint API pro Kramerius 5 a 7 - není třeba měnit
krameriusInstance.kramerius5.urlParametrizedImportQuery=/search/api/v4.6/processes/?def=parametrizedimport
krameriusInstance.kramerius7.urlParametrizedImportQuery=/search/api/admin/v7.0/processes

# URL dotaz ke spuštění Convert
# Odlišný endpoint API pro Kramerius 5 a 7 - není třeba měnit
# Od verze 4.1.0
krameriusInstance.kramerius5.urlConvertImportQuery=/search/api/v4.6/processes/?def=ndkmets
krameriusInstance.kramerius7.urlConvertImportQuery=/search/api/admin/v7.0/processes

# URL dotaz ke zjištění stavu procesu
# Odlišný endpoint API pro Kramerius 5 a 7 - není třeba měnit
krameriusInstance.kramerius5.urlStateQuery=/search/api/v4.6/processes?uuid=
krameriusInstance.kramerius7.urlStateQuery=/search/api/admin/v7.0/processes/by_process_uuid/

# URL dotaz pro download FOXML
# Pouze pro verzi 7 - není třeba měnit
krameriusInstance.kramerius7.urlDownloadFoxml=/search/api/client/v7.0/items/

# URL dotaz pro zobrazení JPG
# Pouze pro verzi 7 - není třeba měnit
krameriusInstance.kramerius7.urlImage=/search/iiif/

# Přihlašovací jméno uživete do Krameria
# Tento uživatel musí mít v Krameriovi správná oprávnění
krameriusInstance.kramerius5.username=login
krameriusInstance.kramerius7.username=login

# Heslo uživete pro import do Krameria
krameriusInstance.kramerius5.passwd=*****
krameriusInstance.kramerius7.passwd=*****

# Client Id pro Keycloak
# Pouze pro verzi 7
krameriusInstance.kramerius7.clientId=krameriusClient

# Client Secret pro Keycloak
# Pouze pro verzi 7
krameriusInstance.kramerius7.clientSecret=*****

# Grant type pro Keycloak
# Pouze pro verzi 7
krameriusInstance.kramerius7.grantType=password

# (4.1.1)
# Pouze pro verzi 7
# URL adresa pro stažení seznamu licencí dané instance
krameriusInstance.kramerius7.urlLicense=/search/api/admin/v7.0/licenses

# (5.1.0)
# Pouze pro verzi 7
# URL adresa pro stažení seznamu aktuálních sbírek dané instance
krameriusInstance.kramerius7.urlCollections=/search/api/admin/v7.0/collections

# Cesta pro FOXML export, do které namapována importní složka convert Krameria 
krameriusInstance.kramerius5.exportFoxmlFolder=/Temp/ProArc/autoImport/kramerius-test/import/
krameriusInstance.kramerius7.exportFoxmlFolder=/Temp/ProArc/autoImport/kramerius-test/import/

# Cesta pro NDK export, do které namapována importní složka import Krameria 
# Od verze 4.1.0
krameriusInstance.kramerius5.exportNdkFolder=/Temp/ProArc/autoImport/kramerius-test/convert/
krameriusInstance.kramerius7.exportNdkFolder=/Temp/ProArc/autoImport/kramerius-test/convert/

# Cesta, na serveru Krameria, kde je importní složka (viz importni dialog z krameria, bere se od rootImport slozky)
krameriusInstance.kramerius5.krameriusImportFoxmlFolder=/opt/app-root/src/.kramerius4/import/
krameriusInstance.kramerius7.krameriusImportFoxmlFolder=/

# Cesta, na serveru Krameria, kde je konvertní složka (viz importni dialog z krameria, bere se od rootConvert slozky)
# Od verze 4.1.0
krameriusInstance.kramerius5.krameriusConvertNdkFolder=/opt/app-root/src/.kramerius4/convert/
krameriusInstance.kramerius7.krameriusConvertNdkFolder=/

# Cesta, na serveru Krameria, kde je zkonvertovaná složka
# Pouze pro verzi 5
# Od verze 4.1.0
krameriusInstance.kramerius5.krameriusTargetConvertedFolder=/opt/app-root/src/.kramerius4/convert-converted/

# Parametr, zda se má po úspěšném importu vyexportovaný soubor smazat (hodnotu true, false)
krameriusInstance.kramerius5.deleteAfterImport=true
krameriusInstance.kramerius7.deleteAfterImport=false

# (4.2.1) id katalogu, kam se ma provest upload informaci o zdigitalizovani. Pokud neni vyplněné, nikam se informace neposílají
# Pokud se po úspěšném automatickém exportu do Krameria má zapsat změna do zdrojového katalogu, je nutné nastavit, jaký do jakého katalogu se změna propisuje. Do property je nutné zapsat id katalogu. Zároveň je v konfiguraci katalogu nutné definovat, jak má probíhat upload dat do katalogu. V současné době verze 4.2.1 je podporována změna do katalogu Verbis (pomocí volání API Verbisu) a do katalogu Aleph (pomocí vytvoření XML souboru).
krameriusInstance.kramerius5.uploadToCatalog=oai
krameriusInstance.kramerius7.uploadToCatalog=aleph_nkp

# (4.2.4) kramerius import pathType: Typ cesty, možné hodnoty absolute nebo relative.
# Defaultni hodnota relative.
# Pouze pro verzi 7
krameriusInstance.kramerius7.pathType=absolute
```

## Metadata ##
### Mods - Description Standard ###

Defaultně je nastavená hodnota v elementu *<RecordInfo:DescriptionStandard>* na *RDA*. Pokud má ale instituce zájem, je možné změnit defaultní hodnotu na hodnotu *AACR*. Pokud není vyplněno nic nebo jiná hodnota než {*RDA, AACR*} používá se hodnota *RDA*.
```properties
# Default value of DescriptionStandard in element RecordInfo.
# Supported values are aacr, rda.
metadata.mods.rules=rda
```

### Mods - Location / PhysicalLocation ###

Defaultně je nastaveno několik málo identifikátorů Sigla. Pro rozšíření stačí doplnit další, které chcete mít mezi povolenými hodnotami. Pro omezení stačí hodnoty odebrat. Zde stačí přepsat propertu, nemusí se kvůli tomu restartovat aplikace.

```properties
# Default list of accepted Sigla Ids
metadata.mods.location.physicalLocation.sigla=ABA007, ABA010, ABE370, ABG001, BOA001, HBG001, HKA001   
```

## Workflow ##
### Material cesty ###

K nastavení defaultních cest materiálů složí následující property:
```properties
## (3.5.18) Konfigurace pro cesty materialu ve workflow.xml
## (3.5.18) Cesta pro adresar surovych skenu
workflow.material.folder.rawScan=./rawScan
## (3.5.18) Cesta pro adresar upravenych skenu
workflow.material.folder.masterCopy=./masterCopy
## (3.5.18) Cesta pro adresar souboru OCR
workflow.material.folder.ocr=./ocr
## (3.5.18) Cesta pro adresar upravenych skenu a OCR
workflow.material.folder.OcrAndProcessedImages=./ocrAndProcessedImages
```

## Vyhledávání objektů ##
POkud uživatel (brigádník) má vidět pouze objekty které má popsat, je nutné zapnout následující propertu.
Objekt uvidí jak uživatel (role use), tak uživatelé s rolí admin a superAdmin. Roel se nastavují ve správě uživatelů.
```properties
# search.filter.processor=false 
```

Další dvě volby z konfigurace vyhledávání:

```properties
# Při filtrování podle zpracovatele zahrnout také objekty přiřazené všem.
search.filter.allowAllForProcessor=false

# Nastavení vyhledávání bez rozšiřujících polí organizace, zpracovatel a stav.
search.filter.withoutExtensionFields=false
```

Obě hodnoty mají v šabloně i v `SearchOptions` výchozí hodnotu `false`. `search.filter.processor` má v šabloně verze 5.1.5 hodnotu `true`, i když samotná Java třída při chybějícím klíči používá `false`. V této verzi se další dvě volby načítají do `SearchOptions`, ale jejich gettery nejsou použité při vyhledávání; nespoléhejte proto na ně jako na omezení přístupu.

## Další properties z Java tříd ##

Následující properties jsou načítané přímo Java třídami. Některé z nich nejsou uvedené v `proarc.properties`, ale lze je nastavit v `proarc.cfg` nebo v souboru importního profilu. Zápis `<id>` označuje uživatelsky zvolený identifikátor instance, profilu, zařízení nebo úlohy.

### Systém, uživatelé a autentizace ###

```properties
# Režim aplikace. CZ vyžaduje URN:NBN, SK nepovažuje chybějící URN:NBN za chybu.
proarc.app.state=CZ

# Právě jeden režim přihlášení: proarc nebo keycloak.
authenticators=proarc

# Výchozí adresář pro zakládání domovských složek nových uživatelů.
proarc.users.home=${proarc.home}/users
```

Úplný popis režimu `keycloak` a souvisejících properties je v [návodu pro Keycloak](Keycloak). Změna `proarc.users.home` nepřesouvá již existující uživatelské adresáře.

Properties `proarc.version`, `proarc.build.revision` a `proarc.build.timestamp` dodává sestavení aplikace. Používají se také pro identifikaci verze v exportu; při běžné konfiguraci je nepřepisujte.

### Zařízení ###

```properties
# Seznam ID zařízení.
devices=skener

# Hlavní UUID a případné alternativní UUID zařízení.
device.<id>.mainUuid=device:001001001
device.<id>.otherUuid=device:001001002,device:001001003
```

### Další nastavení katalogů ###

Od verze 5.1.4 určuje `catalog.update.models` seznam modelů, u kterých je povolen ruční zápis do katalogu i aktualizace při exportu. Jde o společné nastavení v `proarc.cfg`, nikoli o vlastnost jednoho katalogu. Výchozí hodnota aktuální šablony je:

```properties
catalog.update.models=model:ndkperiodical,model:ndkmonographtitle,model:ndkmonographvolume,model:ndkmusicdocument,model:ndkphonographcylinder,model:ndkaudiodisc,model:ndkdigitalaudio,model:ndkmap,model:ndksheetmusic,model:ndkgraphic,model:oldprintgraphics,model:oldprintmonographtitle,model:oldprintmonographvolume
```

Vlastní seznam výchozí hodnotu nahrazuje. Prázdné `catalog.update.models=` zakáže aktualizace pro všechny modely. Povolení modelu nenahrazuje oprávnění uživatele k zápisu ani konfiguraci cílového katalogu. Účinný seznam poskytuje také REST endpoint `GET <api>/rest/v1/export/catalogUpdateModels`.

Autoritní katalogy používají stejný princip jako bibliografické katalogy:

```properties
authorityCatalogs=authority_nkp
authorityCatalog.<id>.url=aleph.nkp.cz:9991
authorityCatalog.<id>.base=AUT
authorityCatalog.<id>.name=Autority NKP
authorityCatalog.<id>.type=Z3950Catalog
authorityCatalog.<id>.recordCharset=UTF-8
authorityCatalog.<id>.fields=field01,field02
authorityCatalog.<id>.field.<fieldId>.query=@attrset bib-1 @attr 1=1 "%s"
authorityCatalog.<id>.field.<fieldId>.title=Personal name
```

Společné nepovinné properties katalogů:

```properties
# Zapnutí podrobného logování katalogu.
catalog.<id>.debug=false

# Načtení čárových kódů u Aleph X-Serveru.
catalog.<id>.barcode=false

# Dotaz a název libovolného vyhledávacího pole katalogu.
catalog.<id>.field.<fieldId>.query=@attrset bib-1 @attr 1=7 "%s"
catalog.<id>.field.<fieldId>.title=ISBN

# Výchozí vyhledávací pole a náhradní hodnota báze pro pole 001.
catalog.<id>.defaultSearchField=sys
catalog.<id>.baseDefault=

# Aktualizace záznamů přes ALEPH_XML.
catalog.<id>.updateType=ALEPH_XML
catalog.<id>.catalogDirectory=/data/catalog/
catalog.<id>.catalogUrlLink=https://digitalniknihovna.cz/view/
catalog.<id>.baseLenght=0
catalog.<id>.sysnoLenght=9
catalog.<id>.checkSysnoBeforeUpdate=true
```

Pro OAI katalog lze použít libovolné `<id>`; následující blok shrnuje všechny načítané klíče:

```properties
catalog.<id>.url=https://catalog.example/oai
catalog.<id>.type=OAICatalog
catalog.<id>.name=OAI Catalog
catalog.<id>.metadataPrefix=marc21
catalog.<id>.identifierPrefix=oai:example:
catalog.<id>.fields=id
catalog.<id>.field.id.title=Identifier
catalog.<id>.authorizationUrl=https://catalog.example/token
catalog.<id>.username=
catalog.<id>.password=
catalog.<id>.updateRecordUrl=https://catalog.example/update
catalog.<id>.recordField=856
catalog.<id>.recordSubfieldAppIdentifier=x
catalog.<id>.recordSubfieldObjectIdentifier=y
catalog.<id>.recordSubfieldDigitalizated=d
```

### Další nastavení importu ###

Properties lze nastavit globálně v `proarc.cfg` nebo je přepsat v konkrétním importním profilu.

```properties
# Integrace MetaCheck. Podporované proměnné URL jsou {proarcBatchId} a {batchId}.
import.metacheck.api.url=https://metacheck.example/api/
import.metacheck.web.batch.url=https://metacheck.example/batches?proarcBatchId={proarcBatchId}

# Datastreamy, které se při importu ignorují.
import.skippedDatastreamId=ALTO,TEXT_OCR

# Relativní umístění OCR a ALTO. Hodnota 2 znamená druhý adresář od konce cesty.
import.text_ocr.file.path=
import.alto.file.path=
import.ocralto.last.folder.path=2

# Výchozí soubory použité v případě, že nejsou součástí importní dávky.
import.default_alto.file=
import.default_ocr.file=
import.catalog.file=
import.archive.catalog.file=
import.default_alto_and_ocr=false

# Přípony načítané z ImportProfile. Uvedené hodnoty jsou výchozí hodnoty z Java kódu.
import.raw.file.suffix=.tif
import.full.file.suffix=.full.jpg
import.preview.file.suffix=.preview.jpg
import.thumbnail.file.suffix=.thumb.jpg

# Volitelný externí procesor pro vytvoření THUMBNAIL datastreamu.
import.thumbnail.processor=
```

Popis importního profilu používá tyto tři properties:

```properties
profile.<id>.label=Název profilu
profile.<id>.description=Popis profilu
profile.<id>.file=profile.cfg
```

### Další nastavení exportu ###

```properties
# Zachovat informace o ICC profilu v technických metadatech MIX při NDK exportu.
export.ndk.mix.iccProfile=true
```

Výchozí hodnota je `true`. Při `false` se ICC profil odstraní z exportovaných MIX metadat pro RAW a archivní obrazovou kopii; obrazové soubory se tím nemění.

```properties
# K4 export: vynechané datastreamy, jejich přejmenování a nový vlastník objektu.
export.kramerius4.excludeDatastreamId=AUDIT,RAW,PRIVATE_NOTE,NDK_ARCHIVAL,NDK_USER
export.kramerius4.rename.<datastreamId>=<krameriusDatastreamId>
export.kramerius4.owner.newValue=ProArc system

# Oddělený výstupní adresář KWIS exportu.
export.kwis.path=/temp/proarc/autoImport/kwisExport/

# Soubor kopírovaný do rozšířeného archivního balíku, pokud chybí TIFF.
export.archive.noTif.path=${proarc.home}/noTifAvailable.tif

# Chování při existujícím balíku a při chybějícím URN:NBN.
export.overwritePackage=true
export.deletePackageIfUrnNbnIsMissing=true

# Samostatný adresář BagIt FOXML exportu.
export.bagitFoxml.path=/temp/proarc/autoImport/bagitFoxml/

# ID externího postprocesoru použitého obecným exportem.
export.export_post_processor.processor=
```

Nastavení původního CEJSH exportéru, která jsou načítaná pouze Java třídou `CejshConfig`:

```properties
# Vlastní XSL transformace; bez hodnoty se použije vestavěný mods_cejsh.xsl.
cejsh.mods_xsl.path=

# Podrobnější logování CEJSH exportu.
cejsh.debug=false
```

Klíč `cejsh.journals.path` je v `CejshConfig` pouze deklarovaný a jeho načítání je zakomentované. Pro konfiguraci seznamu časopisů používejte již popsaný `export.cejsh_crossref.journals.path`.

### Řízení externích procesů ###

`GenericExternalProcess` umožňuje proces přeskočit nebo navázat další procesy podle návratového kódu. Výraz `<exit>` může být konkrétní kód, seznam jako `2,3`, porovnání jako `>10` nebo zástupná hodnota `*`.

```properties
# Proces se přeskočí, pokud některý z uvedených souborů existuje.
processor.<id>.run.if.notExists=${output.file}

# Hodnoty vrácené procesem pro další zpracování.
processor.<id>.param.<name>=${input.file.name}

# Chování při přeskočení procesu.
processor.<id>.onSkip.param.<name>=SKIPPED
processor.<id>.onSkip.next=<processorId>

# Seznam vyhodnocovaných výrazů návratového kódu.
processor.<id>.onExits=0,>10,*
processor.<id>.onExit.<exit>.param.<name>=${output.file}
processor.<id>.onExit.<exit>.message=Popis chyby
processor.<id>.onExit.<exit>.stop=true
processor.<id>.onExit.<exit>.next=<processorId>
```

### Další endpointy Krameria 7 ###

Tyto properties mají v Java kódu uvedené výchozí hodnoty, takže se nastavují jen při odlišném API Krameria:

```properties
# Upload nového datastreamu při aktualizaci MODS.
krameriusInstance.<id>.urlUploadStream=/search/api/admin/v7.0/items/

# Spuštění a zjištění stavu indexačního procesu.
krameriusInstance.<id>.urlProcesses=/search/api/admin/v7.0/processes/
```
