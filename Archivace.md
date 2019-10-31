Stránka obsahuje popis exportního balíčku určeného pro Archivaci. 
Výsledný formát vychází z NDK PSP, ale není totožný. 
Balíček je popsán souborem mets.xml ve formátu METS. Pro identifikaci slouží identifikátory UUID. Fedora datastreamy jsou kopírovány do samostatných adresářů pojmenovaných podle DS ID a referencovány ze sekce mets:fileSec. Popisná metadata (DC, MODS) jsou v sekci mets:dmdSec. Hierarchie digitálních objektů je rozdělena do samostatných balíků podle pravidel 
NDK. Vazby mezi objekty jsou popsány v sekci mets:structMap. 

V případě více objektů v exportu představují podadresáře NDK balíčky (např. u periodika jednotlivá čísla vydání). Každému odpovídá tato adresářová struktura. 

**proarc_export_status.log** - xml soubor s informacemi o průběhu archivace

Adresáře obsahující data
- **ALTO** (METS ALTO soubory)
- **AUDIT** (Historie změn)
- **DESCRIPTION** (MIX)
- **FOXML** (Kopie FOXML z úložiště Fedora)
- **FULL** (Img)
- **NDK_ARCHIVAL** (Img)
- **NDK_ARCHIVAL_MIX** 
- **NDK_USER** (Img)
- **PREVIEW** (Img)
- **RAW** (Img -  původní skeny)
- **RAW_MIX**
- **RELS-EXT** (popis vazeb RDF)
- **TEXT_OCR** (Txt)
- **THUMBNAIL** (Img)

**mets.xml** (metadatový popis objektu)

** **
### Ukázka archivačního balíčku pro monografie:

Na [disku ProArcu](https://drive.google.com/file/d/1UGrNsy-_Zdctb-dUtQwRUKmlAN5uvg9W/view?usp=sharing)





