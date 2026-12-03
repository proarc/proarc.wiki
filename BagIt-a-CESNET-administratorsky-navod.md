# BagIt a CESNET – administrátorský návod

Platí pro **ProArc API 5.1.8 a klienta 2.5.9**. [Uživatelský postup s obrázky](BagIt-a-CESNET-uzivatelsky-navod).

ProArc vytváří BagIt přímo v Javě a komunikuje s CESNET LTP přes API v2. Pro tento režim nepotřebuje Python, knihovnu `bagit`, Python klienta CESNETu ani spouštěcí shellové skripty. Starší externí režimy BagIt zůstávají dostupné.

## 1. Základní nastavení

Do `proarc.cfg` doplňte nebo upravte:

```properties
# BagIt přímo v Javě; nastavte výslovně také při přechodu ze skriptů.
export.bagit.mode=java
export.bagit_post_processor.processor=bagit

# Povolení přenosů a cílová skupina CESNETu.
export.ltpCesnet.enable=true
export.ltpCesnet.apiUrl=https://ltp.cesnet.cz/api
export.ltpCesnet.groupToken=DOPLNTE_TOKEN_SKUPINY

# Volitelný katalog: prázdná hodnota vypne zápis při kontrole.
export.ltpCesnet.catalogId=

# Síťové limity v milisekundách.
export.ltpCesnet.connectTimeout=30000
export.ltpCesnet.readTimeout=300000

# Pravidelná kontrola čekajících archivací: neděle ve 03:00.
export.ltpCesnet.check.enabled=true
export.ltpCesnet.check.schedule=0 0 3 ? * SUN
```

Token skupiny nahraďte skutečnou hodnotou pro vaši instituci. **Osobní aplikační token se zadává za běhu; nepatří do této konfigurace.**

Po úpravě konfigurace restartujte aplikaci a ověřte nastavení na jednom malém balíčku. Výchozí hodnota `export.ltpCesnet.enable` je `false`.

Server potřebuje odchozí HTTPS spojení na API CESNETu i na S3 adresy vrácené pro nahrávání jednotlivých částí. Ověřte přístup přes případnou institucionální proxy nebo firewall.

## 2. Uložení balíčků a místo na disku

Pro exporty dokumentů lze nastavit cílové adresáře, například:

```properties
export.bagit.path=/data/proarc/bagit
export.bagitFoxml.path=/data/proarc/bagit-foxml
```

Jde o příklady cest. Zvolte vlastní umístění a zajistěte práva účtu, pod kterým běží ProArc.

| Zpracování | Kam se ukládá výsledek |
| --- | --- |
| BagIt export dokumentu | Pod `export.bagit.path` do vlastní složky dávky. Bez nastavení do `${proarc.home}/temp/ltpCesnet`. |
| BagIt FOXML | Pod `export.bagitFoxml.path`; není-li nastaveno, použije se `export.bagit.path`, následně dočasný adresář výše. |
| Odeslání importní složky | Vždy pod `${proarc.home}/temp/ltpCesnet/bagit_import_<ID dávky>`. |

Po úspěšném zabalení exportu dokumentu ProArc odstraní jeho pracovní zdrojový export; ZIPy zachová pro odeslání a opakování. U importní složky nejprve vytváří pracovní kopii a původní data zachová. Zajistěte místo pro zdrojová data, pracovní soubory a ZIPy. Cíl nesmí být uvnitř zdrojového exportu. Odkazy a speciální soubory nejsou podporovány.

Po úspěšném dokončení celého přenosu do CESNETu ProArc místní ZIPy a příslušné `.sums` automaticky odstraní. To může nastat ještě před potvrzením stavu `STORED`. Při čekání nebo chybě je zachová pro pokračování; nemažte je ručně. Uchování původních surových skenů navíc závisí na volbě jejich smazání v původním exportu.

## 3. Přechod z Pythonu a skriptů

1. Nastavte v `proarc.cfg` **výslovně** `export.bagit.mode=java`.
2. Staré `processor.bagit.exec` a `processor.bagit.arg` se v režimu Java nepoužijí.
3. Odstraňte nepotřebné nastavení skriptů z aktivní konfigurace po ověření přechodu. Nový přenos CESNET nepoužívá `processor.ltpCesnet.*`, `export.ltp_cesnet_post_processor.processor` ani `export.ltpCesnet.scriptPath`.
4. Nastavte povolení CESNETu, API URL a token skupiny podle předchozí kapitoly.
5. Ověřte klientskou konfiguraci a oprávnění obsluhy.

**Pozor na kompatibilitu:** není-li `export.bagit.mode` výslovně uveden v uživatelské konfiguraci a je v ní neprázdný `export.bagit.scriptPath`, ProArc zvolí starý režim `script`. Samotná aktualizace aplikace proto nemusí přepnout existující instalaci na Javu.

| Hodnota `export.bagit.mode` | Chování |
| --- | --- |
| `java` | Vestavěná tvorba BagIt, včetně velkých souborů; doporučené nastavení pro nový provoz. |
| `external` | Příkaz definovaný přes `processor.bagit.*`; vyžaduje odpovídající externí nástroje. |
| `script` | Spuštění přes skript z `export.bagit.scriptPath`; skript musí existovat. |

Starší tvrzení, že velké balíčky vždy vyžadují externí skript, pro režim Java v této verzi neplatí.

## 4. Nastavení klienta a oprávnění

Použijte klienta 2.5.9. Nabídka exportu je průnikem seznamu `exports` v aktivní konfiguraci klienta a typů povolených serverem pro konkrétní model. Pro běžný provoz zkontrolujte zejména položky:

```javascript
'ndk_psp_bagit',
'ndk_psp_upload_cesnet',
'ndk_oldprint_bagit',
'ndk_oldprint_upload_cesnet',
'archive_bagit'
```

Jde o položky existujícího seznamu, nikoli o jeho úplnou náhradu. Pro zobrazení navazujících procesů ověřte také seznam `profiles`, zejména `externalProfile.bagit`, `externalProfile.cesnet`, `externalProfile.cesnetCheck` a `externalProfile.cesnetCatalog`.

| Operace | Podmínka |
| --- | --- |
| Odeslání složek z importu | Povolený CESNET a oprávnění `prepareBatchFunction`; pouze podsložky importního adresáře uživatele. |
| Globální kontrola CESNETu | `allObjectsFunction`; klient nabízí akci pro úložiště Akubra. |
| Uvolnění všech přenosů čekajících na token | Současně `allObjectsFunction` a `importToCatalogFunction`. |
| Opakování neúspěšného či zastaveného procesu BagIt/CESNET v klientovi | Vlastník daného procesu. |
| Zápis výsledku archivace do katalogu | `importToCatalogFunction` a nakonfigurovaný podporovaný katalog. |

Ve vyhledávání dokumentů lze zapnout sloupce a filtry `ltpId` a `ltpStatus`. Pokud nejsou dostupné, ověřte nastavení sloupců klienta a aktuální schéma/index vyhledávání. API 5.1.8 používá pole `ltpRecords`, `ltpId`, `ltpProviderId`, `ltpProviderState` a `ltpPending`.

## 5. Tokeny a obsluha fronty

Rozlišujte **token skupiny** v konfiguraci a **aplikační token uživatele**, získaný v přihlášeném webovém rozhraní CESNETu. ProArc ověřuje aplikační token proti CESNETu a drží jej v paměti serveru pro daného uživatele nejvýše osm hodin. Restart serveru cache vyprázdní. Jde o limit uložení v ProArcu, nikoli záruku platnosti tokenu v CESNETu.

Chybějící, prošlý nebo odmítnutý token přepne přenos do `WAITING_CESNET_TOKEN`. Export ani balení tím nejsou podmíněny. Obsluha ve správě procesů vybere jeden čekající proces, použije **Spustit všechny čekající přenosy na CESNET** a vloží token.

**Uvolnění se týká celé čekající fronty všech uživatelů, bez ohledu na filtr obrazovky.** Vlastnictví dávek se zachová; pro přenos se použijí přístupové údaje obsluhy. Kontrolujte i případné dílčí chyby vrácené při uvolňování.

## 6. Kontrola výsledku a katalog

Rozlišujte stav procesu a stav archivace. `EXTERNAL_DONE` u přenosu nemusí znamenat `STORED` u dokumentu. Úspěšnou archivaci potvrzuje až stav **Uloženo a ověřeno (`STORED`)**, který vychází z výsledku přenosu a integrity v CESNETu.

Ruční **Zkontrolovat stav v CESNETu** vytvoří samostatný proces kontroly. Lze zadat nový token nebo použít token uložený pro účet spouštějící kontrolu. Automatická kontrola běží podle Quartz výrazu `export.ltpCesnet.check.schedule`, ve výchozím nastavení v neděli ve 03:00 podle časového pásma plánovače. Potřebuje dostupný platný token vlastníka přístupových údajů; po osmi hodinách či restartu jej nelze považovat za dostupný pro další běh.

Kontroly vyhledávají čekající záznamy digitálních objektů v indexu. Historie importních složek v `cesnet-upload.json` se touto cestou nekontroluje. Pro tyto složky sledujte procesy, místní historii a stav balíčku v CESNETu.

Volitelný `export.ltpCesnet.catalogId` je ID konfigurace katalogu ProArcu. Podporován je zápis do **Verbis**, dokument musí mít identifikátor katalogového záznamu `001`. Po potvrzení archivace může kontrola naplánovat samostatný proces `externalProfile.cesnetCatalog`; zápis používá označení `ltpId`. Prázdný `catalogId` zápis při kontrole vypne. Úspěch archivace a úspěch katalogového zápisu ověřujte odděleně podle logů těchto procesů.

## 7. Rychlá provozní kontrola

1. Exportujte malý dokument jako BagIt a ověřte dokončení a vytvoření ZIPu s manifesty.
2. Zvolte export s nahráním do CESNETu. Bez tokenu ověřte přechod navazujícího přenosu do čekání.
3. Pověřenou obsluhou uvolněte čekající frontu s platným tokenem. Předem zohledněte všechny čekající dávky.
4. Zkontrolujte přenos, proveďte kontrolu stavu a ověřte ID LTP a dosažení `STORED`.
5. Je-li zapnutý katalog, ověřte zvlášť jeho proces a výsledek ve Verbis.
6. Vyzkoušejte jednu importní podsložku: zdrojová data mají zůstat zachována a má vzniknout `cesnet-upload.json`.

## 8. Řešení problémů

| Problém | Kontrola / řešení |
| --- | --- |
| CESNET není v nabídce | Verze klienta, seznam `exports`, typ dokumentu a `export.ltpCesnet.enable`. |
| Stále se spouští skript BagIt | Explicitní `export.bagit.mode=java` v `proarc.cfg`; viz pravidlo kompatibility výše. |
| `WAITING_CESNET_TOKEN` | Uvolnit frontu s platným aplikačním tokenem. |
| HTTP 401 | CESNET odmítl token; získat a vložit nový. |
| Síťová chyba / timeout | Dostupnost API a S3, DNS, firewall a nastavené časové limity; poté opakovat vlastní neúspěšný přenos. |
| Chybí zdroj / ZIP | Ověřit cestu a práva; pokud byl podklad odstraněn, připravit nový export. |
| `UPLOADED` se nemění | Spustit kontrolu s platným tokenem a prohlédnout log kontroly i stav u CESNETu. |
| CESNET označil archiv jako chybný (`FAILED`) | Prověřit příčinu; implementace může vyžadovat nový export místo opakování stejného archivu. |
| Archivace uspěla, katalog ne | Zkontrolovat samostatný log katalogu, oprávnění, `catalogId`, Verbis a `001`. |

## Podklady a hranice ověření

Dokumentace byla zkontrolována proti vydaným zdrojům [API v5.1.8](https://github.com/proarc/proarc/releases/tag/v5.1.8) (`363dbcf0f30b281ab940cd5b940cd9fcb592b412`) a [klienta v2.5.9](https://github.com/proarc/proarc-client/releases/tag/v2.5.9) (`abcd13dbead837821e98151ddf0455d4d9e91a9d`). Provozní kontrolu výše je nutné provést na konkrétní instalaci; při přípravě návodu nebyla použita živá služba CESNET.

- [Výchozí konfigurace](https://github.com/proarc/proarc/blob/v5.1.8/proarc-common/src/main/resources/cz/cas/lib/proarc/common/config/proarc.properties)
- [Volba režimu BagIt](https://github.com/proarc/proarc/blob/v5.1.8/proarc-common/src/main/java/cz/cas/lib/proarc/common/config/AppConfiguration.java)
- [Balení a uložení výsledků](https://github.com/proarc/proarc/blob/v5.1.8/proarc-common/src/main/java/cz/cas/lib/proarc/common/process/external/bagit/BagitProcess.java)
- [API CESNETu v Javě](https://github.com/proarc/proarc/blob/v5.1.8/proarc-common/src/main/java/cz/cas/lib/proarc/common/externalApp/ltpCesnet/LtpCesnetClient.java)
- [Pravidelná kontrola](https://github.com/proarc/proarc/blob/v5.1.8/proarc-common/src/main/java/cz/cas/lib/proarc/common/jobs/PreservationCheckJob.java)
- [Příklady REST požadavků pro správce a integrace](https://github.com/proarc/proarc/blob/v5.1.8/proarc-webapp/src/main/resources/cz/cas/lib/proarc/webapp/server/cesnet.http)

[Uživatelský návod](BagIt-a-CESNET-uzivatelsky-navod) · [Konfigurace systému](Konfigurace) · [Využití disků serveru](Využití-disků-serveru)
