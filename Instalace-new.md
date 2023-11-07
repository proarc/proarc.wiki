# Obsah #
* [Požadavky na server](#po%C5%BEadavky-na-server)
* [Instalace](#instalace)
 * [PostgreSQL](#postgresql)
 * [Fedora Commons](#fedora-commons)
 * [SOLR](#solr)
 * [Tomcat](#tomcat)
 * [ProArc](#proarc)
* [Upgrade na AKUBRU](#upgrade-na-AKUBRU-a-SOLR)

# Požadavky na server #
  * OS *NIX 64 bit, případně MS Windows
  * RAM doporučeno 8 GB
  * Disk min. OS + aplikace + RDBMS data + uživatelský prostor pro import digitalizovaných dat a exporty

# Instalace #

Instalační balík je k dispozici [zde](https://drive.google.com/folderview?id=0B_yPKwM70Ky1WHMtVHdBXzczcTQ&usp=sharing).

Vytvoření systémové složky a uživatele pod kterým poběží aplikační server.
  * Vytvořit složku “data” v rootu -> sudo mkdir /data
  * Založit uživatele “proarc” a nastavit mu home do složky “/data” + pridat ho do sudo users -> sudo useradd -s /bin/bash -d /data/proarc -m -G sudo proarc
  * Dát tomuto uživateli heslo -> sudo passwd proarc
  * Vytvoření složky “install” ve složce “/data” -> sudo mkdir /data/install
	- Změna vlastníka na proarc -> sudo chown proarc:proarc install
  * Vytvoření složky “proarc” ve složce “/data” -> sudo mkdir /data/proarc
	- Změna vlastníka na proarc -> sudo chown proarc:proarc proarc
  * Vytvoření složky “java” ve složce “/data/proarc” -> sudo mkdir /data/proarc/java
	- Změna vlastníka na proarc -> sudo chown proarc:proarc proarc

Přidat systémové proměnné
  * Nastavit proměnné -> sudo nano /data/proarc/.bashrc
	  ```sh
	  export JAVA_HOME=/data/proarc/java/jdk1.8.0_231
	  export CATALINA_HOME=/data/opt/tomcat
	  export FEDORA_HOME=/data/fedora
	  export JAVA_OPTS=" -Djava.awt.headless=true -XX:+HeapDumpOnOutOfMemoryError"
	  export PATH=$PATH:$FEDORA_HOME/server/bin:$FEDORA_HOME/client/bin:$CATALINA_HOME/bin:$JAVA_HOME/bin
	  export PROARC_HOME=$HOME/.proarc
	  ```
  * Načíst upravený file -> source .bashrc

List nezbytných aplikací:
  * [Java](http://www.java.com) Oracle JDK **1.8** nejnovější verzi
	- manuálně zkopírovat jdk-8u231-linux-x64.tar.gz do /data/install
	- rozbalit -> $tar -xvfc jdk-8u231-linux-x64.tar.gz
	- přesunout -> $mv /data/install/jdk1.8.0._231 /data/proarc/java
  * Databáze [PostgreSQL](#postgresql) **9** nebo novější
  * Úložiště [Fedora Commons](#fedora-commons) **3.8.1**
  * Aplikační server [Apache Tomcat](#tomcat) (volitelné)
  * Kakadu
	- Manuálně zkopírovat složku KDU7A2 do /data/proarc

Do připraveného aplikačního serveru se nainstaluje [ProArc](#proarc).

## PostgreSQL ##

Postup instalace viz. https://www.postgresql.org.

  * konfigurovat pg_hba.conf a nastavit všechny oveřovací metody na 'trust' -> /ect/posgresql/14/main/
	- restartovat postgres po úpravě
  * tvorba usera a databáze
	- Přepnutí do db -> psql
		```sh
		CREATE ROLE "fedoraAdmin" LOGIN PASSWORD 'fedoraAdmin';
		CREATE DATABASE "fedora3" WITH ENCODING='UTF8' OWNER="fedoraAdmin";
		CREATE ROLE "proarcAdmin" LOGIN PASSWORD 'proarcAdmin';
		CREATE DATABASE "proarc" WITH ENCODING='UTF8' OWNER="proarcAdmin";
		```

## Fedora Commons ##

Postup instalace viz. https://wiki.duraspace.org/display/FEDORA38/Installation+and+Configuration.

Parametry instalace:
  * Stažení -> wget http://downloads.sourceforge.net/fedora-commons/fcrepo-installer-3.8.1.jar	
  * Spuštění instalace -> java -jar fcrepo-installer-3.8.1.jar
  * Installation type => custom
	  - Fedora home directory => default (pokud je cesta /data/proarc/fedora)
	  - Fedora administrator password => fedoraAdmin
	  - Fedora server host => default
	  - Fedora application server context => default
	  - Authentication requirement for API-A => default
	  - SSL availability => default
	  - SSL required for API-A => default
	  - SSL required for API-M => false
	  - Servlet engine => default
	  - Tomcat home directory => default
	  - Tomcat HTTP port => default
	  - Tomcat shutdown port => default
	  - Tomcat Secure HTTP port => default
	  - Keystore file => included
	  - Database => postgresql
	  - Postgresql JDBC driver => default
	  - Database username => fedoraAdmin
	  - Database password => fedoraAdmin
	  - JDBC URL => default
	  - JDBC DriverClass => default
	  - Use upstream HTTP authentication (Experimental Feature) => default
	  - Enable FeSL AuthZ (Experimental Feature) => default
	  - Policy enforcement enabled => default
	  - Low Level Storage => default
	  - Enable Resource Index => true
	  - Enable Messaging => default
	  - Deploy local services and demos => false
  	  - Installation complete

  * pokuď při instlaci fedory dojde u kroku zadávání db k této chybe: “Unable to connect to Postgres DB due to the authentication type 10 is not supported” tak se musí udělat úpravy v pg_hba.conf, postgresql.conf a po těchto upravách restartovat server a udělat update hesel pro uživatele fedoraAdmin a proarcAdmin:
	  ```sh
	  ALTER ROLE “fedoraAdmin” WITH PASSWORD 'fedoraAdmin';
	  ALTER ROLE “proarcAdmin” WITH PASSWORD 'proarcAdmin';
	  ```
	  
  * spustit a zastavit tomcat aby se vytvořila složka 'data' a její obsah
  	  - “fedora/tomcat/bin” -> sh startup.sh
	  - “fedora/tomcat/bin” -> sh shutdown.sh
  * Otestovat, jestli fedora běží -> http://hostname:8080/fedora

Po instalaci je nutné dokonfigurovat:
  
  * Změnit nebo zrušit pravidlo `$FEDORA_HOME/data/fedora-xacml-policies/repository-policies/default/deny-unallowed-file-resolution.xml` tak, aby Fedora umožnila import FOXML souborů z uživatelského prostoru ProArcu. Deaktivaci lze provést buď editací XACML pravidel v souboru nebo jeho prostým odstraněním. Editace XACML pravidel je popsána v dokumentaci úložiště Fedora Commons.
  
  * Přidat `org.apache.cxf.jaxrs.impl.WebApplicationExceptionMapper/addMessageToResponse=true` do `<jaxrs:providers>` v souboru `$FEDORA_HOME/server/config/spring/web/jaxrs/objects-jaxrs.xml`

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

  * Zkontrolovat, jestli `$FEDORA_HOME/server/config/mime-to-extensions.xml` obsahuje MIME registraci Vámi používaných souborů. Registrace ovlivňuje pouze přidání správné koncovky názvu souboru, v případě stažení a uložení obsahu prohlížečem. Nutno doplnit např. `image/jp2` pro JPEG2000:

    ```xml
    <mime-mapping>
      <mime-type>image/jp2</mime-type>
      <extension>jp2</extension>
    </mime-mapping>
    ```

## SOLR ##

Nejdříve je nutné stáhnout SOLR (vyvíjeno proti verzi 8.11) jako stamostatný [server](http://www.apache.org/dyn/closer.lua/lucene/solr/6.3.0). (Možnost mít SOLR jako vedlejší webovou aplikaci v rámci jednoho tomcatu už není podporována. Viz: https://wiki.apache.org/solr/WhyNoWar
	
	* curl -O https://dlcdn.apache.org/solr/solr/9.4.0/solr-9.4.0-slim.tgz
	
Nainstalujte server dle [návodu](https://cwiki.apache.org/confluence/display/solr/Installing+Solr)
	
	* Rozbalení -> tar -xvzf solr-9.4.0-slim.tgz
	* Přejít do složky -> cd solr-9.4.0-slim/bin/
	* Instalace -> sudo ./install_solr_service.sh ~/solr-9.4.0-slim.tgz
	* Ověřit ze solr běží -> localhost:8983/solr/#/

Stáhněte si konfigurační soubory a slovníky buď z instalačního balíčku nebo přímo z git [repozitáře](https://github.com/proarc/proarc/blob/development/proarc-common/src/main/resources/cz/cas/lib/proarc/common/solr/schema/schema_v1.xml).
Stáhnuté soubory umístěte do adresáře <solr_home>/server/solr/search

Otevřte administrační prostředí http://localhost:8983/.
	
	* V administračním prostředí vytvořte nové jádro search. (name uveďte proarc, instanceDir rovnež)
	* Ostatní může zůstat jak je implicitně předdefinováno.

Do adresáře $PROARC_HOME nakopírujte konfigurační [soubor SOLRu](https://github.com/proarc/proarc/blob/development/proarc-common/src/main/resources/cz/cas/lib/proarc/common/config/akubra.properties) a nastavte proměnné dle [konfigurace](https://github.com/proarc/proarc/wiki/Konfigurace#Akubra-a-Solr);

Průběh indexování je detailně popsán v bodě [Upgrade na AKUBRU](#upgrade-na-AKUBRU-a-SOLR)
 	
	* nastavit v akubra.cfg:
		- objectStore.path=/data/proarc/fedora/data/objectStore
		- datastreamStore.path=/data/proarc/fedora/data/datastreamStore
		- solrSearchHost=http://localhost:8983/solr/proarc (proarc je jmeno coru v solru - muze se zmenit)
		- solrProcessingHost=http://localhost:8983/solr/proarc (proarc je jmeno coru v solru - muze se zmenit)
	
	* Do adresáře $PROARC_HOME nakopírujte konfigurační soubor SOLRu (akubra.properties) a nastavte proměnné dle konfigurace;
		  - V souboru je nutné vyplnit správnou cestu k uložišti a struktuře datastreamStoru a objectStoru.
		  - Poté je nutné nakonfigurovat adresu, kde běží solr, jeho název indexu a přihlašovací jméno a heslo.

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

4. Do adresáře `$CATALINA_HOME/lib` zkopírovat JDBC ovladač podle verze instalované databáze. (např.: postgresql-42.6.0.jar)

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