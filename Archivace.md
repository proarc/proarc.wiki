Stránka obsahuje popis exportního balíčku určeného pro Archivaci. 

Název archivního balíčku vždy: **archive_uuid**

Každý balíček obsahuje: **uuid** a **proarc_export_status.log** (složka uuid má totožné uuid, jako celý balíček, jen bez prefixu archive_, soubor proarc_export_status.log obsahuje informace v xml o průběhu exportu balíčku) 

## Struktura balíčku a krátký popis jednotlivých složek: 

### AUDIT 
- složka AUDIT obsahuje soubory .xml o historii změn, xml soubory se týkají jednotlivých stran, jejich nadřazených objektů a zařízení (device)
- soubory ve složce mají vždy **_prefix audit_** 
### DESCRIPTION 
- složka DESCRIPTION obsahuje xml soubory (nejčastěji jen jeden) s **_prefixem description_**
- soubory obsahují metadata v MIX
### FOXML
- složka FOXML obsahuje kopie FOXML z úložiště Fedora v .xml
- soubory obsažené ve složce mají **_prefix foxml_**
### FULL
- obsahuje soubory .jpg, mají **_prefix full_**
### NDK 
- obsahuje složku aba007-číslaapísmena (ABA007 = KNAV) a proarc_export_status.log
- složka NDK obsahuje: 
1. **alto** (složka alto s .xml soubory s **_prefixem alto_**)
1. amdsec (složka amdsec s .xml soubory s **_prefixem amd_mets__**, které obsahují administrativní a technická metadata v MIX a PREMIS)
1. mastercopy (složka mastercopy obsahující obrazová data v .jp2,  soubory mají **_prefix mc__**)
1. txt (složka txt s OCR k jednotlivým stranám, soubory mají **_prefix txt__**)
1. usercopy (složka usercopy obsahující obrazová data v .jp2,  soubory mají **_prefix uc__**)
1. info_aba007-číslaapísmena.xml (soubor který obsahuje informace o vzniku NDK balíčku, seznam jeho souborů, cest k nim a kontrolní součet souboru md5)
1. md5_aba007-číslaapísmena.md5 (soubor obsahuje kontrolní součty pro všechny soubory v NDK balíčku kromě sebe samotného a souboru info_)
1. mets_aba007-číslaapísmena.xml (hlavní metadatový soubor NDK části balíčku)

### Original_Tif_LZW
- složka Original_Tif_LZW obsahuje původní nijak nezpracované skeny ve formátu .tiff
- tuto složku zatím v KNAV přidáváme ručně po vyexportování archive balíčku
### PREVIEW
- obsahuje soubory .jpg, soubory mají **_prefix preview__**
### RAW
- složka RAW obsahuje soubory .tiff, soubory mají **_prefix raw__**
### RAW_MIX
- obsahuje soubory .xml, které popisují jednotlivé strany pomocí MIX, soubory obsažené ve složce mají **_prefix raw_mix_**
### RELS-EXT
- složka RELS-EXT obsahuje soubory .xml popisující vazby v RDF, soubory obsažené ve složce mají **_prefix rels-ext__**
### THUMBNAIL
- složka obsahuje soubory .jpg, soubory obsažené ve složce mají **_prefix thumbnail__**
### mets.xml
- metadatový popis objektu
### Original_Tif_LZW.md5
- soubor obsahuje kontrolní součty souborů ve složce Original_Tif_LZW, zatím v KNAV přidáváme ručně

Výsledný formát vychází z NDK PSP, ale není totožný. Balíček je popsán souborem mets.xml ve formátu METS. Pro identifikaci slouží identifikátory UUID. Fedora datastreamy jsou kopírovány do samostatných adresářů pojmenovaných podle DS ID a referencovány ze sekce mets:fileSec. Popisná metadata (DC, MODS) jsou v sekci mets:dmdSec. Hierarchie digitálních objektů je rozdělena do samostatných balíků podle pravidel NDK. Vazby mezi objekty jsou popsány v sekci mets:structMap. 


** **
### Ukázka archivačního balíčku pro monografie:

Na [disku ProArcu](https://drive.google.com/file/d/1UGrNsy-_Zdctb-dUtQwRUKmlAN5uvg9W/view?usp=sharing)


## Archive balíček pro STT (= staré tisky)
- název archivního balíčku vždy: **archive_uuid**
- každý balíček obsahuje: **uuid** a **proarc_export_status.log** (složka uuid má totožné uuid, jako celý balíček, jen bez prefixu archive_, soubor proarc_export_status.log obsahuje informace v xml o průběhu exportu balíčku) 
- i zde platí, že všechny soubory obsažené ve složkách mají prefixy. Tzn. **_audit_, description_, foxml_, full_, preview_, raw_, raw_mix_, rels-ext_, thumbnail__**
- struktura archivního balíčku pro STT je stejná, avšak ve složce NDK NEmusí být složky **alto** a **txt**, protože OCR jsou pro STT nepovinné


Pokud instituce používá RDFLow, součástí archivního balíčku je ještě soubor **workflow_info.xml**. 

