# Obsah #
* [Požadavky na server](#po%C5%BEadavky-na-server)
* [Instalace](#instalace)
 * [PostgreSQL](#postgresql)
 * [Fedora Commons](#fedora-commons)
 * [SOLR](#solr)
 * [Tomcat](#tomcat)
 * [ProArc](#proarc)
* [Upgrade na AKUBRU](#upgrade-na-AKUBRU-a-SOLR)
* [Upgrade schémat SOLRu](#upgrade-schematu-solru)

# Požadavky na server #

  * OS *NIX 64 bit, případně MS Windows
  * RAM doporučeno 8 GB
  * Disk min. OS + aplikace + RDBMS data + uživatelský prostor pro import digitalizovaných dat a exporty

# Instalace #

Instalační balík je k dispozici [zde](https://drive.google.com/folderview?id=0B_yPKwM70Ky1WHMtVHdBXzczcTQ&usp=sharing).

Před instalací aplikace je nutné instalovat následující komponenty:

  * [Java](http://www.java.com) Oracle JDK **1.8** nejnovější verzi
  * Databáze [PostgreSQL](#postgresql) **9** nebo novější
  * Úložiště [Fedora Commons](#fedora-commons) **3.8.1**
  * Aplikační server [Apache Tomcat](#tomcat) (volitelné)

a vytvořit systémového uživatele pod kterým poběží aplikační server.

Do připraveného aplikačního serveru se nainstaluje [ProArc](#proarc).

## PostgreSQL ##

Postup instalace viz. https://www.postgresql.org.

  1. Vytvořit uživatele **`fedoraAdmin`** s přístupem k databázi **`fedora3`**
  2. a uživatele **`proarcAdmin`** s přístupem k databázi **`proarc`**.

## Fedora Commons ##

Postup instalace viz. https://wiki.duraspace.org/display/FEDORA38/Installation+and+Configuration.

Parametry instalace:

  * typ instalace custom
  * bez SSL
  * bez FESL
  * uživatel `fedoraAdmin`
  * databáze postgres (fedora3)
  * standardní resource index Mulgara

Po instalaci je nutné:

1. změnit nebo zrušit pravidlo `$FEDORA_HOME/data/fedora-xacml-policies/repository-policies/default/deny-unallowed-file-resolution.xml` tak, aby Fedora umožnila import FOXML souborů z uživatelského prostoru ProArcu. Deaktivaci lze provést buď editací XACML pravidel v souboru nebo jeho prostým odstraněním. Editace XACML pravidel je popsána v dokumentaci úložiště Fedora Commons.
2. přidat `org.apache.cxf.jaxrs.impl.WebApplicationExceptionMapper/addMessageToResponse=true` do `<jaxrs:providers>` v souboru `$FEDORA_HOME/server/config/spring/web/jaxrs/objects-jaxrs.xml`

    ```xml
    <jaxrs:providers>
      ...
      <!-- Add the following bean to fix error messages! -->
      <bean class="org.apache.cxf.jaxrs.impl.WebApplicationExceptionMapper">
        <property name="addMessageToResponse" value="true" />
      </bean>
      ...
    </jaxrs:providers>
    ```

3. zkontrolovat, jestli `$FEDORA_HOME/server/config/mime-to-extensions.xml` obsahuje MIME registraci Vámi používaných souborů. Registrace ovlivňuje pouze přidání správné koncovky názvu souboru, v případě stažení a uložení obsahu prohlížečem. Nutno doplnit např. `image/jp2` pro JPEG2000:

    ```xml
    <mime-mapping>
      <mime-type>image/jp2</mime-type>
      <extension>jp2</extension>
    </mime-mapping>
    ```

## SOLR ##

Nejdříve je nutné stáhnout SOLR (vyvíjeno proti verzi 8.11, podporovany je ale i solr 9.7) jako stamostatný [server](https://solr.apache.org/downloads.html). (Možnost mít SOLR jako vedlejší webovou aplikaci v rámci jednoho tomcatu už není podporována. Viz: https://wiki.apache.org/solr/WhyNoWar

Nainstalujte server dle [návodu](https://cwiki.apache.org/confluence/display/solr/Installing+Solr)

Stáhněte si konfigurační soubory a slovníky buď z instalačního balíčku nebo přímo z git [repozitáře](https://github.com/proarc/proarc/tree/master/installation).
Stáhnuté soubory umístěte do adresáře <solr_home>/server/solr.

Otevřte administrační prostředí http://localhost:8983/.
V záložce core-admin vyberte odpovídající jádro a zmáčkněte tlačítko reload.

Do adresáře $PROARC_HOME nakopírujte konfigurační [soubor SOLRu](https://github.com/proarc/proarc/blob/development/proarc-common/src/main/resources/cz/cas/lib/proarc/common/config/akubra.properties) a nastavte proměnné dle [konfigurace](https://github.com/proarc/proarc/wiki/Konfigurace#Akubra-a-Solr);

Průběh indexování je popsán v bodě [Upgrade na AKUBRU](#upgrade-na-AKUBRU-a-SOLR)

## Tomcat ##

Tomcat verze **7** je součástí instalačního balíku Fedora 3.8. Použít lze ale i samostatnou instalaci. Z bezpečnostních důvodů by uživatelé neměli přistupovat přímo na aplikační server a komunikace by měla probíhat s využitím HTTPS. Záleží na konkrétní instalaci.

### Konfigurace Tomcat ###

1. Do souboru `$CATALINA_HOME/conf/context.xml` přidat definici úložiště:

    ```xml
    <Resource name="jdbc/proarc" auth="Container"
            type="javax.sql.DataSource" initialSize="3"
            maxActive="100" maxIdle="30" maxWait="10000"
            username="proarcAdmin" password="FIXME"
            driverClassName="org.postgresql.Driver"
            url="jdbc:postgresql://localhost/proarc"/>
    ```

2. Do souboru `$CATALINA_HOME/conf/server.xml` přidat URIEncoding:

    ```xml
    <Connector port="8080" protocol="HTTP/1.1"
                   connectionTimeout="20000" URIEncoding="UTF-8"
                   redirectPort="8443" />
    ```

4. Do adresáře `$CATALINA_HOME/lib` zkopírovat JDBC ovladač podle verze instalované databáze.
5. Přidat systémové proměnné:

  a. Pro Instalaci s Fedorou
```sh
export JAVA_HOME=/usr/java/java-8
export CATALINA_HOME=$HOME/tomcat
export FEDORA_HOME=$HOME/fedora
export JAVA_OPTS=" -Djava.awt.headless=true -XX:+HeapDumpOnOutOfMemoryError"
export PATH=$PATH:$FEDORA_HOME/server/bin:$FEDORA_HOME/client/bin:$CATALINA_HOME/bin:$JAVA_HOME/bin
```

  b. Pro Instalaci s Akubrou
```sh
export JAVA_HOME=/usr/java/java-8
export CATALINA_HOME=$HOME/tomcat
export JAVA_OPTS=" -Djava.awt.headless=true -XX:+HeapDumpOnOutOfMemoryError"
export PATH=$PATH:$CATALINA_HOME/bin:$JAVA_HOME/bin
```

## ProArc ##

1. Nastavit umístění konfigurace pomocí systémové proměnné. Pokud proměnná nebude definována, použije se:

    ```sh
    export PROARC_HOME=$HOME/.proarc
    ```

2. Zpřístupnit adresář `$PROARC_HOME/users`, do kterého se budou ukládat data uživatelů (exporty, dávkové importy). Adresář by měl být dostupný jak pro systémového uživatele, pod kterým poběží Tomcat, tak pro uživatele ProArcu (např. pomocí Samba, FTP, ...). Adresář je vytvořen při prvním spuštění.
4. `proarc.war` uložit do `$CATALINA_HOME/webapps`
5. V `$PROARC_HOME/proarc.cfg` aktualizovat nastavení podle provedené instalace. Více [zde](Konfigurace).

Login administrátora po instalaci je `proarc/proarcAdmin`. Heslo lze změnit v aplikaci `https://server/proarc` v sekci Uživatelé nebo ve formuláři po kliknutí na jméno uživatele na začátku stránky.

# Upgrade z verze 3.1 a starší #

1. Nainstalovat [Javu](http://www.java.com) verze **1.8**
2. Nainstalovat úložiště [Fedora Commons](#fedora-commons) **3.8.1**
    * [Zde](https://wiki.duraspace.org/display/FEDORA38/Upgrading+from+3.x) je doporučení jak přejít z verze 3.5 na verzi 3.8.1
    * Dokončit konfiguraci podle [instrukcí](#fedora-commons)
3. V případě samostatné instalace Tomcat
    * verze **7** a novější: smazat obsah adresáře `$CATALINA_HOME/endorsed`, který se kopíroval z původního `proarc-version-release.zip/tomcat/endorsed/*`
    * verze **6**: [instalovat](#tomcat) Tomcat **7** nebo novější
4. Nový `proarc.war` uložit do `$CATALINA_HOME/webapps`. Pokud se původní war rozbalil do adresáře, tak smazat adresář.
5. V `$PROARC_HOME/proarc.cfg` aktualizovat nastavení podle provedené instalace. Více [zde](Konfigurace).
6. V případě upgrade z verze 1.* je možno po prvním úspěšném spuštění nové verze odstranit `<Realm className="org.apache.catalina.realm.JDBCRealm" .../>` v souboru `$CATALINA_HOME/conf/server.xml`. Nadále se nevyužívá.

# Upgrade z verze 3.5.17 a starší #
Vzhledem k tomu, že od verze `3.5.18` jsou v náhledu vyhledávání nové informace (stavy jednotlivých exportů, status objektu, organizace) je nutné provést update všech objektů, který doplní do objektů elementy, které v nižších verzích nejsou.

1. Spustit aplikaci
2. Přihlásit se do aplikace pod uživatelem `proarc`
3. Ve [správě uživatelů](https://github.com/proarc/proarc/wiki/U%C5%BEivatel%C3%A9-spr%C3%A1va) přiřadit role (user, admin a superAdmin) a organizaci všem uživatelům.
4. Pod uživatelem `proarc` vytvořit jakýkoli objekt (není potřeba u něj cokoli vyplňovat).
5. Přepnout se do obrazovky `Hledat` (zde by nyní nemělo být nic k vyhledání kromě nově vytvořeného objektu).
6. Najít nově vytvořený objekt, kliknout na liště na tlačítko `Administrace` a vybrat možnost `Update všech objektů`.
   * Updatuje se rychlostí přibližně 100 000 objektů/hodinu. 
7. Během updatu se postupně zobrazují již updatované objekty objekty.

V případě vypnutí/spadnutí serveru/aplikace během updatu je možné po opětovném stratu serveru/aplikace pokračovat od bodu 1. 

# Upgrade na AKUBRU a SOLR #
ProArc podporuje od verze `3.9` uložiště AKUBRA a k indexování SOLR. Je to nastavené tak, že si uživatel při instalaci zvolí, jaké uložiště chce používat. Aplikace podporuje obě varianty. 

Konfigurace:
1. v souboru proarc.cfg je potřeba nakonfigurovat typ uložiště na AKUBRU. [Popis konfigurace](https://github.com/proarc/proarc/wiki/Konfigurace#Akubra-a-Solr)
2. Instalovat SOLR a nakonfigurovat ho. [Popis instalace](https://github.com/proarc/proarc/wiki/Instalace#solr)

V aplikaci:
1. Spustit aplikaci
2. Přihlásit se do aplikace pod uživatelem s právy `superadmin`.
3. V části hledat objekt v menu `Administrace` -> Spustit funkci `Indexovat všechny objekty do SOLRu`.
4. Během indexování se postupně objevují data v SOLRu.

V případě vypnutí/spadnutí serveru/aplikace během indexování je možné po opětovném stratu serveru/aplikace pokračovat od bodu 1. 


# Upgrade Schematu SOLRu #
Při určitých releasech (vždy označeno v Releasu) je potřeba udělat update SOLR schematu. Seznam všech verzí [zde.](https://github.com/proarc/proarc/tree/master/proarc-common/src/main/resources/cz/cas/lib/proarc/common/solr/schema) a aktuální balíčky dostupné [zde](https://github.com/proarc/proarc/tree/master/installation).

V takovém případě je postup následující:
1. Stáhněte si konfigurační soubory a slovníky buď z instalačního balíčku nebo přímo z git [repozitáře](https://github.com/proarc/proarc/tree/master/installation).
2. Stáhnuté soubory umístěte do adresáře <solr_home>/server/solr.
3. Otevřte administrační prostředí http://localhost:8983/.
4. V záložce core-admin vyberte odpovídající jádro a zmáčkněte tlačítko reload.
5. Poté spusťte aplikaci ProArc s novým warkem
6. V aplikaci ProArc spustit funkci `Indexaci objektů do SOLRu`

Může se updatovet schema
* Object Search [(odkaz na aktuální verzi schematu posledního vydaného releasu)](https://github.com/proarc/proarc/tree/master/proarc-common/src/main/resources/cz/cas/lib/proarc/common/solr/schema/object_schema_v3.xml): nahraďte obsah souboru <solr_home>/server/solr/searchCore/conf/managed-schema
* Logging Search [(odkaz na aktuální verzi schematu posledního vydaného releasu)](https://github.com/proarc/proarc/tree/master/proarc-common/src/main/resources/cz/cas/lib/proarc/common/solr/schema/log_schema_v1.xml): nahraďte obsah souboru <solr_home>/server/solr/loggingCore/conf/managed-schema

Vývojové issues mohou mít novější schema, než na které jsou odkazy, ale v takových issues je napsaáno, jaká verze, se má používat.
