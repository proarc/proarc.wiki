# Obsah #
* [Požadavky na server](#po%C5%BEadavky-na-server)
* [Instalace](#instalace)
 * [PostgreSQL](#postgresql)
 * [SOLR](#solr)
 * [Tomcat](#tomcat)
 * [ProArc](#proarc)
* [Upgrade schémat SOLRu](#upgrade-schematu-solru)

# Požadavky na server #

  * OS *NIX 64 bit
  * RAM doporučeno 32 GB
  * Disk min. OS + aplikace + RDBMS data + uživatelský prostor pro import digitalizovaných dat a exporty (alespoň 1 TB)

# Instalace #

Instalační balík je k dispozici [zde](https://github.com/proarc/proarc/releases).

Před instalací aplikace je nutné instalovat následující komponenty:

  * [Java](http://www.java.com) Oracle JDK **21** nejnovější verzi
  * Databáze [PostgreSQL](#postgresql) **13** nebo novější
  * Aplikační server [Apache Tomcat](#tomcat) **10.1** nejnovější verzi

a vytvořit systémového uživatele pod kterým poběží aplikační server.

Do připraveného aplikačního serveru se nainstaluje [ProArc](#proarc).

## PostgreSQL ##

Postup instalace na [stránkách postgresu](https://neon.com/postgresql/postgresql-getting-started/install-postgresql-linux).

  1. a uživatele **`proarcAdmin`** s přístupem k databázi **`proarc`**.

## SOLR ##

Nejdříve je nutné stáhnout SOLR (vyvíjeno proti verzi 8.11, provozováno je i na solr 9.6, 9.7) jako stamostatný [server](https://solr.apache.org/downloads.html).

Nainstalujte server dle [návodu](https://cwiki.apache.org/confluence/display/solr/Installing+Solr)

Stáhněte si konfigurační soubory a slovníky buď z instalačního balíčku nebo přímo z git [repozitáře](https://github.com/proarc/proarc/tree/master/installation).
Stáhnuté soubory umístěte do adresáře <solr_home>/server/solr.

Otevřte administrační prostředí http://localhost:8983/.
V záložce core-admin vyberte odpovídající jádro a zmáčkněte tlačítko reload.

Do adresáře $PROARC_HOME nakopírujte konfigurační [soubor SOLRu](https://github.com/proarc/proarc/blob/development/proarc-common/src/main/resources/cz/cas/lib/proarc/common/config/akubra.properties) a nastavte proměnné dle [konfigurace](https://github.com/proarc/proarc/wiki/Konfigurace#Akubra-a-Solr);

Průběh indexování je popsán v bodě [Upgrade na AKUBRU](#upgrade-na-AKUBRU-a-SOLR)

## Tomcat ##

Zprovoznit Tomcat 10.1 nejnovější verze. Z bezpečnostních důvodů by uživatelé neměli přistupovat přímo na aplikační server a komunikace by měla probíhat s využitím HTTPS. Záleží na konkrétní instalaci.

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

Login administrátora po instalaci je `proarc/proarcAdmin`. Heslo lze změnit v aplikaci v sekci Profil nebo ve formuláři po kliknutí na jméno uživatele na začátku stránky.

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
* Object Search [(odkaz na aktuální verzi schematu posledního vydaného releasu)](https://github.com/proarc/proarc/tree/master/proarc-common/src/main/resources/cz/cas/lib/proarc/common/solr/schema/object_schema.xml): nahraďte obsah souboru <solr_home>/server/solr/searchCore/conf/managed-schema
* Logging Search [(odkaz na aktuální verzi schematu posledního vydaného releasu)](https://github.com/proarc/proarc/tree/master/proarc-common/src/main/resources/cz/cas/lib/proarc/common/solr/schema/log_schema.xml): nahraďte obsah souboru <solr_home>/server/solr/loggingCore/conf/managed-schema

Vývojové issues mohou mít novější schema, než na které jsou odkazy, ale v takových issues je napsaáno, jaká verze, se má používat.
