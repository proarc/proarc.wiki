# BagIt a CESNET – uživatelský návod

Platí pro **ProArc API 5.1.8 a klienta 2.5.9**. [Nastavení pro administrátory](BagIt-a-CESNET-administratorsky-navod).

**BagIt** zabalí dokumenty a přidá kontrolní součty pro ověření souborů. **CESNET LTP** slouží k jejich dlouhodobému uložení. Můžete vytvořit jen BagIt balíček, nebo jej také odeslat do CESNETu. Balení i komunikaci nyní zajišťuje přímo Java na serveru.

Obrázky níže jsou vysvětlující schémata, nikoli snímky obrazovky. Názvy akcí odpovídají českému klientovi 2.5.9; jejich dostupnost závisí na nastavení a oprávnění.

## 1. Export dokumentu z ProArcu

1. Vyhledejte a vyberte dokument, který chcete exportovat.
2. Otevřete **Export** a vyberte typ podle účelu:

   | Chci | Příklad typu exportu |
   | --- | --- |
   | Připravit balíček k předání | **NDK PSP s BAGIT balíčkem** |
   | Připravit archivní export | **Archivace s BAGIT balíčkem** |
   | Připravit a odeslat do CESNETu | **NDK PSP s nahráním na Ltp Cesnetu** |
   | Odeslat starý tisk | **NDK STT s nahráním na Ltp Cesnetu** |

3. Nastavte prioritu, případně **Odložený proces**, a klikněte na **Zahájit export**.
4. Otevřete správu procesů a sledujte export a navazující přenos do CESNETu.

Hlášení **„Export byl naplánován“** znamená zařazení do fronty. Teprve průběh procesů ukazuje, zda byl balíček vytvořen a odeslán.

<img width="1440" height="660" alt="postup" src="https://github.com/user-attachments/assets/f4ecef52-ffb9-48c3-b4b3-73c8d248de49" />

Token při zahájení exportu vyplňovat nemusíte. Export a vytvoření BagIt mohou proběhnout i bez něj. Pokud server nemá použitelný token pro přenos, odeslání přejde do stavu **Čeká na token CESNET**; postup je níže.

Po úspěšném dokončení celého přenosu ProArc místní ZIPy a soubory s jejich kontrolními součty odstraní. Při čekání nebo chybě je ponechá pro pokračování.

Nabídka exportů se liší podle typu dokumentu. Jestli požadovanou volbu nevidíte, požádejte správce o kontrolu nastavení klienta a povolení CESNETu.

## 2. Odeslání složky z importu

Tuto cestu použijte pro soubory v importním adresáři, které chcete zabalit a odeslat přímo, bez vytvoření digitálních objektů v úložišti ProArcu.

1. Otevřete **Import** a označte jednu nebo více dostupných podsložek.
2. Podle potřeby nastavte prioritu a odložené zpracování.
3. Klikněte na **Vytvořit BagIt a odeslat do CESNETu**.
4. Sledujte vytvořené procesy ve správě procesů. Každá vybraná složka má vlastní zpracování.

Zdrojové soubory ve složce zůstávají zachovány. ProArc sem ukládá historii odesílání do souboru `cesnet-upload.json`; tento soubor do dalšího BagIt balíčku nezařazuje. Složka musí být podsložkou vašeho importního adresáře. Odkazy a speciální soubory nelze zabalit.

## 3. Co dělat, když přenos čeká na token

Čekání na token neznamená, že musíte znovu exportovat dokument. Hotové balíčky zůstávají připravené.

**Pracovník:** předejte správci nebo pověřené obsluze číslo procesu.

**Pověřená obsluha:**

1. Získejte aplikační token v přihlášeném webovém rozhraní CESNET LTP.
2. Ve správě procesů vyberte právě jeden proces ve stavu **Čeká na token CESNET**.
3. Klikněte na **Spustit všechny čekající přenosy na CESNET**.
4. Vložte token a potvrďte akci.
5. Zkontrolujte výsledek a průběh uvolněných přenosů.

**Akce spustí všechny přenosy čekající na token, včetně dávek ostatních uživatelů a dávek mimo aktuální filtr.** Export ani vytvoření BagIt balíčků se neopakují. Akce vyžaduje zvláštní oprávnění, proto ji běžný uživatel nemusí vidět.

<img width="1440" height="660" alt="token" src="https://github.com/user-attachments/assets/864055a0-4027-4f37-be52-9b678824b530" />

ProArc uchovává token pouze v paměti serveru, nejvýše osm hodin. Po restartu serveru je nutné jej vložit znovu. CESNET může token odmítnout i dříve; v takovém případě použijte nový platný token.

## 4. Jak poznat úspěšnou archivaci

**Úspěšně dokončený přenos ještě nemusí znamenat potvrzené uložení a ověření v CESNETu.** U dokumentu sledujte stav archivace:

| Stav | Význam a další postup |
| --- | --- |
| Registrace (`REGISTERING`) | ProArc připravuje evidenci balíčku. |
| Přenos dat (`UPLOADING`) | Probíhá nahrávání. Sledujte proces. |
| Čeká na potvrzení uložení (`UPLOADED`) | Přenos skončil, čeká se na výsledek CESNETu. |
| Uloženo a ověřeno (`STORED`) | CESNET potvrdil uložení a ověření balíčku. |
| Archivace selhala (`FAILED`) | Zkontrolujte podrobnosti procesu a předejte je správci. |

<img width="1440" height="660" alt="stavy" src="https://github.com/user-attachments/assets/d0f6e543-24de-4301-83ad-546f80dbb99c" />

V administrativních metadatech dokumentu najdete oddíl **Informace o archivaci** s ID balíčku, stavem a časy odeslání a archivace. Ve vyhledávání lze zobrazit sloupce **ID balíčku LTP** a **Stav LTP** a použít odpovídající filtry. Pokud je nevidíte, zkontrolujte nastavení zobrazených sloupců.

Pověřený pracovník může v nabídce správy spustit **Zkontrolovat stav v CESNETu**. Do dialogu vloží token, nebo ponechá pole prázdné pro použití tokenu uloženého pro svůj účet. Kontrola běží jako samostatný proces; její výsledek a případné chyby jsou v jeho logu.

Složky odeslané přímo z importu nemají vlastní digitální objekt v ProArcu. Jejich historii hledejte v `cesnet-upload.json` a v logu příslušných procesů, nikoli ve vyhledávání dokumentů.

## 5. Opakování a řešení problémů

| Situace | Co udělat |
| --- | --- |
| **Čeká na token CESNET** | Požádat pověřenou obsluhu o uvolnění fronty s platným tokenem. |
| Vlastní přenos CESNET selhal nebo byl zastaven | Vybrat proces a použít **Znovu nahrát na CESNET**. Použijí se zachované balíčky; export se neopakuje. |
| Samostatný proces BagIt selhal nebo byl zastaven | Po odstranění příčiny použít **Znovu vytvořit BagIt**. Akce je dostupná vlastníkovi procesu. |
| Selhal export, ještě před odesláním | Zkontrolovat jeho log, opravit příčinu a opakovat export. |
| Chybí zdrojová složka nebo uložený ZIP | Předat číslo procesu správci; může být nutný nový export. |
| Balíček je dlouho ve stavu „Čeká na potvrzení uložení“ | Požádat o kontrolu stavu v CESNETu s platným tokenem. |

Pokud už dokument nebo složka byly odeslány, ProArc si před novým odesláním vyžádá potvrzení. **Nové odeslání vytváří samostatný balíček.** U dokumentu se změní aktuálně evidované ID LTP; u importní složky zůstává historie v souboru `cesnet-upload.json`. Potvrzujte nové odeslání, pouze pokud je zamýšlené.

Při hlášení problému předejte číslo procesu, UUID dokumentu nebo název složky a chybové hlášení. Token do hlášení nevkládejte.

## Ověřené verze a podklady

Ověřeno podle zdrojů vydání [API v5.1.8](https://github.com/proarc/proarc/releases/tag/v5.1.8) (`363dbcf0f30b281ab940cd5b940cd9fcb592b412`) a [klienta v2.5.9](https://github.com/proarc/proarc-client/releases/tag/v2.5.9) (`abcd13dbead837821e98151ddf0455d4d9e91a9d`). Návod vychází z implementace; nebyl ověřen odesláním do živého CESNETu.

- [České názvy a hlášení klienta](https://github.com/proarc/proarc-client/blob/v2.5.9/src/assets/i18n/cs.json)
- [Ovládání procesů](https://github.com/proarc/proarc-client/blob/v2.5.9/src/app/pages/process-management/process-management.component.ts)
- [Odesílání importních složek](https://github.com/proarc/proarc-client/blob/v2.5.9/src/app/pages/import/import.component.ts)
- [Správa fronty CESNETu](https://github.com/proarc/proarc/blob/v5.1.8/proarc-common/src/main/java/cz/cas/lib/proarc/common/process/external/cesnet/CesnetQueue.java)

[Administrátorský návod](BagIt-a-CESNET-administratorsky-navod) · [Konfigurace systému](Konfigurace)
