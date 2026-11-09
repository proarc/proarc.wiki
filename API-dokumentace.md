Dokumentace API pro aplikaci ProArc vygenerovaná pomocí Intellij IDEA ve formátu OpenAPI.


# Základní info

Způsob autentizace nasazeného API zjistíte z veřejného `GET <api>/auth/config`. Režim `proarc` používá místní přihlášení a session; režim `keycloak` vyžaduje access token v hlavičce `Authorization: Bearer <access_token>` pro `/rest/*` a `/isLogged`. Podrobnosti, změny login/logout endpointů a chybové odpovědi uvádí [Přihlášení přes Keycloak](Keycloak).

Interaktivní dokumentace odpovídající nasazené verzi je dostupná na `<api>/swagger/`; v režimu Keycloak se do dialogu `Authorize` vkládá token bez prefixu `Bearer`.

```properties
openapi: "3.0.3"
info:
  title: "proarc API"
  description: "proarc API"
  version: "1.0.0"
servers:
  - url: "https://localhost:8080"
paths:
```

# Menu
* [Export](#Export)
  * [Aleph](#Aleph)
  * [Archive](#Archive)
  * [Cejsh](#Cejsh)
  * [Crossref](#Crossref)
  * [Datastream](#Datastream)
  * [Desa](#Desa)
  * [Kramerius](#Kramerius)
  * [Kwis](#Kwis)
  * [Ndk](#Ndk)
  * [Reexport](#Reexport)
  * [Seznam validních exportů](https://github.com/proarc/proarc/wiki/API-dokumentace#seznam-validn%C3%ADch-export%C5%AF)
* [Biblio Katalog](https://github.com/proarc/proarc/wiki/API-dokumentace#biblio-katalog)
  * [Seznam všech katalogů](https://github.com/proarc/proarc/wiki/API-dokumentace#seznam-v%C5%A1ech-katalog%C5%AF)
  * [Vyhledání v katalogu](https://github.com/proarc/proarc/wiki/API-dokumentace#vyhled%C3%A1n%C3%AD-v-katalogu)
* [Import](https://github.com/proarc/proarc/wiki/API-dokumentace#import)
  * [Seznam všech procesů](https://github.com/proarc/proarc/wiki/API-dokumentace#seznam-v%C5%A1ech-proces%C5%AF)
  * [Úprava procesu](https://github.com/proarc/proarc/wiki/API-dokumentace#%C3%BAprava-procesu)
  * [Nový importní proces](https://github.com/proarc/proarc/wiki/API-dokumentace#nov%C3%BD-importn%C3%AD-proces)
  * [Seznam všech objektů v importní dávce](https://github.com/proarc/proarc/wiki/API-dokumentace#seznam-v%C5%A1ech-objekt%C5%AF-v-importn%C3%AD-d%C3%A1vce)
  * [Smazání objektů z importní dávky](https://github.com/proarc/proarc/wiki/API-dokumentace#smaz%C3%A1n%C3%AD-objekt%C5%AF-z-importn%C3%AD-d%C3%A1vky)
  * [Smazání objektů z importní dávky](https://github.com/proarc/proarc/wiki/API-dokumentace#smaz%C3%A1n%C3%AD-objekt%C5%AF-z-importn%C3%AD-d%C3%A1vky-1)
  * [Odemčení již iportované složky](https://github.com/proarc/proarc/wiki/API-dokumentace#odem%C4%8Den%C3%AD-ji%C5%BE-iportovan%C3%A9-slo%C5%BEky)
  * [Zastavení importní dávky](https://github.com/proarc/proarc/wiki/API-dokumentace#zastaven%C3%AD-importn%C3%AD-d%C3%A1vky)
  * [Seznam všech dávek podle paramertu](https://github.com/proarc/proarc/wiki/API-dokumentace#seznam-v%C5%A1ech-d%C3%A1vek-podle-paramertu)
  * [Obsah importní složky](https://github.com/proarc/proarc/wiki/API-dokumentace#obsah-importn%C3%AD-slo%C5%BEky)
  * [Generování nové OCR a ALTO mimo import](https://github.com/proarc/proarc/wiki/API-dokumentace#generov%C3%A1n%C3%AD-nov%C3%A9-ocr-a-alto-mimo-import)
  * [Seznam batche, ktere se načítají](https://github.com/proarc/proarc/wiki/API-dokumentace#seznam-batche-ktere-se-na%C4%8D%C3%ADtaj%C3%AD)
* [Objekty](https://github.com/proarc/proarc/wiki/API-dokumentace#objekty)
  * [Založení nového objektu](https://github.com/proarc/proarc/wiki/API-dokumentace#zalo%C5%BEen%C3%AD-nov%C3%A9ho-objektu)
  * [Smazání objektů](https://github.com/proarc/proarc/wiki/API-dokumentace#smaz%C3%A1n%C3%AD-objekt%C5%AF)
  * [Smazání objektu](https://github.com/proarc/proarc/wiki/API-dokumentace#smaz%C3%A1n%C3%AD-objektu)
  * [Zobrazení ATM objektu](https://github.com/proarc/proarc/wiki/API-dokumentace#zobrazen%C3%AD-atm-objektu)
  * [Úprava ATM objektu](https://github.com/proarc/proarc/wiki/API-dokumentace#%C3%BAprava-atm-objektu)
  * [Převody modelů](https://github.com/proarc/proarc/wiki/API-dokumentace#p%C5%99evody-model%C5%AF)
    * [Titul Sbírky výstřižků na Vícesvazkovou monografii](https://github.com/proarc/proarc/wiki/API-dokumentace#titul-sb%C3%ADrky-v%C3%BDst%C5%99i%C5%BEk%C5%AF-na-v%C3%ADcesvazkovou-monografii)
    * [Výstřižek na Svazek monografie](https://github.com/proarc/proarc/wiki/API-dokumentace#v%C3%BDst%C5%99i%C5%BEek-na-svazek-monografie)
    * [K4 monografie na Svazek monografie](https://github.com/proarc/proarc/wiki/API-dokumentace#k4-monografie-na-svazek-monografie)
    * [K4 Svazek vícedílné monografie na Svazek monografie](https://github.com/proarc/proarc/wiki/API-dokumentace#k4-svazek-v%C3%ADced%C3%ADln%C3%A9-monografie-na-svazek-monografie)
    * [K4 Číslo periodika na Číslo periodika](https://github.com/proarc/proarc/wiki/API-dokumentace#k4-%C4%8D%C3%ADslo-periodika-na-%C4%8D%C3%ADslo-periodika)
    * [K4 periodikum na periodikum](https://github.com/proarc/proarc/wiki/API-dokumentace#k4-periodikum-na-periodikum)
    * [K4 ročník periodika na ročník periodika](https://github.com/proarc/proarc/wiki/API-dokumentace#k4-ro%C4%8Dn%C3%ADk-periodika-na-ro%C4%8Dn%C3%ADk-periodika)
    * [NDK mapa na STT mapu](https://github.com/proarc/proarc/wiki/API-dokumentace#ndk-mapa-na-stt-mapu)
    * [NDK kapitola na STT Kapitolu](https://github.com/proarc/proarc/wiki/API-dokumentace#ndk-kapitola-na-stt-kapitolu)
    * [NDK Příloha monografie na STT přílohu monografie](https://github.com/proarc/proarc/wiki/API-dokumentace#ndk-p%C5%99%C3%ADloha-monografie-na-stt-p%C5%99%C3%ADlohu-monografie)
    * [NDK Vícedílná monografie na Titul sbírky výstřižků](https://github.com/proarc/proarc/wiki/API-dokumentace#ndk-v%C3%ADced%C3%ADln%C3%A1-monografie-na-titul-sb%C3%ADrky-v%C3%BDst%C5%99i%C5%BEk%C5%AF)
    * [NDK vícesvazek na NDK svazek monografie](https://github.com/proarc/proarc/wiki/API-dokumentace#ndk-v%C3%ADcesvazek-na-ndk-svazek-monografie)
    * [NDK Svazek monografie na Výstřižek](https://github.com/proarc/proarc/wiki/API-dokumentace#ndk-svazek-monografie-na-v%C3%BDst%C5%99i%C5%BEek)
    * [NDK Svazek monografie na NDK Vícesvazek](https://github.com/proarc/proarc/wiki/API-dokumentace#ndk-svazek-monografie-na-ndk-v%C3%ADcesvazek)
    * [NDK Svazek monografie na STT svazek monografie](https://github.com/proarc/proarc/wiki/API-dokumentace#ndk-svazek-monografie-na-stt-svazek-monografie)
    * [NDK hudebnina na STT hudebninu](https://github.com/proarc/proarc/wiki/API-dokumentace#ndk-hudebnina-na-stt-hudebninu)
    * [NDK strana na Stranu](https://github.com/proarc/proarc/wiki/API-dokumentace#ndk-strana-na-stranu)
    * [NDK strana na STT stranu](https://github.com/proarc/proarc/wiki/API-dokumentace#ndk-strana-na-stt-stranu)
    * [NDK obraz na STT grafika](https://github.com/proarc/proarc/wiki/API-dokumentace#ndk-obraz-na-stt-grafika)
    * [STT mapu na NDK mapu](https://github.com/proarc/proarc/wiki/API-dokumentace#stt-mapu-na-ndk-mapu)
    * [STT kapitola na NDK kapitolu](https://github.com/proarc/proarc/wiki/API-dokumentace#stt-kapitola-na-ndk-kapitolu)
    * [STT Grafika na NDK Obraz](https://github.com/proarc/proarc/wiki/API-dokumentace#stt-grafika-na-ndk-obraz)
    * [STT příloha monografie na NDK přílohu monografie](https://github.com/proarc/proarc/wiki/API-dokumentace#stt-p%C5%99%C3%ADloha-monografie-na-ndk-p%C5%99%C3%ADlohu-monografie)
    * [STT Svazek monografie na NDK Svazek monografie](https://github.com/proarc/proarc/wiki/API-dokumentace#stt-svazek-monografie-na-ndk-svazek-monografie)
    * [STT hudebnina na NDK hudebninu](https://github.com/proarc/proarc/wiki/API-dokumentace#stt-hudebnina-na-ndk-hudebninu)
    * [Strana na NDK stranu](https://github.com/proarc/proarc/wiki/API-dokumentace#strana-na-ndk-stranu)
    * [STT Strana na NDK stranu](https://github.com/proarc/proarc/wiki/API-dokumentace#stt-strana-na-ndk-stranu)
  * [Zkopírování objektu](https://github.com/proarc/proarc/wiki/API-dokumentace#zkop%C3%ADrov%C3%A1n%C3%AD-objektu)
  * [Vytvoření PIDu](https://github.com/proarc/proarc/wiki/API-dokumentace#vytvo%C5%99en%C3%AD-pidu)
  * [Zobrazení DublinCoru](https://github.com/proarc/proarc/wiki/API-dokumentace#zobrazen%C3%AD-dublincoru)
  * [Změna dublinCoru](https://github.com/proarc/proarc/wiki/API-dokumentace#zm%C4%9Bna-dublincoru)
  * [Zobrazení přílohy](https://github.com/proarc/proarc/wiki/API-dokumentace#zobrazen%C3%AD-p%C5%99%C3%ADlohy)
  * [Nahrání nového souboru](https://github.com/proarc/proarc/wiki/API-dokumentace#nahr%C3%A1n%C3%AD-nov%C3%A9ho-souboru)
  * [Smazání souboru](https://github.com/proarc/proarc/wiki/API-dokumentace#smaz%C3%A1n%C3%AD-souboru)
  * [Zobrazení FULL rozlišení souboru](https://github.com/proarc/proarc/wiki/API-dokumentace#zobrazen%C3%AD-full-rozli%C5%A1en%C3%AD-souboru)
  * [Vygenerování JP2](https://github.com/proarc/proarc/wiki/API-dokumentace#vygenerov%C3%A1n%C3%AD-jp2)
  * [Zamčení objektu](https://github.com/proarc/proarc/wiki/API-dokumentace#zam%C4%8Den%C3%AD-objektu)
  * [Zobrazení potomků](https://github.com/proarc/proarc/wiki/API-dokumentace#zobrazen%C3%AD-potomk%C5%AF)
  * [Přidání potomku](https://github.com/proarc/proarc/wiki/API-dokumentace#p%C5%99id%C3%A1n%C3%AD-potomku)
  * [Přidání potomků](https://github.com/proarc/proarc/wiki/API-dokumentace#p%C5%99id%C3%A1n%C3%AD-potomk%C5%AF)
  * [Úprava potomků](https://github.com/proarc/proarc/wiki/API-dokumentace#%C3%BAprava-potomk%C5%AF)
  * [Rozřazení potomků](https://github.com/proarc/proarc/wiki/API-dokumentace#roz%C5%99azen%C3%AD-potomk%C5%AF)
  * [Smazání objektů](https://github.com/proarc/proarc/wiki/API-dokumentace#smaz%C3%A1n%C3%AD-objekt%C5%AF-1)
  * [Přesunutí objektu](https://github.com/proarc/proarc/wiki/API-dokumentace#p%C5%99esunut%C3%AD-objektu)
  * [Převod objektu](https://github.com/proarc/proarc/wiki/API-dokumentace#p%C5%99evod-objektu)
  * [Zobrazení všech modelů](https://github.com/proarc/proarc/wiki/API-dokumentace#zobrazen%C3%AD-v%C5%A1ech-model%C5%AF)
  * [Přidání authorit](https://github.com/proarc/proarc/wiki/API-dokumentace#p%C5%99id%C3%A1n%C3%AD-authorit)
  * [Hromadná editace objektů](https://github.com/proarc/proarc/wiki/API-dokumentace#hromadn%C3%A1-editace-objekt%C5%AF)
  * [Přidání závorek k číslu strany](https://github.com/proarc/proarc/wiki/API-dokumentace#p%C5%99id%C3%A1n%C3%AD-z%C3%A1vorek-k-%C4%8D%C3%ADslu-strany)
  * [Úprava metadat](https://github.com/proarc/proarc/wiki/API-dokumentace#%C3%BAprava-metadat)
  * [Úprava metadat](https://github.com/proarc/proarc/wiki/API-dokumentace#%C3%BAprava-metadat)
  * [Editace více stránek](https://github.com/proarc/proarc/wiki/API-dokumentace#editace-v%C3%ADce-str%C3%A1nek)
  * [Zkopírování metadat stránky](https://github.com/proarc/proarc/wiki/API-dokumentace#zkop%C3%ADrov%C3%A1n%C3%AD-metadat-str%C3%A1nky)
  * [Zkopírování metadat stránky](https://github.com/proarc/proarc/wiki/API-dokumentace#zkop%C3%ADrov%C3%A1n%C3%AD-metadat-str%C3%A1nky-1)
  * [Zobrazení MODS XML objektu](https://github.com/proarc/proarc/wiki/API-dokumentace#zobrazen%C3%AD-mods-xml-objektu)
  * [Odebrání závorek čísla strany](https://github.com/proarc/proarc/wiki/API-dokumentace#odebr%C3%A1n%C3%AD-z%C3%A1vorek-%C4%8D%C3%ADsla-strany)
  * [Validace](https://github.com/proarc/proarc/wiki/API-dokumentace#validace)
  * [Zobrazení OCR](https://github.com/proarc/proarc/wiki/API-dokumentace#zobrazen%C3%AD-ocr)
  * [Update OCR](https://github.com/proarc/proarc/wiki/API-dokumentace#update-ocr)
  * [Zobrazení Preview](https://github.com/proarc/proarc/wiki/API-dokumentace#zobrazen%C3%AD-preview)
  * [Zobrazení Poznámky](https://github.com/proarc/proarc/wiki/API-dokumentace#zobrazen%C3%AD-pozn%C3%A1mky)
  * [Úprava poznámky](https://github.com/proarc/proarc/wiki/API-dokumentace#%C3%BAprava-pozn%C3%A1mky)
  * [Zobrazení RAW souboru](https://github.com/proarc/proarc/wiki/API-dokumentace#zobrazen%C3%AD-raw-souboru)
  * [Reindexace objektu](https://github.com/proarc/proarc/wiki/API-dokumentace#reindexace-objektu)
  * [Vyhledání objektu](https://github.com/proarc/proarc/wiki/API-dokumentace#vyhled%C3%A1n%C3%AD-objektu)
  * [Zobrazení daného profilu](https://github.com/proarc/proarc/wiki/API-dokumentace#zobrazen%C3%AD-dan%C3%A9ho-profilu)
  * [Zobrazení technický medatadt AES](https://github.com/proarc/proarc/wiki/API-dokumentace#zobrazen%C3%AD-technick%C3%BD-medatadt-aes)
  * [Úprava technických metadata AES](https://github.com/proarc/proarc/wiki/API-dokumentace#%C3%BAprava-technick%C3%BDch-metadata-aes)
  * [Zobrazení technických metadata AESXML](https://github.com/proarc/proarc/wiki/API-dokumentace#zobrazen%C3%AD-technick%C3%BDch-metadata-aesxml)
  * [Zobrazení technických metadata Coding Hisotry](https://github.com/proarc/proarc/wiki/API-dokumentace#zobrazen%C3%AD-technick%C3%BDch-metadata-coding-hisotry)
  * [Úprava technických metadata Coding History](https://github.com/proarc/proarc/wiki/API-dokumentace#%C3%BAprava-technick%C3%BDch-metadata-coding-history)
  * [Zobrazení technických metadata Coding History XML](https://github.com/proarc/proarc/wiki/API-dokumentace#zobrazen%C3%AD-technick%C3%BDch-metadata-coding-history-xml)
  * [Zobrazení technických metadata Premis](https://github.com/proarc/proarc/wiki/API-dokumentace#zobrazen%C3%AD-technick%C3%BDch-metadata-premis)
  * [Úprava technických metadata Premis](https://github.com/proarc/proarc/wiki/API-dokumentace#%C3%BAprava-technick%C3%BDch-metadata-premis)
  * [Zobrazení THUMB souboru](https://github.com/proarc/proarc/wiki/API-dokumentace#zobrazen%C3%AD-thumb-souboru)
  * [Odemčení objektu](https://github.com/proarc/proarc/wiki/API-dokumentace#odem%C4%8Den%C3%AD-objektu)
  * [Update všech objektů](https://github.com/proarc/proarc/wiki/API-dokumentace#update-v%C5%A1ech-objekt%C5%AF)
  * [Aktualizace NDK Článku](https://github.com/proarc/proarc/wiki/API-dokumentace#aktualizace-ndk-%C4%8Dl%C3%A1nku)
  * [Aktualizace NDK strany](https://github.com/proarc/proarc/wiki/API-dokumentace#aktualizace-ndk-strany)
  * [Přidělení URN:NBN](https://github.com/proarc/proarc/wiki/API-dokumentace#p%C5%99id%C4%9Blen%C3%AD-urnnbn)
* Správa uživatelů
  * [User](https://github.com/proarc/proarc/wiki/API-dokumentace#user)
  * [Zobrazení dat o uživateli](https://github.com/proarc/proarc/wiki/API-dokumentace#zobrazen%C3%AD-dat-o-u%C5%BEivateli)
  * [Založení nového uživatele](https://github.com/proarc/proarc/wiki/API-dokumentace#zalo%C5%BEen%C3%AD-nov%C3%A9ho-u%C5%BEivatele)
  * [Úprava uživatele](https://github.com/proarc/proarc/wiki/API-dokumentace#%C3%BAprava-u%C5%BEivatele)
  * [Získání oprávnění uživatele](https://github.com/proarc/proarc/wiki/API-dokumentace#z%C3%ADsk%C3%A1n%C3%AD-opr%C3%A1vn%C4%9Bn%C3%AD-u%C5%BEivatele)
* Kramerius objekt
  * [Získání objektu Krameria](https://github.com/proarc/proarc/wiki/API-dokumentace#z%C3%ADsk%C3%A1n%C3%AD-objektu-krameria)
  * [Import do Krameria](https://github.com/proarc/proarc/wiki/API-dokumentace#import-do-krameria)
  * [Import do ProArcu](https://github.com/proarc/proarc/wiki/API-dokumentace#import-do-proarcu)
  * [Aktualizace Mods](https://github.com/proarc/proarc/wiki/API-dokumentace#aktualizace-mods)
  * [Zobrazení obrazu z Krameria](https://github.com/proarc/proarc/wiki/API-dokumentace#zobrazen%C3%AD-obrazu-z-krameria)
  * [Zobrazení Medatad MODS z Krameria](https://github.com/proarc/proarc/wiki/API-dokumentace#zobrazen%C3%AD-medatad-mods-z-krameria)
* [Workflow](https://github.com/proarc/proarc/wiki/API-dokumentace#workflow)
  * [Informace o záměru](https://github.com/proarc/proarc/wiki/API-dokumentace#informace-o-z%C3%A1m%C4%9Bru)
  * [Založení záměru](https://github.com/proarc/proarc/wiki/API-dokumentace#zalo%C5%BEen%C3%AD-z%C3%A1m%C4%9Bru)
  * [Změna záměru](https://github.com/proarc/proarc/wiki/API-dokumentace#zm%C4%9Bna-z%C3%A1m%C4%9Bru)
  * [Zobrazení materiálu](https://github.com/proarc/proarc/wiki/API-dokumentace#zobrazen%C3%AD-materi%C3%A1lu)
  * [Update Materiálu](https://github.com/proarc/proarc/wiki/API-dokumentace#update-materi%C3%A1lu)
  * [Zobrazení Metadat MODS záměru](https://github.com/proarc/proarc/wiki/API-dokumentace#zobrazen%C3%AD-metadat-mods-z%C3%A1m%C4%9Bru)
  * [Založení MODS záměru](https://github.com/proarc/proarc/wiki/API-dokumentace#zalo%C5%BEen%C3%AD-mods-z%C3%A1m%C4%9Bru)
  * [Zobrazení parametrů záměru](https://github.com/proarc/proarc/wiki/API-dokumentace#zobrazen%C3%AD-parametr%C5%AF-z%C3%A1m%C4%9Bru)
  * [Zobrazení povolených profilů](https://github.com/proarc/proarc/wiki/API-dokumentace#zobrazen%C3%AD-povolen%C3%BDch-profil%C5%AF)
  * [Zobrazení Kroků záměru](https://github.com/proarc/proarc/wiki/API-dokumentace#zobrazen%C3%AD-krok%C5%AF-z%C3%A1m%C4%9Bru)
  * [Založení kroku záměru](https://github.com/proarc/proarc/wiki/API-dokumentace#zalo%C5%BEen%C3%AD-kroku-z%C3%A1m%C4%9Bru)
  * [Update kroku záměru](https://github.com/proarc/proarc/wiki/API-dokumentace#update-kroku-z%C3%A1m%C4%9Bru)
* Zařízení
  * [Zobrazení metadat zařízení](https://github.com/proarc/proarc/wiki/API-dokumentace#zobrazen%C3%AD-metadat-za%C5%99%C3%ADzen%C3%AD)
  * [Založení nového zařízení](https://github.com/proarc/proarc/wiki/API-dokumentace#zalo%C5%BEen%C3%AD-nov%C3%A9ho-za%C5%99%C3%ADzen%C3%AD)
  * [Úprava zařízení](https://github.com/proarc/proarc/wiki/API-dokumentace#%C3%BAprava-za%C5%99%C3%ADzen%C3%AD)
  * [Smazání zařízení](https://github.com/proarc/proarc/wiki/API-dokumentace#smaz%C3%A1n%C3%AD-za%C5%99%C3%ADzen%C3%AD)
* Solr
  * [Indexace objektů do SOLRu](https://github.com/proarc/proarc/wiki/API-dokumentace#indexace-objekt%C5%AF-do-solru)
  * [Indexace objektu do SOLRu](https://github.com/proarc/proarc/wiki/API-dokumentace#indexace-objektu-do-solru)
* Ostatní
  * [Informace o aplikaci](https://github.com/proarc/proarc/wiki/API-dokumentace#informace-o-aplikaci)
  * [Lokalizace](https://github.com/proarc/proarc/wiki/API-dokumentace#lokalizace)
  * [Zobrazení hodnot do comboboxu](https://github.com/proarc/proarc/wiki/API-dokumentace#zobrazen%C3%AD-hodnot-do-comboboxu)
  * [Zobrazení všech authorit](https://github.com/proarc/proarc/wiki/API-dokumentace#zobrazen%C3%AD-v%C5%A1ech-authorit)
  * [Získání authorit](https://github.com/proarc/proarc/wiki/API-dokumentace#z%C3%ADsk%C3%A1n%C3%AD-authorit)
  * [Zobrazení profilů importu](https://github.com/proarc/proarc/wiki/API-dokumentace#zobrazen%C3%AD-profil%C5%AF-importu)
  * [Zobrazení registrátorů URN:NBN](https://github.com/proarc/proarc/wiki/API-dokumentace#zobrazen%C3%AD-registr%C3%A1tor%C5%AF-urnnbn)

## Export

### Aleph
```properties
  /export/alephexport:
    get:
      summary: "GET export/alephexport"
      operationId: "alephExportState"
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                type: "array"
                items:
                  type: "string"
```

### Archive
```properties
  /export/archive:
    post:
      summary: "POST export/archive"
      operationId: "newArchive"
      requestBody:
        content:
          '*/*':
            schema:
              required:
              - "pid"
              - "package"
              - "ignoreMissingUrnNbn"
              - "isBagit"
              properties:
                pid:
                  type: "array"
                  items:
                    type: "string"
                package:
                  type: "string"
                ignoreMissingUrnNbn:
                  type: "boolean"
                isBagit:
                  type: "boolean"
        required: true
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### Cejsh
```properties
  /export/cejsh:
    post:
      summary: "POST export/cejsh"
      operationId: "newCejshExport"
      requestBody:
        content:
          '*/*':
            schema:
              required:
              - "pid"
              properties:
                pid:
                  type: "array"
                  items:
                    type: "string"
        required: true
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```


### Crossref
```properties
    /export/crossref:
    post:
      summary: "POST export/crossref"
      operationId: "newCrossrefExport"
      requestBody:
        content:
          '*/*':
            schema:
              required:
              - "pid"
              properties:
                pid:
                  type: "array"
                  items:
                    type: "string"
        required: true
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### Datastream
```properties
  /export/datastream:
    post:
      summary: "POST export/datastream"
      operationId: "datastream"
      requestBody:
        content:
          '*/*':
            schema:
              required:
              - "pid"
              - "dsid"
              - "hierarchy"
              properties:
                pid:
                  type: "array"
                  items:
                    type: "string"
                dsid:
                  type: "array"
                  items:
                    type: "string"
                hierarchy:
                  type: "boolean"
        required: true
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"

```


### Desa
```properties
  /export/desa:
    get:
      summary: "GET export/desa"
      operationId: "getDesaExport"
      parameters:
      - name: "token"
        in: "query"
        required: true
        schema:
          type: "string"
      responses:
        "200":
          description: "OK"
          content:
            application/octet-stream:
              schema:
                $ref: "#/components/schemas/Response"

  /export/desa:
    post:
      summary: "POST export/desa"
      operationId: "newDesaExport"
      requestBody:
        content:
          '*/*':
            schema:
              required:
              - "pid"
              - "hierarchy"
              - "forDownload"
              - "dryRun"
              properties:
                pid:
                  type: "array"
                  items:
                    type: "string"
                hierarchy:
                  type: "boolean"
                forDownload:
                  type: "boolean"
                dryRun:
                  type: "boolean"
        required: true
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
				
```

### Kramerius 
```properties
  /export/kramerius4:
    get:
      summary: "GET export/kramerius4"
      operationId: "krameriusInstances"
      parameters:
      - name: "krameriusInstanceId"
        in: "query"
        required: true
        schema:
          type: "string"
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
				
  /export/kramerius4:
    post:
      summary: "POST export/kramerius4"
      operationId: "kramerius4"
      requestBody:
        content:
          '*/*':
            schema:
              required:
              - "pid"
              - "policy"
              - "hierarchy"
              - "krameriusInstance"
              properties:
                pid:
                  type: "array"
                  items:
                    type: "string"
                policy:
                  type: "string"
                collection:
                  type: "array"
                  items:
                    type: "string"
                hierarchy:
                  type: "boolean"
                krameriusInstance:
                  type: "string"
                updateMods:
                  type: "boolean"
                  default: false
        required: true
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"

```

Odpověď pro instance Krameria 7 obsahuje také seznam aktuálních sbírek:

```properties
KrameriusDescriptor:
  properties:
    krameriusInstanceCollections:
      type: "array"
      items:
        properties:
          pid:
            type: "string"
          names:
            type: "object"
            additionalProperties:
              type: "string"
          descriptions:
            type: "object"
            additionalProperties:
              type: "string"
```

### Kwis
```properties
  /export/kwis:
    post:
      summary: "POST export/kwis"
      operationId: "newKwisExport"
      requestBody:
        content:
          '*/*':
            schema:
              required:
              - "pid"
              - "policy"
              - "hierarchy"
              properties:
                pid:
                  type: "array"
                  items:
                    type: "string"
                policy:
                  type: "string"
                hierarchy:
                  type: "boolean"
        required: true
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
				
```

### Ndk
```properties
  /export/ndk:
    post:
      summary: "POST export/ndk"
      operationId: "newNdkExport"
      requestBody:
        content:
          '*/*':
            schema:
              required:
              - "pid"
              - "package"
              - "ignoreMissingUrnNbn"
              - "isBagit"
              properties:
                pid:
                  type: "array"
                  items:
                    type: "string"
                package:
                  type: "string"
                ignoreMissingUrnNbn:
                  type: "boolean"
                isBagit:
                  type: "boolean"
                collection:
                  type: "array"
                  items:
                    type: "string"
        required: true
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### Reexport
```properties				
  /export/reexport:
    post:
      summary: "POST export/reexport"
      operationId: "reexport"
      requestBody:
        content:
          '*/*':
            schema:
              required:
              - "id"
              properties:
                id:
                  type: "integer"
                  format: "int32"
        required: true
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
			
```

### Seznam validních exportů
```properties	
  /export/validExports:
    get:
      summary: "GET export/validExports"
      operationId: "validExports"
      parameters:
      - name: "model"
        in: "query"
        required: true
        schema:
          type: "string"
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
				
```

## BIBLIO KATALOG

### Seznam všech katalogů
```properties
   /bibliographies:
    get:
      summary: "GET bibliographies"
      operationId: "findCatalog"
      parameters:
      - name: "id"
        in: "query"
        required: true
        schema:
          type: "string"
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"

```

### Vyhledání v katalogu
```properties				
/bibliographies/query:
    get:
      summary: "GET bibliographies/query"
      operationId: "find"
      parameters:
      - name: "catalog"
        in: "query"
        required: true
        schema:
          type: "string"
      - name: "fieldName"
        in: "query"
        required: true
        schema:
          type: "string"
      - name: "value"
        in: "query"
        required: true
        schema:
          type: "string"
      responses:
        default:
          description: "Catalog search result. An empty entry array means that no records were found. Catalog failures use catalog.connection-failed, catalog.remote-error, catalog.transformation-failed, or catalog.search-failed error keys."
          content:
            application/json:
              schema:
                oneOf:
                - $ref: "#/components/schemas/metadataCatalogEntries"
                - $ref: "#/components/schemas/catalogErrorResponse"
```

## Import

### Seznam všech procesů
```properties	
  /import/batch:
    get:
      summary: "GET import/batch"
      operationId: "listBatches"
      parameters:
      - name: "id"
        in: "query"
        required: true
        schema:
          type: "integer"
          format: "int32"
      - name: "state"
        in: "query"
        required: true
        schema:
          type: "array"
      - name: "createFrom"
        in: "query"
        required: true
        schema:
          type: "object"
      - name: "createTo"
        in: "query"
        required: true
        schema:
          type: "object"
      - name: "modifiedFrom"
        in: "query"
        required: true
        schema:
          type: "object"
      - name: "modifiedTo"
        in: "query"
        required: true
        schema:
          type: "object"
      - name: "description"
        in: "query"
        required: true
        schema:
          type: "string"
      - name: "profile"
        in: "query"
        required: true
        schema:
          type: "string"
      - name: "userId"
        in: "query"
        required: true
        schema:
          type: "integer"
          format: "int32"
      - name: "priority"
        in: "query"
        required: true
        schema:
          type: "string"
      - name: "_startRow"
        in: "query"
        required: true
        schema:
          type: "integer"
          format: "int32"
      - name: "_size"
        in: "query"
        required: true
        schema:
          type: "integer"
          format: "int32"
      - name: "_sortBy"
        in: "query"
        required: true
        schema:
          type: "string"
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### Úprava procesu
```properties	
    put:
      summary: "PUT import/batch"
      operationId: "updateBatch"
      requestBody:
        content:
          '*/*':
            schema:
              required:
              - "id"
              - "parentPid"
              - "state"
              - "profile"
              properties:
                id:
                  type: "integer"
                  format: "int32"
                parentPid:
                  type: "string"
                state:
                  type: "string"
                  enum:
                  - "EMPTY"
                  - "LOADING"
                  - "LOADING_FAILED"
                  - "LOADED"
                  - "INGESTING"
                  - "INGESTING_FAILED"
                  - "INGESTED"
                  - "STOPPED"
                  - "EXPORTING"
                  - "EXPORT_FAILED"
                  - "EXPORT_DONE"
                  - "REINDEXING"
                  - "REINDEX_FAILED"
                  - "REINDEX_DONE"
                  - "UPLOADING"
                  - "UPLOAD_FAILED"
                  - "UPLOAD_DONE"
                profile:
                  type: "string"
        required: true
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### Nový importní proces
```properties	
  /import/batch:
    post:
      summary: "POST import/batch"
      operationId: "newBatch"
      requestBody:
        content:
          '*/*':
            schema:
              required:
              - "folderPath"
              - "device"
              - "indices"
              - "profile"
              - "priority"
              properties:
                folderPath:
                  type: "string"
                device:
                  type: "string"
                indices:
                  type: "boolean"
                profile:
                  type: "string"
                priority:
                  type: "string"
        required: true
      responses:
        "200":
          description: "OK"
          content:
            application/xml:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### Seznam všech objektů v importní dávce
```properties	
  /import/batch/item:
    get:
      summary: "GET import/batch/item"
      operationId: "listBatchItems"
      parameters:
      - name: "batchId"
        in: "query"
        required: true
        schema:
          type: "integer"
          format: "int32"
      - name: "pid"
        in: "query"
        required: true
        schema:
          type: "string"
      - name: "_startRow"
        in: "query"
        required: true
        schema:
          type: "integer"
          format: "int32"
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### Smazání objektů z importní dávky
```
  /import/batch/item:
    delete:
      summary: "DELETE import/batch/item"
      operationId: "deleteBatchItem"
      responses:
        "200":
          description: "OK"
          content:
            '*/*':
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### Smazání objektů z importní dávky
```
  /import/batch/item:
    delete:
      summary: "DELETE import/batch/item"
      operationId: "deleteBatchItem"
      parameters:
      - name: "batchId"
        in: "query"
        required: true
        schema:
          type: "integer"
          format: "int32"
      - name: "pid"
        in: "query"
        required: true
        schema:
          type: "array"
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### Odemčení již iportované složky
```
  /import/batch/unlockFolder:
    post:
      summary: "POST import/batch/unlockFolder"
      operationId: "unlockFolder"
      requestBody:
        content:
          '*/*':
            schema:
              required:
              - "folderPath"
              - "id"
              properties:
                folderPath:
                  type: "string"
                id:
                  type: "integer"
                  format: "int32"
        required: true
      responses:
        "200":
          description: "OK"
          content:
            application/xml:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### Zastavení importní dávky
```
  /import/batchStopped:
    post:
      summary: "POST import/batchStopped"
      operationId: "stopBatch"
      requestBody:
        content:
          '*/*':
            schema:
              required:
              - "id"
              properties:
                id:
                  type: "integer"
                  format: "int32"
        required: true
      responses:
        "200":
          description: "OK"
          content:
            application/xml:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### Seznam všech dávek podle paramertu
```
  /import/batches:
    post:
      summary: "POST import/batches"
      operationId: "newBatches"
      requestBody:
        content:
          '*/*':
            schema:
              required:
              - "folderPath"
              - "device"
              - "indices"
              - "profile"
              - "priority"
              properties:
                folderPath:
                  type: "string"
                device:
                  type: "string"
                indices:
                  type: "boolean"
                profile:
                  type: "string"
                priority:
                  type: "string"
        required: true
      responses:
        "200":
          description: "OK"
          content:
            application/xml:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### Obsah importní složky
```
  /import/folder:
    get:
      summary: "GET import/folder"
      operationId: "listFolder"
      parameters:
      - name: "folder"
        in: "query"
        required: true
        schema:
          type: "string"
      - name: "profile"
        in: "query"
        required: true
        schema:
          type: "string"
      - name: "_startRow"
        in: "query"
        required: true
        schema:
          type: "integer"
          format: "int32"
          default: "-1"
      responses:
        "200":
          description: "OK"
          content:
            application/xml:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### Generování nové OCR a ALTO mimo import
```
  /import/generate:
    post:
      summary: "POST import/generate"
      operationId: "newBatch"
      requestBody:
        content:
          '*/*':
            schema:
              required:
              - "folderPath"
              properties:
                folderPath:
                  type: "string"
        required: true
      responses:
        "200":
          description: "OK"
          content:
            application/xml:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### Seznam batche, ktere se načítají
```
  /import/processingBatches:
    get:
      summary: "GET import/processingBatches"
      operationId: "listProcessingBatches"
      parameters:
      - name: "state"
        in: "query"
        required: true
        schema:
          type: "array"
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### OBJEKTY

### Založení nového objektu
```
  /object:
    post:
      summary: "POST object"
      operationId: "newObject"
      requestBody:
        content:
          '*/*':
            schema:
              required:
              - "model"
              - "pid"
              - "parent"
              - "seriesDateFrom"
              - "seriesDateTo"
              - "seriesDaysIncluded"
              - "seriesPartNumberFrom"
              - "xml"
              - "jobId"
              - "catalogId"
              - "createObject"
              - "validate"
              properties:
                model:
                  type: "string"
                pid:
                  type: "string"
                parent:
                  type: "string"
                seriesDateFrom:
                  $ref: "#/components/schemas/LocalDateParam"
                seriesDateTo:
                  $ref: "#/components/schemas/LocalDateParam"
                seriesDaysIncluded:
                  type: "array"
                  items:
                    type: "integer"
                    format: "int32"
                seriesPartNumberFrom:
                  type: "integer"
                  format: "int32"
                seriesSigla:
                  type: "string"
                seriesBarcode:
                  type: "string"
                xml:
                  type: "string"
                jobId:
                  $ref: "#/components/schemas/BigDecimal"
                catalogId:
                  type: "string"
                createObject:
                  type: "boolean"
                validate:
                  type: "boolean"
        required: true
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### Smazání objektů
```
  /object:
    delete:
      summary: "DELETE object"
      operationId: "deleteObject"
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### Smazání objektu
```
  /object:
    delete:
      summary: "DELETE object"
      operationId: "deleteObject"
      parameters:
      - name: "pid"
        in: "query"
        required: true
        schema:
          type: "array"
      - name: "hierarchy"
        in: "query"
        required: true
        schema:
          type: "boolean"
          default: "true"
      - name: "purge"
        in: "query"
        required: true
        schema:
          type: "boolean"
          default: "false"
      - name: "restore"
        in: "query"
        required: true
        schema:
          type: "boolean"
          default: "false"
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### Zobrazení ATM objektu
```
  /object/atm:
    get:
      summary: "GET object/atm"
      operationId: "getAtm"
      parameters:
      - name: "pid"
        in: "query"
        required: true
        schema:
          type: "string"
      - name: "batchId"
        in: "query"
        required: true
        schema:
          type: "integer"
          format: "int32"
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### Úprava ATM objektu
```
  /object/atm:
    put:
      summary: "PUT object/atm"
      operationId: "updateAtm"
      requestBody:
        content:
          '*/*':
            schema:
              required:
              - "pid"
              - "batchId"
              - "owner"
              - "device"
              - "organization"
              - "status"
              - "userProcessor"
              - "model"
              - "donator"
              properties:
                pid:
                  type: "array"
                  items:
                    type: "string"
                batchId:
                  type: "integer"
                  format: "int32"
                owner:
                  type: "string"
                device:
                  type: "string"
                organization:
                  type: "string"
                status:
                  type: "string"
                userProcessor:
                  type: "string"
                model:
                  type: "string"
                donator:
                  type: "string"
        required: true
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### Převody modelů

### Titul Sbírky výstřižků na Vícesvazkovou monografii
```
  /object/changeClippingsTitleToNdkMonographTitle:
    post:
      summary: "POST object/changeClippingsTitleToNdkMonographTitle"
      operationId: "changeClippingsTitleToNdkMonographTitle"
      requestBody:
        content:
          '*/*':
            schema:
              required:
              - "pid"
              properties:
                pid:
                  type: "array"
                  items:
                    type: "string"
        required: true
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### Výstřižek na Svazek monografie
```
  /object/changeClippingsVolumeToNdkMonographVolume:
    post:
      summary: "POST object/changeClippingsVolumeToNdkMonographVolume"
      operationId: "changeClippingsVolumeToNdkMonographVolume"
      requestBody:
        content:
          '*/*':
            schema:
              required:
              - "pid"
              properties:
                pid:
                  type: "array"
                  items:
                    type: "string"
        required: true
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### K4 monografie na Svazek monografie
```
  /object/changeK4MonographToNdkMonographVolume:
    post:
      summary: "POST object/changeK4MonographToNdkMonographVolume"
      operationId: "changeK4MonographToNdkMonographVolume"
      requestBody:
        content:
          '*/*':
            schema:
              required:
              - "pid"
              properties:
                pid:
                  type: "array"
                  items:
                    type: "string"
        required: true
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### K4 Svazek vícedílné monografie na Svazek monografie
```
  /object/changeK4MonographUnitToNdkMonographVolume:
    post:
      summary: "POST object/changeK4MonographUnitToNdkMonographVolume"
      operationId: "changeK4MonographUnitToNdkMonographVolume"
      requestBody:
        content:
          '*/*':
            schema:
              required:
              - "pid"
              properties:
                pid:
                  type: "array"
                  items:
                    type: "string"
        required: true
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### K4 Číslo periodika na Číslo periodika
```
  /object/changeK4PeriodicalIssueToNdkPeriodicalIssue:
    post:
      summary: "POST object/changeK4PeriodicalIssueToNdkPeriodicalIssue"
      operationId: "changeK4PeriodicalIssueToNdkPeriodicalIssue"
      requestBody:
        content:
          '*/*':
            schema:
              required:
              - "pid"
              properties:
                pid:
                  type: "array"
                  items:
                    type: "string"
        required: true
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### K4 periodikum na periodikum
```
  /object/changeK4PeriodicalToNdkPeriodical:
    post:
      summary: "POST object/changeK4PeriodicalToNdkPeriodical"
      operationId: "changeK4PeriodicalToNdkPeriodical"
      requestBody:
        content:
          '*/*':
            schema:
              required:
              - "pid"
              properties:
                pid:
                  type: "array"
                  items:
                    type: "string"
        required: true
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### K4 ročník periodika na ročník periodika
```
  /object/changeK4PeriodicalVolumeToNdkPeriodicalVolume:
    post:
      summary: "POST object/changeK4PeriodicalVolumeToNdkPeriodicalVolume"
      operationId: "changeK4PeriodicalVolumeToNdkPeriodicalVolume"
      requestBody:
        content:
          '*/*':
            schema:
              required:
              - "pid"
              properties:
                pid:
                  type: "array"
                  items:
                    type: "string"
        required: true
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### NDK mapa na STT mapu
```
  /object/changeNdkCartographicToOldPrintCartographic:
    post:
      summary: "POST object/changeNdkCartographicToOldPrintCartographic"
      operationId: "changeNdkCartographicToOldprintCartographic"
      requestBody:
        content:
          '*/*':
            schema:
              required:
              - "pid"
              properties:
                pid:
                  type: "array"
                  items:
                    type: "string"
        required: true
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### NDK kapitola na STT Kapitolu
```
  /object/changeNdkChapterToOldPrintChapter:
    post:
      summary: "POST object/changeNdkChapterToOldPrintChapter"
      operationId: "changeNdkChapterToOldprintChapter"
      requestBody:
        content:
          '*/*':
            schema:
              required:
              - "pid"
              properties:
                pid:
                  type: "array"
                  items:
                    type: "string"
        required: true
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### NDK Příloha monografie na STT přílohu monografie
```
  /object/changeNdkMonographSupplementToOldPrintMonographSupplement:
    post:
      summary: "POST object/changeNdkMonographSupplementToOldPrintMonographSupplement"
      operationId: "changeNdkMonographSupplementToOldPrintSupplement"
      requestBody:
        content:
          '*/*':
            schema:
              required:
              - "pid"
              properties:
                pid:
                  type: "array"
                  items:
                    type: "string"
        required: true
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### NDK Vícedílná monografie na Titul sbírky výstřižků
```
  /object/changeNdkMonographTitleToClippingsTitle:
    post:
      summary: "POST object/changeNdkMonographTitleToClippingsTitle"
      operationId: "changeNdkMonographTitleToClippingsTitle"
      requestBody:
        content:
          '*/*':
            schema:
              required:
              - "pid"
              properties:
                pid:
                  type: "array"
                  items:
                    type: "string"
        required: true
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### NDK vícesvazek na NDK svazek monografie
```
  /object/changeNdkMonographTitleToNdkMonographVolume:
    post:
      summary: "POST object/changeNdkMonographTitleToNdkMonographVolume"
      operationId: "changeNdkMonographTitleToNdkMonographVolume"
      requestBody:
        content:
          '*/*':
            schema:
              required:
              - "pid"
              properties:
                pid:
                  type: "array"
                  items:
                    type: "string"
        required: true
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### NDK Svazek monografie na Výstřižek
```
  /object/changeNdkMonographVolumeToClippingsVolume:
    post:
      summary: "POST object/changeNdkMonographVolumeToClippingsVolume"
      operationId: "changeNdkMonographVolumeToClippingsVolume"
      requestBody:
        content:
          '*/*':
            schema:
              required:
              - "pid"
              properties:
                pid:
                  type: "array"
                  items:
                    type: "string"
        required: true
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### NDK Svazek monografie na NDK Vícesvazek
```
  /object/changeNdkMonographVolumeToNdkMonographTitle:
    post:
      summary: "POST object/changeNdkMonographVolumeToNdkMonographTitle"
      operationId: "changeNdkMonographVolumeToNdkMonographTitle"
      requestBody:
        content:
          '*/*':
            schema:
              required:
              - "pid"
              properties:
                pid:
                  type: "array"
                  items:
                    type: "string"
        required: true
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### NDK Svazek monografie na STT svazek monografie
```
  /object/changeNdkMonographVolumeToOldPrintMonographVolume:
    post:
      summary: "POST object/changeNdkMonographVolumeToOldPrintMonographVolume"
      operationId: "changeNdkMonographVolumeToOldprintMonographVolume"
      requestBody:
        content:
          '*/*':
            schema:
              required:
              - "pid"
              properties:
                pid:
                  type: "array"
                  items:
                    type: "string"
        required: true
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### NDK hudebnina na STT hudebninu
```
  /object/changeNdkMusicSheetToOldPrintMusicSheet:
    post:
      summary: "POST object/changeNdkMusicSheetToOldPrintMusicSheet"
      operationId: "changeNdkMusicsheetToOldprintMusicsheet"
      requestBody:
        content:
          '*/*':
            schema:
              required:
              - "pid"
              properties:
                pid:
                  type: "array"
                  items:
                    type: "string"
        required: true
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### NDK strana na Stranu
```
  /object/changeNdkPageToPage:
    post:
      summary: "POST object/changeNdkPageToPage"
      operationId: "changeNdkPageToPage"
      requestBody:
        content:
          '*/*':
            schema:
              required:
              - "pid"
              properties:
                pid:
                  type: "array"
                  items:
                    type: "string"
        required: true
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### NDK strana na STT stranu
```
  /object/changeNdkPageToSttPage:
    post:
      summary: "POST object/changeNdkPageToSttPage"
      operationId: "changeNdkPageToSttPage"
      requestBody:
        content:
          '*/*':
            schema:
              required:
              - "pid"
              properties:
                pid:
                  type: "array"
                  items:
                    type: "string"
        required: true
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### NDK obraz na STT grafika
```
  /object/changeNdkPictureToOldPrintGraphic:
    post:
      summary: "POST object/changeNdkPictureToOldPrintGraphic"
      operationId: "changeNdkPictureToOldprintGraphic"
      requestBody:
        content:
          '*/*':
            schema:
              required:
              - "pid"
              properties:
                pid:
                  type: "array"
                  items:
                    type: "string"
        required: true
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### STT mapu na NDK mapu
```
  /object/changeOldPrintCartographicToNdkCartographic:
    post:
      summary: "POST object/changeOldPrintCartographicToNdkCartographic"
      operationId: "changeOldprintCartographicToNdkCartographic"
      requestBody:
        content:
          '*/*':
            schema:
              required:
              - "pid"
              properties:
                pid:
                  type: "array"
                  items:
                    type: "string"
        required: true
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### STT kapitola na NDK kapitolu
```
  /object/changeOldPrintChapterToNdkChapter:
    post:
      summary: "POST object/changeOldPrintChapterToNdkChapter"
      operationId: "changeOldprintChapterToNdkChapter"
      requestBody:
        content:
          '*/*':
            schema:
              required:
              - "pid"
              properties:
                pid:
                  type: "array"
                  items:
                    type: "string"
        required: true
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### STT Grafika na NDK Obraz
```
  /object/changeOldPrintGraphicToNdkPicture:
    post:
      summary: "POST object/changeOldPrintGraphicToNdkPicture"
      operationId: "changeOldprintGraphicToNdkPicture"
      requestBody:
        content:
          '*/*':
            schema:
              required:
              - "pid"
              properties:
                pid:
                  type: "array"
                  items:
                    type: "string"
        required: true
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### STT příloha monografie na NDK přílohu monografie
```
  /object/changeOldPrintMonographSupplementToNdkMonographSupplement:
    post:
      summary: "POST object/changeOldPrintMonographSupplementToNdkMonographSupplement"
      operationId: "changeOldPrintSupplementToNdkMonographSupplement"
      requestBody:
        content:
          '*/*':
            schema:
              required:
              - "pid"
              properties:
                pid:
                  type: "array"
                  items:
                    type: "string"
        required: true
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### STT Svazek monografie na NDK Svazek monografie
```
  /object/changeOldPrintMonographVolumeToNdkMonographVolume:
    post:
      summary: "POST object/changeOldPrintMonographVolumeToNdkMonographVolume"
      operationId: "changeOldPrintMonographVolumeToNdkMonographVolume"
      requestBody:
        content:
          '*/*':
            schema:
              required:
              - "pid"
              properties:
                pid:
                  type: "array"
                  items:
                    type: "string"
        required: true
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### STT hudebnina na NDK hudebninu
```
  /object/changeOldPrintMusicSheetToNdkMusicSheet:
    post:
      summary: "POST object/changeOldPrintMusicSheetToNdkMusicSheet"
      operationId: "changeSttMusicsheetToNdkMusicsheet"
      requestBody:
        content:
          '*/*':
            schema:
              required:
              - "pid"
              properties:
                pid:
                  type: "array"
                  items:
                    type: "string"
        required: true
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### Strana na NDK stranu
```
  /object/changePageToNdkPage:
    post:
      summary: "POST object/changePageToNdkPage"
      operationId: "changePageToNdkPage"
      requestBody:
        content:
          '*/*':
            schema:
              required:
              - "pid"
              properties:
                pid:
                  type: "array"
                  items:
                    type: "string"
        required: true
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### STT Strana na NDK stranu
```
  /object/changeSttPageToNdkPage:
    post:
      summary: "POST object/changeSttPageToNdkPage"
      operationId: "changeSttPageToNdkPage"
      requestBody:
        content:
          '*/*':
            schema:
              required:
              - "pid"
              properties:
                pid:
                  type: "array"
                  items:
                    type: "string"
        required: true
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### Zkopírování objektu
```
  /object/copyObject:
    post:
      summary: "POST object/copyObject"
      operationId: "copyObject"
      requestBody:
        content:
          '*/*':
            schema:
              required:
              - "pid"
              - "batchId"
              - "model"
              properties:
                pid:
                  type: "string"
                batchId:
                  type: "integer"
                  format: "int32"
                model:
                  type: "string"
        required: true
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### Vytvoření PIDu
```
  /object/createPid:
    get:
      summary: "GET object/createPid"
      operationId: "createPid"
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/StringRecord"
```

### Zobrazení DublinCoru
```
  /object/dc:
    get:
      summary: "GET object/dc"
      operationId: "getDublinCore"
      parameters:
      - name: "pid"
        in: "query"
        required: true
        schema:
          type: "string"
      - name: "batchId"
        in: "query"
        required: true
        schema:
          type: "integer"
          format: "int32"
      responses:
        "200":
          description: "OK"
          content:
            application/xml:
              schema:
                $ref: "#/components/schemas/DublinCoreRecord"


  /object/dc:
    get:
      summary: "GET object/dc"
      operationId: "getDublinCoreJson"
      parameters:
      - name: "pid"
        in: "query"
        required: true
        schema:
          type: "string"
      - name: "batchId"
        in: "query"
        required: true
        schema:
          type: "integer"
          format: "int32"
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/DublinCoreRecord"
```

### Změna dublinCoru
```
  /object/dc:
    put:
      summary: "PUT object/dc"
      operationId: "updateDublinCore"
      requestBody:
        content:
          text/xml:
            schema:
              $ref: "#/components/schemas/DublinCoreRecord"
          application/xml:
            schema:
              $ref: "#/components/schemas/DublinCoreRecord"
        required: true
      responses:
        "200":
          description: "OK"
          content:
            application/xml:
              schema:
                $ref: "#/components/schemas/DublinCoreRecord"
```

### Zobrazení přílohy
```
  /object/dissemination:
    get:
      summary: "GET object/dissemination"
      operationId: "getDissemination"
      parameters:
      - name: "pid"
        in: "query"
        required: true
        schema:
          type: "string"
      - name: "batchId"
        in: "query"
        required: true
        schema:
          type: "integer"
          format: "int32"
      - name: "datastream"
        in: "query"
        required: true
        schema:
          type: "string"
      responses:
        "200":
          description: "OK"
          content:
            '*/*':
              schema:
                $ref: "#/components/schemas/Response"
```

### Nahrání nového souboru
```
  /object/dissemination:
    post:
      summary: "POST object/dissemination"
      operationId: "updateDissemination"
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### Smazání souboru
```
  /object/dissemination:
    delete:
      summary: "DELETE object/dissemination"
      operationId: "deleteDissemination"
      parameters:
      - name: "pid"
        in: "query"
        required: true
        schema:
          type: "string"
      - name: "batchId"
        in: "query"
        required: true
        schema:
          type: "integer"
          format: "int32"
      - name: "datastream"
        in: "query"
        required: true
        schema:
          type: "string"
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### Zobrazení FULL rozlišení souboru
```
  /object/full:
    get:
      summary: "GET object/full"
      operationId: "getFull"
      parameters:
      - name: "pid"
        in: "query"
        required: true
        schema:
          type: "string"
      - name: "batchId"
        in: "query"
        required: true
        schema:
          type: "integer"
          format: "int32"
      responses:
        "200":
          description: "OK"
          content:
            '*/*':
              schema:
                $ref: "#/components/schemas/Response"
```

### Vygenerování JP2
```
  /object/generateJp2:
    post:
      summary: "POST object/generateJp2"
      operationId: "generateJp2"
      requestBody:
        content:
          '*/*':
            schema:
              required:
              - "pid"
              - "generateType"
              - "model"
              properties:
                pid:
                  type: "string"
                generateType:
                  type: "string"
                model:
                  type: "string"
        required: true
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### Zamčení objektu
```
  /object/lockObject:
    post:
      summary: "POST object/lockObject"
      operationId: "lockObject"
      requestBody:
        content:
          '*/*':
            schema:
              required:
              - "pid"
              properties:
                pid:
                  type: "array"
                  items:
                    type: "string"
        required: true
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### Zobrazení potomků
```
  /object/member:
    get:
      summary: "GET object/member"
      operationId: "findMembers"
      parameters:
      - name: "parent"
        in: "query"
        required: true
        schema:
          type: "string"
      - name: "root"
        in: "query"
        required: true
        schema:
          type: "string"
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### Přidání potomku
```
  /object/member:
    put:
      summary: "PUT object/member"
      operationId: "setMembers"
      requestBody:
        content:
          application/json:
            schema:
              $ref: "#/components/schemas/SetMemberRequest"
        required: true
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### Přidání potomků
```
  /object/member:
    put:
      summary: "PUT object/member"
      operationId: "setMembers"
      requestBody:
        content:
          application/x-www-form-urlencoded:
            schema:
              required:
              - "parent"
              - "batchId"
              - "pid"
              properties:
                parent:
                  type: "string"
                batchId:
                  type: "integer"
                  format: "int32"
                pid:
                  type: "array"
                  items:
                    type: "string"
        required: true
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### Úprava potomků
```
  /object/member:
    post:
      summary: "POST object/member"
      operationId: "addMembers"
      requestBody:
        content:
          '*/*':
            schema:
              required:
              - "parent"
              - "pid"
              - "batchId"
              properties:
                parent:
                  type: "string"
                pid:
                  type: "array"
                  items:
                    type: "string"
                batchId:
                  type: "integer"
                  format: "int32"
        required: true
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### Smazání objektů
```
  /object/member:
    delete:
      summary: "DELETE object/member"
      operationId: "deleteMembers"
      parameters:
      - name: "parent"
        in: "query"
        required: true
        schema:
          type: "string"
      - name: "pid"
        in: "query"
        required: true
        schema:
          type: "array"
      - name: "batchId"
        in: "query"
        required: true
        schema:
          type: "integer"
          format: "int32"
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### Rozřazení potomků
```
  /object/member/distribute:
    put:
      summary: "PUT object/member/distribute"
      operationId: "distributeMembers"
      requestBody:
        content:
          application/json:
            schema:
              properties:
                srcPid:
                  type: "string"
                batchId:
                  type: "integer"
                  format: "int32"
                targets:
                  type: "array"
                  items:
                    properties:
                      dstPid:
                        type: "string"
                      pid:
                        type: "array"
                        items:
                          type: "string"
                runReindex:
                  type: "boolean"
                  default: false
        required: true
      responses:
        default:
          description: "default response"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/response"
```

### Přesunutí objektu
```
  /object/member/move:
    put:
      summary: "PUT object/member/move"
      operationId: "moveMembers"
      requestBody:
        content:
          application/json:
            schema:
              $ref: "#/components/schemas/MoveMembersRequest"
        required: true
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### Převod objektu
```
  /object/member/move:
    put:
      summary: "PUT object/member/move"
      operationId: "moveMembers"
      requestBody:
        content:
          application/x-www-form-urlencoded:
            schema:
              required:
              - "srcPid"
              - "dstPid"
              - "batchId"
              - "pid"
              properties:
                srcPid:
                  type: "string"
                dstPid:
                  type: "string"
                batchId:
                  type: "integer"
                  format: "int32"
                pid:
                  type: "array"
                  items:
                    type: "string"
        required: true
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### Zobrazení všech modelů
```
  /object/metamodel:
    get:
      summary: "GET object/metamodel"
      operationId: "listModels"
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### Přidání authorit
```
  /object/mods/addAuthority:
    put:
      summary: "PUT object/mods/addAuthority"
      operationId: "addAuthority"
      requestBody:
        content:
          '*/*':
            schema:
              required:
              - "pid"
              - "batchId"
              - "timestamp"
              - "jsonData"
              - "editorId"
              properties:
                pid:
                  type: "string"
                batchId:
                  type: "integer"
                  format: "int32"
                timestamp:
                  type: "integer"
                  format: "int64"
                jsonData:
                  type: "string"
                editorId:
                  type: "string"
        required: true
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### Hromadná editace objektů
```
  /object/mods/editorObjects:
    put:
      summary: "PUT object/mods/editorObjects"
      operationId: "updateDescriptionMetadataObjects"
      requestBody:
        content:
          '*/*':
            schema:
              properties:
                pid:
                  type: "array"
                  items:
                    type: "string"
                partNumber:
                  type: "string"
                signatura:
                  type: "string"
                sigla:
                  type: "string"
                title:
                  type: "string"
                subTitle:
                  type: "string"
                partName:
                  type: "string"
                note:
                  type: "string"
                publisher:
                  type: "string"
                place:
                  type: "string"
                dateIssued:
                  type: "string"
        required: true
      responses:
        default:
          description: "default response"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/response"
```

### Přidání závorek k číslu strany
```
  /object/mods/addBrackets:
    post:
      summary: "POST object/mods/addBrackets"
      operationId: "updatePagesAddBrackets"
      requestBody:
        content:
          '*/*':
            schema:
              required:
              - "pids"
              - "batchId"
              properties:
                pids:
                  type: "string"
                batchId:
                  type: "integer"
                  format: "int32"
        required: true
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### Úprava metdat
```
  /object/mods/custom:
    get:
      summary: "GET object/mods/custom"
      operationId: "getDescriptionMetadata"
      parameters:
      - name: "pid"
        in: "query"
        required: true
        schema:
          type: "string"
      - name: "batchId"
        in: "query"
        required: true
        schema:
          type: "integer"
          format: "int32"
      - name: "editorId"
        in: "query"
        required: true
        schema:
          type: "string"
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### Úprava metadat
```
  /object/mods/custom:
    put:
      summary: "PUT object/mods/custom"
      operationId: "updateDescriptionMetadata"
      requestBody:
        content:
          '*/*':
            schema:
              required:
              - "pid"
              - "batchId"
              - "editorId"
              - "timestamp"
              - "jsonData"
              - "xmlData"
              - "jobId"
              - "MetaModelRecord"
              - "ignoreValidation"
              - "standard"
              properties:
                pid:
                  type: "string"
                batchId:
                  type: "integer"
                  format: "int32"
                editorId:
                  type: "string"
                timestamp:
                  type: "integer"
                  format: "int64"
                jsonData:
                  type: "string"
                xmlData:
                  type: "string"
                jobId:
                  $ref: "#/components/schemas/BigDecimal"
                MetaModelRecord:
                  type: "string"
                ignoreValidation:
                  type: "boolean"
                standard:
                  type: "string"
        required: true
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### Editace více stránek
```
  /object/mods/editorPages:
    put:
      summary: "PUT object/mods/editorPages"
      operationId: "updateDescriptionMetadataPages"
      requestBody:
        content:
          '*/*':
            schema:
              required:
              - "pids"
              - "applyTo"
              - "applyToFirstPage"
              - "prefix"
              - "suffix"
              - "useBrackets"
              - "sequence"
              - "startNumber"
              - "incrementNumber"
              - "startIndex"
              - "pageType"
              - "doubleColumns"
              - "pagePosition"
              - "batchId"
              properties:
                pids:
                  type: "string"
                applyTo:
                  type: "string"
                applyToFirstPage:
                  type: "string"
                prefix:
                  type: "string"
                suffix:
                  type: "string"
                useBrackets:
                  type: "string"
                sequence:
                  type: "string"
                startNumber:
                  type: "string"
                incrementNumber:
                  type: "string"
                startIndex:
                  type: "string"
                pageType:
                  type: "string"
                doubleColumns:
                  type: "string"
                pagePosition:
                  type: "string"
                batchId:
                  type: "integer"
                  format: "int32"
        required: true
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### Zkopírování metadat stránky
```
  /object/mods/editorPagesCopyMetadata:
    post:
      summary: "POST object/mods/editorPagesCopyMetadata"
      operationId: "copyDescriptionMetadataToPages"
      requestBody:
        content:
          application/json:
            schema:
              $ref: "#/components/schemas/CopyPagesMetadataRequest"
        required: true
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### Zkopírování metadat stránky
```
  /object/mods/editorPagesCopyMetadata:
    post:
      summary: "POST object/mods/editorPagesCopyMetadata"
      operationId: "copyDescriptionMetadataToPages"
      requestBody:
        content:
          application/x-www-form-urlencoded:
            schema:
              required:
              - "sourcePids"
              - "destinationPids"
              - "copyPageNumber"
              - "copyPageType"
              - "copyPageIndex"
              - "copyPagePosition"
              - "batchId"
              properties:
                sourcePids:
                  type: "array"
                  items:
                    type: "string"
                destinationPids:
                  type: "array"
                  items:
                    type: "string"
                copyPageNumber:
                  type: "boolean"
                copyPageType:
                  type: "boolean"
                copyPageIndex:
                  type: "boolean"
                copyPagePosition:
                  type: "boolean"
                batchId:
                  type: "integer"
                  format: "int32"
        required: true
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### Zobrazení MODS XML objektu
```
  /object/mods/plain:
    get:
      summary: "GET object/mods/plain"
      operationId: "getDescriptionMetadataTxt"
      parameters:
      - name: "pid"
        in: "query"
        required: true
        schema:
          type: "string"
      - name: "batchId"
        in: "query"
        required: true
        schema:
          type: "integer"
          format: "int32"
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/StringRecord"
```

### Odebrání závorek čísla strany
```
  /object/mods/removeBrackets:
    post:
      summary: "POST object/mods/removeBrackets"
      operationId: "updatePagesRemoveBrackets"
      requestBody:
        content:
          '*/*':
            schema:
              required:
              - "pids"
              - "batchId"
              properties:
                pids:
                  type: "string"
                batchId:
                  type: "integer"
                  format: "int32"
        required: true
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### Validace
```
  /object/mods/validate:
    post:
      summary: "POST object/mods/validate"
      operationId: "validateObject"
      requestBody:
        content:
          '*/*':
            schema:
              required:
              - "pid"
              - "batchId"
              properties:
                pid:
                  type: "string"
                batchId:
                  type: "integer"
                  format: "int32"
        required: true
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### Zobrazení OCR
```
  /object/ocr:
    get:
      summary: "GET object/ocr"
      operationId: "getOcr"
      parameters:
      - name: "pid"
        in: "query"
        required: true
        schema:
          type: "string"
      - name: "batchId"
        in: "query"
        required: true
        schema:
          type: "integer"
          format: "int32"
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/StringRecord"
```

### Update OCR
```
  /object/ocr:
    put:
      summary: "PUT object/ocr"
      operationId: "updateOcr"
      requestBody:
        content:
          '*/*':
            schema:
              required:
              - "pid"
              - "batchId"
              - "timestamp"
              - "content"
              properties:
                pid:
                  type: "string"
                batchId:
                  type: "integer"
                  format: "int32"
                timestamp:
                  type: "integer"
                  format: "int64"
                content:
                  type: "string"
        required: true
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/StringRecord"
```

### Zobrazení Preview
```
  /object/preview:
    get:
      summary: "GET object/preview"
      operationId: "getPreview"
      parameters:
      - name: "pid"
        in: "query"
        required: true
        schema:
          type: "string"
      - name: "batchId"
        in: "query"
        required: true
        schema:
          type: "integer"
          format: "int32"
      responses:
        "200":
          description: "OK"
          content:
            '*/*':
              schema:
                $ref: "#/components/schemas/Response"
```

### Zobrazení Poznámky
```
  /object/privatenote:
    get:
      summary: "GET object/privatenote"
      operationId: "getPrivateNote"
      parameters:
      - name: "pid"
        in: "query"
        required: true
        schema:
          type: "string"
      - name: "batchId"
        in: "query"
        required: true
        schema:
          type: "integer"
          format: "int32"
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/StringRecord"
```

### Úprava poznámky
```
  /object/privatenote:
    put:
      summary: "PUT object/privatenote"
      operationId: "updatePrivateNote"
      requestBody:
        content:
          '*/*':
            schema:
              required:
              - "pid"
              - "batchId"
              - "timestamp"
              - "content"
              properties:
                pid:
                  type: "string"
                batchId:
                  type: "integer"
                  format: "int32"
                timestamp:
                  type: "integer"
                  format: "int64"
                content:
                  type: "string"
        required: true
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/StringRecord"
```

### Zobrazení RAW souboru
```
  /object/raw:
    get:
      summary: "GET object/raw"
      operationId: "getRaw"
      parameters:
      - name: "pid"
        in: "query"
        required: true
        schema:
          type: "string"
      - name: "batchId"
        in: "query"
        required: true
        schema:
          type: "integer"
          format: "int32"
      responses:
        "200":
          description: "OK"
          content:
            '*/*':
              schema:
                $ref: "#/components/schemas/Response"
```

### Reindexace objektu
```
  /object/reindexObjects:
    put:
      summary: "PUT object/reindexObjects"
      operationId: "reindex"
      requestBody:
        content:
          '*/*':
            schema:
              required:
              - "pid"
              - "parent"
              - "model"
              - "batchId"
              properties:
                pid:
                  type: "string"
                parent:
                  type: "string"
                model:
                  type: "string"
                batchId:
                  type: "integer"
                  format: "int32"
        required: true
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### Vyhledání objektu
```
  /object/search:
    get:
      summary: "GET object/search"
      operationId: "search"
      parameters:
      - name: "owner"
        in: "query"
        required: true
        schema:
          type: "string"
      - name: "type"
        in: "query"
        required: true
        schema:
          type: "string"
          default: "lastCreated"
      - name: "pid"
        in: "query"
        required: true
        schema:
          type: "array"
      - name: "batchId"
        in: "query"
        required: true
        schema:
          type: "integer"
          format: "int32"
      - name: "phrase"
        in: "query"
        required: true
        schema:
          type: "string"
      - name: "queryCreator"
        in: "query"
        required: true
        schema:
          type: "string"
      - name: "queryIdentifier"
        in: "query"
        required: true
        schema:
          type: "string"
      - name: "queryLabel"
        in: "query"
        required: true
        schema:
          type: "string"
      - name: "queryModel"
        in: "query"
        required: true
        schema:
          type: "string"
      - name: "queryTitle"
        in: "query"
        required: true
        schema:
          type: "string"
      - name: "status"
        in: "query"
        required: true
        schema:
          type: "string"
      - name: "organization"
        in: "query"
        required: true
        schema:
          type: "string"
      - name: "processor"
        in: "query"
        required: true
        schema:
          type: "string"
      - name: "_startRow"
        in: "query"
        required: true
        schema:
          type: "integer"
          format: "int32"
      - name: "_sort"
        in: "query"
        required: true
        schema:
          type: "string"
          default: "desc"
      - name: "sortField"
        in: "query"
        required: true
        schema:
          type: "string"
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### Zobrazení daného profilu
```
  /object/streamprofile:
    get:
      summary: "GET object/streamprofile"
      operationId: "getStreamProfile"
      parameters:
      - name: "pid"
        in: "query"
        required: true
        schema:
          type: "string"
      - name: "batchId"
        in: "query"
        required: true
        schema:
          type: "integer"
          format: "int32"
      - name: "dsid"
        in: "query"
        required: true
        schema:
          type: "string"
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### Zobrazení technický medatadt AES
```
  /object/technicalMetadataAes:
    get:
      summary: "GET object/technicalMetadataAes"
      operationId: "getTechnicalMetadataAes"
      parameters:
      - name: "pid"
        in: "query"
        required: true
        schema:
          type: "string"
      - name: "batchId"
        in: "query"
        required: true
        schema:
          type: "integer"
          format: "int32"
      - name: "editorId"
        in: "query"
        required: true
        schema:
          type: "string"
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### Úprava technických metadata AES
```
  /object/technicalMetadataAes:
    put:
      summary: "PUT object/technicalMetadataAes"
      operationId: "updateTechnicalMetadataAes"
      requestBody:
        content:
          '*/*':
            schema:
              required:
              - "pid"
              - "batchId"
              - "timestamp"
              - "xmlData"
              - "jsonData"
              properties:
                pid:
                  type: "string"
                batchId:
                  type: "integer"
                  format: "int32"
                timestamp:
                  type: "integer"
                  format: "int64"
                xmlData:
                  type: "string"
                jsonData:
                  type: "string"
        required: true
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### Zobrazení technických metadata AESXML
```
  /object/technicalMetadataAesXml:
    get:
      summary: "GET object/technicalMetadataAesXml"
      operationId: "getTechnicalMetadataAesTxt"
      parameters:
      - name: "pid"
        in: "query"
        required: true
        schema:
          type: "string"
      - name: "model"
        in: "query"
        required: true
        schema:
          type: "string"
      - name: "batchId"
        in: "query"
        required: true
        schema:
          type: "integer"
          format: "int32"
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/StringRecord"
```

### Zobrazení technických metadata Coding Hisotry
```
  /object/technicalMetadataCodingHistory:
    get:
      summary: "GET object/technicalMetadataCodingHistory"
      operationId: "getCodingHistoryMetadata"
      parameters:
      - name: "pid"
        in: "query"
        required: true
        schema:
          type: "string"
      - name: "batchId"
        in: "query"
        required: true
        schema:
          type: "integer"
          format: "int32"
      - name: "editorId"
        in: "query"
        required: true
        schema:
          type: "string"
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### Úprava technických metadata Coding History
```
  /object/technicalMetadataCodingHistory:
    put:
      summary: "PUT object/technicalMetadataCodingHistory"
      operationId: "updateCodingHisotry"
      requestBody:
        content:
          '*/*':
            schema:
              required:
              - "pid"
              - "batchId"
              - "timestamp"
              - "xmlData"
              - "jsonData"
              properties:
                pid:
                  type: "string"
                batchId:
                  type: "integer"
                  format: "int32"
                timestamp:
                  type: "integer"
                  format: "int64"
                xmlData:
                  type: "string"
                jsonData:
                  type: "string"
        required: true
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### Zobrazení technických metadata Coding History XML
```
  /object/technicalMetadataXmlCodingHistory:
    get:
      summary: "GET object/technicalMetadataXmlCodingHistory"
      operationId: "getCodingHistoryTxt"
      parameters:
      - name: "pid"
        in: "query"
        required: true
        schema:
          type: "string"
      - name: "model"
        in: "query"
        required: true
        schema:
          type: "string"
      - name: "batchId"
        in: "query"
        required: true
        schema:
          type: "integer"
          format: "int32"
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/StringRecord"
```

### Zobrazení technických metadata Premis
```
  /object/technicalMetadataXmlPremis:
    get:
      summary: "GET object/technicalMetadataXmlPremis"
      operationId: "getTechnicalMetadataPremisTxt"
      parameters:
      - name: "pid"
        in: "query"
        required: true
        schema:
          type: "string"
      - name: "model"
        in: "query"
        required: true
        schema:
          type: "string"
      - name: "batchId"
        in: "query"
        required: true
        schema:
          type: "integer"
          format: "int32"
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/StringRecord"
```

### Úprava technických metadata Premis
```
  /object/technicalPremis:
    put:
      summary: "PUT object/technicalPremis"
      operationId: "updateTechnicalMetadataPremis"
      requestBody:
        content:
          '*/*':
            schema:
              required:
              - "pid"
              - "batchId"
              - "timestamp"
              - "xmlData"
              - "jsonData"
              properties:
                pid:
                  type: "string"
                batchId:
                  type: "integer"
                  format: "int32"
                timestamp:
                  type: "integer"
                  format: "int64"
                xmlData:
                  type: "string"
                jsonData:
                  type: "string"
        required: true
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### Zobrazení THUMB souboru
```
  /object/thumb:
    get:
      summary: "GET object/thumb"
      operationId: "getThumbnail"
      parameters:
      - name: "pid"
        in: "query"
        required: true
        schema:
          type: "string"
      - name: "batchId"
        in: "query"
        required: true
        schema:
          type: "integer"
          format: "int32"
      responses:
        "200":
          description: "OK"
          content:
            image/*:
              schema:
                $ref: "#/components/schemas/Response"
```

### Odemčení objektu
```
  /object/unlockObject:
    post:
      summary: "POST object/unlockObject"
      operationId: "unlockObject"
      requestBody:
        content:
          '*/*':
            schema:
              required:
              - "pid"
              properties:
                pid:
                  type: "array"
                  items:
                    type: "string"
        required: true
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### Update všech objektů
```
  /object/updateAllObjectsObjects:
    post:
      summary: "POST object/updateAllObjectsObjects"
      operationId: "updateAllObjects"
      requestBody:
        content:
          '*/*':
            schema:
              required:
              - "pid"
              - "model"
              properties:
                pid:
                  type: "string"
                model:
                  type: "string"
        required: true
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### Aktualizace NDK Článku
```
  /object/updateNdkArticle:
    post:
      summary: "POST object/updateNdkArticle"
      operationId: "updateNdkArticeObjects"
      requestBody:
        content:
          '*/*':
            schema:
              required:
              - "pid"
              - "model"
              properties:
                pid:
                  type: "string"
                model:
                  type: "string"
        required: true
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### Aktualizace NDK strany
```
  /object/updateNdkPage:
    post:
      summary: "POST object/updateNdkPage"
      operationId: "updateNdkPageObjects"
      requestBody:
        content:
          '*/*':
            schema:
              required:
              - "pid"
              - "model"
              properties:
                pid:
                  type: "string"
                model:
                  type: "string"
        required: true
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### Přidělení URN:NBN
```
  /object/urnnbn:
    post:
      summary: "POST object/urnnbn"
      operationId: "registerUrnNbn"
      requestBody:
        content:
          '*/*':
            schema:
              required:
              - "pid"
              - "resolverId"
              - "hierarchy"
              properties:
                pid:
                  type: "array"
                  items:
                    type: "string"
                resolverId:
                  type: "string"
                hierarchy:
                  type: "boolean"
        required: true
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### USER

### Zobrazení dat o uživateli
```
  /user:
    get:
      summary: "GET user"
      operationId: "find"
      parameters:
      - name: "userId"
        in: "query"
        required: true
        schema:
          type: "integer"
          format: "int32"
      - name: "name"
        in: "query"
        required: true
        schema:
          type: "string"
      - name: "whoAmI"
        in: "query"
        required: true
        schema:
          type: "boolean"
      - name: "_startRow"
        in: "query"
        required: true
        schema:
          type: "integer"
          format: "int32"
          default: "-1"
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### Založení nového uživatele
```
  /user:
    put:
      summary: "PUT user"
      operationId: "update"
      requestBody:
        content:
          '*/*':
            schema:
              required:
              - "userId"
              - "password"
              - "surname"
              - "forename"
              - "email"
              - "organization"
              - "role"
              - "changeModelFunction"
              - "updateModelFunction"
              - "lockObjectFunction"
              - "unlockObjectFunction"
              - "importToProdFunction"
              properties:
                userId:
                  type: "integer"
                  format: "int32"
                password:
                  type: "string"
                surname:
                  type: "string"
                forename:
                  type: "string"
                email:
                  type: "string"
                organization:
                  type: "string"
                role:
                  type: "string"
                changeModelFunction:
                  type: "boolean"
                updateModelFunction:
                  type: "boolean"
                lockObjectFunction:
                  type: "boolean"
                unlockObjectFunction:
                  type: "boolean"
                importToProdFunction:
                  type: "boolean"
        required: true
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### Úprava uživatele
```
  /user:
    post:
      summary: "POST user"
      operationId: "add"
      requestBody:
        content:
          '*/*':
            schema:
              required:
              - "name"
              - "password"
              - "surname"
              - "forename"
              - "email"
              - "organization"
              - "role"
              - "changeModelFunction"
              - "updateModelFunction"
              - "lockObjectFunction"
              - "unlockObjectFunction"
              - "importToProdFunction"
              properties:
                name:
                  type: "string"
                password:
                  type: "string"
                surname:
                  type: "string"
                forename:
                  type: "string"
                email:
                  type: "string"
                organization:
                  type: "string"
                role:
                  type: "string"
                changeModelFunction:
                  type: "boolean"
                updateModelFunction:
                  type: "boolean"
                lockObjectFunction:
                  type: "boolean"
                unlockObjectFunction:
                  type: "boolean"
                importToProdFunction:
                  type: "boolean"
        required: true
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### Získání oprávnění uživatele
```
  /user/permissions:
    get:
      summary: "GET user/permissions"
      operationId: "findPermissions"
      parameters:
      - name: "userId"
        in: "query"
        required: true
        schema:
          type: "integer"
          format: "int32"
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### Získání objektu Krameria
```
  /kramerius:
    get:
      summary: "GET kramerius"
      operationId: "connectionTest"
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### Import do Krameria
```
  /kramerius/importToKramerius:
    post:
      summary: "POST kramerius/importToKramerius"
      operationId: "import2Kramerius"
      requestBody:
        content:
          '*/*':
            schema:
              required:
              - "pid"
              - "instance"
              - "importInstance"
              properties:
                pid:
                  type: "string"
                instance:
                  type: "string"
                importInstance:
                  type: "string"
        required: true
      responses:
        "200":
          description: "OK"
          content:
            '*/*':
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### Import do ProArcu
```
  /kramerius/importToProArc:
    post:
      summary: "POST kramerius/importToProArc"
      operationId: "import2ProArc"
      requestBody:
        content:
          '*/*':
            schema:
              required:
              - "pid"
              - "instance"
              properties:
                pid:
                  type: "string"
                instance:
                  type: "string"
        required: true
      responses:
        "200":
          description: "OK"
          content:
            '*/*':
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### Aktualizace Mods
```
  /kramerius/updateMods:
    post:
      summary: "POST kramerius/updateMods"
      operationId: "updateMods"
      requestBody:
        content:
          '*/*':
            schema:
              required:
              - "pid"
              - "instance"
              - "editorId"
              - "timestamp"
              - "jsonData"
              - "xmlData"
              - "MetaModelRecord"
              - "ignoreValidation"
              - "standard"
              properties:
                pid:
                  type: "string"
                instance:
                  type: "string"
                editorId:
                  type: "string"
                timestamp:
                  type: "integer"
                  format: "int64"
                jsonData:
                  type: "string"
                xmlData:
                  type: "string"
                MetaModelRecord:
                  type: "string"
                ignoreValidation:
                  type: "boolean"
                standard:
                  type: "string"
        required: true
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### Zobrazení obrazu z Krameria
```
  /kramerius/viewImage:
    get:
      summary: "GET kramerius/viewImage"
      operationId: "viewImage"
      parameters:
      - name: "pid"
        in: "query"
        required: true
        schema:
          type: "string"
      - name: "instance"
        in: "query"
        required: true
        schema:
          type: "string"
      responses:
        "200":
          description: "OK"
          content:
            '*/*':
              schema:
                $ref: "#/components/schemas/Object"
```

### Zobrazení Medatad MODS z Krameria
```
  /kramerius/viewMods:
    get:
      summary: "GET kramerius/viewMods"
      operationId: "viewMods"
      parameters:
      - name: "pid"
        in: "query"
        required: true
        schema:
          type: "string"
      - name: "instance"
        in: "query"
        required: true
        schema:
          type: "string"
      - name: "rerun"
        in: "query"
        required: true
        schema:
          type: "boolean"
          default: "true"
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/Object"
```

### WORKFLOW

### Informace o záměru
```
  /workflow:
    get:
      summary: "GET workflow"
      operationId: "getJob"
      parameters:
      - name: "id"
        in: "query"
        required: true
        schema:
          type: "object"
      - name: "created"
        in: "query"
        required: true
        schema:
          type: "array"
      - name: "label"
        in: "query"
        required: true
        schema:
          type: "string"
      - name: "modified"
        in: "query"
        required: true
        schema:
          type: "array"
      - name: "priority"
        in: "query"
        required: true
        schema:
          type: "integer"
          format: "int32"
      - name: "profileName"
        in: "query"
        required: true
        schema:
          type: "string"
      - name: "state"
        in: "query"
        required: true
        schema:
          type: "string"
      - name: "ownerId"
        in: "query"
        required: true
        schema:
          type: "object"
      - name: "parentId"
        in: "query"
        required: true
        schema:
          type: "object"
      - name: "barcode"
        in: "query"
        required: true
        schema:
          type: "string"
      - name: "detail"
        in: "query"
        required: true
        schema:
          type: "string"
      - name: "field001"
        in: "query"
        required: true
        schema:
          type: "string"
      - name: "issue"
        in: "query"
        required: true
        schema:
          type: "string"
      - name: "sigla"
        in: "query"
        required: true
        schema:
          type: "string"
      - name: "signature"
        in: "query"
        required: true
        schema:
          type: "string"
      - name: "volume"
        in: "query"
        required: true
        schema:
          type: "string"
      - name: "year"
        in: "query"
        required: true
        schema:
          type: "string"
      - name: "edition"
        in: "query"
        required: true
        schema:
          type: "string"
      - name: "_startRow"
        in: "query"
        required: true
        schema:
          type: "integer"
          format: "int32"
      - name: "financed"
        in: "query"
        required: true
        schema:
          type: "string"
      - name: "_sortBy"
        in: "query"
        required: true
        schema:
          type: "string"
      - name: "taskName"
        in: "query"
        required: true
        schema:
          type: "string"
      - name: "taskDate"
        in: "query"
        required: true
        schema:
          type: "object"
      - name: "taskUser"
        in: "query"
        required: true
        schema:
          type: "string"
      - name: "taskUsername"
        in: "query"
        required: true
        schema:
          type: "string"
      - name: "pid"
        in: "query"
        required: true
        schema:
          type: "string"
      - name: "rawPath"
        in: "query"
        required: true
        schema:
          type: "string"
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### Založení záměru
```
  /workflow:
    put:
      summary: "PUT workflow"
      operationId: "updateJob"
      requestBody:
        content:
          '*/*':
            schema:
              required:
              - "id"
              - "label"
              - "note"
              - "financed"
              - "ownerId"
              - "parentId"
              - "priority"
              - "state"
              - "timestamp"
              properties:
                id:
                  $ref: "#/components/schemas/BigDecimal"
                label:
                  type: "string"
                note:
                  type: "string"
                financed:
                  type: "string"
                ownerId:
                  $ref: "#/components/schemas/BigDecimal"
                parentId:
                  $ref: "#/components/schemas/BigDecimal"
                priority:
                  type: "integer"
                  format: "int32"
                state:
                  type: "string"
                  enum:
                  - "OPEN"
                  - "FINISHED"
                  - "CANCELED"
                timestamp:
                  type: "integer"
                  format: "int64"
        required: true
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### Změna záměru
```
  /workflow:
    post:
      summary: "POST workflow"
      operationId: "addJob"
      requestBody:
        content:
          '*/*':
            schema:
              required:
              - "profileName"
              - "metadata"
              - "catalogId"
              - "parentId"
              - "rdczId"
              properties:
                profileName:
                  type: "string"
                metadata:
                  type: "string"
                catalogId:
                  type: "string"
                parentId:
                  $ref: "#/components/schemas/BigDecimal"
                rdczId:
                  $ref: "#/components/schemas/BigDecimal"
        required: true
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### Zobrazení materiálu
```
  /workflow/material:
    get:
      summary: "GET workflow/material"
      operationId: "getMaterial"
      parameters:
      - name: "id"
        in: "query"
        required: true
        schema:
          type: "object"
      - name: "jobId"
        in: "query"
        required: true
        schema:
          type: "object"
      - name: "taskId"
        in: "query"
        required: true
        schema:
          type: "object"
      - name: "type"
        in: "query"
        required: true
        schema:
          type: "string"
      - name: "_startRow"
        in: "query"
        required: true
        schema:
          type: "integer"
          format: "int32"
      - name: "_sortBy"
        in: "query"
        required: true
        schema:
          type: "string"
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### Update Materiálu
```
  /workflow/material:
    put:
      summary: "PUT workflow/material"
      operationId: "updateMaterial"
      requestBody:
        content:
          application/json:
            schema:
              $ref: "#/components/schemas/MaterialView"
        required: true
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### Zobrazení Metadat MODS záměru
```
  /workflow/mods:
    get:
      summary: "GET workflow/mods"
      operationId: "getDescriptionMetadata"
      parameters:
      - name: "jobId"
        in: "query"
        required: true
        schema:
          type: "object"
      - name: "editorId"
        in: "query"
        required: true
        schema:
          type: "string"
      - name: "MetaModelRecord"
        in: "query"
        required: true
        schema:
          type: "string"
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### Založení MODS záměru
```
  /workflow/mods:
    put:
      summary: "PUT workflow/mods"
      operationId: "updateDescriptionMetadata"
      requestBody:
        content:
          '*/*':
            schema:
              required:
              - "jobId"
              - "editorId"
              - "timestamp"
              - "jsonData"
              - "xmlData"
              - "MetaModelRecord"
              - "ignoreValidation"
              - "standard"
              properties:
                jobId:
                  $ref: "#/components/schemas/BigDecimal"
                editorId:
                  type: "string"
                timestamp:
                  type: "integer"
                  format: "int64"
                jsonData:
                  type: "string"
                xmlData:
                  type: "string"
                MetaModelRecord:
                  type: "string"
                ignoreValidation:
                  type: "boolean"
                standard:
                  type: "string"
        required: true
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### Zobrazení parametrů záměru
```
  /workflow/parameter:
    get:
      summary: "GET workflow/parameter"
      operationId: "getParameter"
      parameters:
      - name: "taskId"
        in: "query"
        required: true
        schema:
          type: "object"
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### Zobrazení povolených profilů
```
  /workflow/profile:
    get:
      summary: "GET workflow/profile"
      operationId: "getProfiles"
      parameters:
      - name: "name"
        in: "query"
        required: true
        schema:
          type: "string"
      - name: "disabled"
        in: "query"
        required: true
        schema:
          type: "boolean"
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### Zobrazení Kroků záměru
```
  /workflow/task:
    get:
      summary: "GET workflow/task"
      operationId: "getTask"
      parameters:
      - name: "created"
        in: "query"
        required: true
        schema:
          type: "array"
      - name: "id"
        in: "query"
        required: true
        schema:
          type: "object"
      - name: "jobId"
        in: "query"
        required: true
        schema:
          type: "object"
      - name: "jobLabel"
        in: "query"
        required: true
        schema:
          type: "string"
      - name: "modified"
        in: "query"
        required: true
        schema:
          type: "array"
      - name: "priority"
        in: "query"
        required: true
        schema:
          type: "array"
      - name: "profileName"
        in: "query"
        required: true
        schema:
          type: "array"
      - name: "state"
        in: "query"
        required: true
        schema:
          type: "array"
      - name: "ownerId"
        in: "query"
        required: true
        schema:
          type: "array"
      - name: "_startRow"
        in: "query"
        required: true
        schema:
          type: "integer"
          format: "int32"
      - name: "_sortBy"
        in: "query"
        required: true
        schema:
          type: "string"
      - name: "barcode"
        in: "query"
        required: true
        schema:
          type: "string"
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### Založení kroku záměru
```
  /workflow/task:
    put:
      summary: "PUT workflow/task"
      operationId: "updateTask"
      requestBody:
        content:
          application/json:
            schema:
              $ref: "#/components/schemas/TaskUpdate"
        required: true
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### Update kroku záměru
```
  /workflow/task:
    post:
      summary: "POST workflow/task"
      operationId: "addTask"
      requestBody:
        content:
          application/x-www-form-urlencoded:
            schema:
              required:
              - "jobId"
              - "profileName"
              properties:
                jobId:
                  $ref: "#/components/schemas/BigDecimal"
                profileName:
                  type: "string"
        required: true
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### Lokalizace
```
  /localization:
    get:
      summary: "GET localization"
      operationId: "getBundle"
      parameters:
      - name: "bundleName"
        in: "query"
        required: true
        schema:
          type: "array"
      - name: "locale"
        in: "query"
        required: true
        schema:
          type: "string"
      - name: "sorted"
        in: "query"
        required: true
        schema:
          type: "boolean"
          default: "true"
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### Informace o aplikaci
```
  /info:
    get:
      summary: "GET info"
      operationId: "getVersion"
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### Zobrazení hodnot do comboboxu
```
  /valuemap:
    get:
      summary: "GET valuemap"
      operationId: "getValueMaps"
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### Zobrazení všech authorit
```
  /authorities:
    get:
      summary: "GET authorities"
      operationId: "findAuthorityCatalog"
      parameters:
      - name: "id"
        in: "query"
        required: true
        schema:
          type: "string"
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### Získání authorit
```
  /authorities/query:
    get:
      summary: "GET authorities/query"
      operationId: "findAuthority"
      parameters:
      - name: "catalog"
        in: "query"
        required: true
        schema:
          type: "string"
      - name: "fieldName"
        in: "query"
        required: true
        schema:
          type: "string"
      - name: "value"
        in: "query"
        required: true
        schema:
          type: "string"
      - name: "type"
        in: "query"
        required: true
        schema:
          type: "string"
      responses:
        default:
          description: "Catalog search result. An empty entry array means that no records were found. Catalog failures use catalog.connection-failed, catalog.remote-error, catalog.transformation-failed, or catalog.search-failed error keys."
          content:
            application/json:
              schema:
                oneOf:
                - $ref: "#/components/schemas/metadataCatalogEntries"
                - $ref: "#/components/schemas/catalogErrorResponse"
```

### Zobrazení profilů importu
```
  /profile:
    get:
      summary: "GET profile"
      operationId: "listProfiles"
      parameters:
      - name: "profileGroup"
        in: "query"
        required: true
        schema:
          type: "string"
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### Zobrazení metadat zařízení
```
  /device:
    get:
      summary: "GET device"
      operationId: "getDevices"
      parameters:
      - name: "id"
        in: "query"
        required: true
        schema:
          type: "string"
      - name: "_startRow"
        in: "query"
        required: true
        schema:
          type: "integer"
          format: "int32"
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### Založení nového zařízení
```
  /device:
    put:
      summary: "PUT device"
      operationId: "updateDevice"
      requestBody:
        content:
          '*/*':
            schema:
              required:
              - "id"
              - "label"
              - "model"
              - "description"
              - "audiodescription"
              - "timestamp"
              - "audiotimestamp"
              properties:
                id:
                  type: "string"
                label:
                  type: "string"
                model:
                  type: "string"
                description:
                  type: "string"
                audiodescription:
                  type: "string"
                timestamp:
                  type: "integer"
                  format: "int64"
                audiotimestamp:
                  type: "integer"
                  format: "int64"
        required: true
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### Úprava zařízení
```
  /device:
    post:
      summary: "POST device"
      operationId: "newDevice"
      requestBody:
        content:
          '*/*':
            schema:
              required:
              - "id"
              - "label"
              - "model"
              - "description"
              - "audiodescription"
              - "timestamp"
              - "audiotimestamp"
              properties:
                id:
                  type: "string"
                label:
                  type: "string"
                model:
                  type: "string"
                description:
                  type: "string"
                audiodescription:
                  type: "string"
                timestamp:
                  type: "integer"
                  format: "int64"
                audiotimestamp:
                  type: "integer"
                  format: "int64"
        required: true
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### Smazání zařízení
```
  /device:
    delete:
      summary: "DELETE device"
      operationId: "deleteDevice"
      parameters:
      - name: "id"
        in: "query"
        required: true
        schema:
          type: "string"
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### Indexace objektů do SOLRu
```
  /indexer:
    post:
      summary: "POST indexer"
      operationId: "indexObjects"
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### Indexace objektu do SOLRu
```
  /indexer/object:
    post:
      summary: "POST indexer/object"
      operationId: "indexDocument"
      requestBody:
        content:
          '*/*':
            schema:
              required:
              - "pid"
              properties:
                pid:
                  type: "string"
        required: true
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"
```

### Zobrazení registrátorů URN:NBN
```
  /urnnbn:
    get:
      summary: "GET urnnbn"
      operationId: "findCatalog"
      parameters:
      - name: "id"
        in: "query"
        required: true
        schema:
          type: "string"
      responses:
        "200":
          description: "OK"
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SmartGwtResponse"		

```
