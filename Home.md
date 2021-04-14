### Pozor změna konfigurace ###
Změnila se konfigurace Kakadu - nová hodnota pro element ```processor.kdu_ac.arg=Creversible\=``` na hodnotu ```yes```



### Novinky ###
Duben 14: Vydána verze Jádra ProArcu [Jádro 3.6.5](https://github.com/proarc/proarc/releases/tag/v3.6.5)

Březen 12: Vydána verze Jádra ProArcu [Jádro 3.6.4](https://github.com/proarc/proarc/releases/tag/v3.6.4)

Únor 16 : Vydána verze Jádra ProArcu
[Jádro 3.6.3](https://github.com/proarc/proarc/releases/tag/v3.6.3)


Prosinec 20 : Vydána verze Jádra ProArcu a Nového klienta
[Jádro 3.6.2](https://github.com/proarc/proarc/releases/tag/v3.6.2) // 
[Klient 1.0.0](https://github.com/proarc/proarc-client/releases/tag/v1.0.0).   Aktuální verze nasazena na testovací server.

Říjen 20: Vydána verze [Proarc 3.6.1](https://github.com/proarc/proarc/releases/tag/v3.6.1)

Červenec 27: Vydána stabilní verze [Proarc 3.6](https://github.com/proarc/proarc/releases/tag/v3.6)

Březen 2/27: Alfa verze nového klienta https://github.com/proarc/proarc-client/wiki


## ProArc - produkční a archivační systém ##

**Stručný popis:**
ProArc je systém pro produkci digitálních dokumentů a jejich archivaci. 
Využití stejného produkčního a archivačního nástroje pomůže rozšířit interoperabilitu a sdílení dat mezi jednotlivými digitalizačními projekty. ProArc umožní rychlou částečně automatizovanou produkci digitálních dokumentů zahrnující popisná, strukturální a archivační metadata i OCR/ALTO.

ProArc produkuje data kompatibilní se systémem **Kramerius** a podporuje publikované standardy Národní knihovny ČR pro digitalizaci http://www.ndk.cz/standardy-digitalizace/metadata.

Archivační část řešení je vytvářena s ohledem na standardy pro dlouhodobou archivaci. 
Systém je produkčně nasazen v **Digitalizačním centru Knihovny AV ČR**, v Moravské zemské knihovně, ve Studijní a vědecké knihovně v Hradci Králové, v Městské knihovně v Praze, Národním Muzeu a dalších institucích.


Koordinátorem současného vývoje je Knihovna Akademie věd ČR zastoupená Ing. Martinem Lhotákem.

Kontakt:
Ing. Martin Lhoták,
Knihovna AV ČR, v. v. i.,
Národní 3, 115 22 Praha 1,
lhotak@knav.cz

Mailová skupina: https://groups.google.com/d/forum/proarc-users

**Financování:**
Financování vývoje je průběžně hrazeno zejména díky podpoře z dotačních programů Ministerstva kultury ČR NAKI a VISK.

**Zapojení:**
V případě, že bude mít některá organizace zájem o rozšíření ProArcu/Krameria a začlenění nové funkcionality do hlavní vývojové větve systému,  musí se specifikací zadání souhlasit vývojový tým.  

**ProArc je systém pro**
  * vznik a editaci záznamů kompatibilních se standardy Národní digitální knihovny a s digitální knihovnou v systému Kramerius
  * vytváření a archivaci záznamů a digitálních objektů

**Funkcionalita systému:**

  * Podporuje stavající datové modely systému Kramerius.
  * Umožňuje editaci metadat.
  * Podporuje dávkové/hromadné úpravy.
  * Umožňuje vytváření zcela nových objektů.
  * Podporuje přebírání dat z externích systémů (Aleph/RDCZ/...).
  * Fedora objekt integruje metadata a digitalni obsah
  * Generuje UUID.
  * Umožňuje vyhledávání v metadatech.
  * Umožňuje rozšíření o dalších datové modely.
  * Podporuje standardy NK ČR (plná podpora MODS, příprava podpory ADM a TECH metadat).

**Technologie**

  * open source code
  * Fedora Commons repository >> Akubra
  * Java
  * PostgreSQL

**Systémy, které navazují nebo poskytují dostupnou funkcionalitu**

  * Systém Kramerius https://github.com/ceskaexpedice/kramerius