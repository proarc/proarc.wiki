
# Import
* Na vstupu do aplikace je nutné mít obrazový soubor ve formátu tiff (případně jpg/jpeg), Alto a OCR.

## Načtení
* Při načítání se vytvoří složka proarc_import, do kterého se zapíší soubory.
* Vytvoří se soubor *.foxml, do kterého se postupně doplňují odkazy na soubory raw (formát .tif/.jpg/.jpeg), alto (formát .xml), ocr (formát .txt), preview, thumbnail, full (vše ve fromatu .jpg).
* Pomocí nástroje KAKADU se vygenerují z *.tif/*.jpg/*.jpeg soubory: „usercopy“.jp2, „mastercopy“.jp2 a odkazy na tyto soubory se zapíší do souboru .foxml.

## Uložení do Fedory
* Při uložení se soubory ze složky proarc_import vše uloží do Fedory pod jednolivými streamy. K odkazování na soubory slouží odkazy ze souboru .foxml.

# Uvnitř aplikace
* V Proarcu je možné editovat pouze stream mods, ocr. Na základě editovaného modsstremu se aktualizuje stream dublinCoru.
* V prohlížečce obrázků je možné zobrazit soubory preview, thumbnail, full, raw, mastercopy, usercopy.

# Export
* Při NDK PSP Exportu se exportují streamy alto, ocr, mastercopy, usercopy, mods, dublincore.
* Při Kramerius Exportu se vezeme uložené foxml z Fedory a bez upravy se vyexportuje.
* Při Exportu skenů se exportuje strem full ve formátu souboru *.full.
* Při Exportu původních skenů se exportuje stream RAW soubory ve formátu tif/jpg/jpeg v z8vislosti na tom, který druh souboru byl na vstupu.



