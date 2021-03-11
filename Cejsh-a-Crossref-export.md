Pro umožnění exportu ve formátu CEJSH a CROSSREF je nutné na úrovní proarc.cfg, workflow.xml vytvořit soubor (doporučený název: `journalsInfo.xml`). Do tohoto souboru vyplnit informace o jednotlivých časopisech. Na tento soubor následně [nastavit cestu](https://github.com/proarc/proarc/wiki/Konfigurace#crossrefcejsh-export) pomocí elementu `export.cejsh_crossref.journals.path=`. Pokud je dodržen doporučený název, cesta vypadá `export.cejsh_crossref.journals.path=${proarc.home}/journalsInfo.xml`.


## Ukázka časopisu ##

```properties
<journal issn="0009-0468">
 <title>Česká literatura: časopis pro literární vědu</title>
 <discipline>Czech literature</discipline>
 <publisherAddress>Ústav pro českou literaturu AV ČR, v.v.i., Na Florenci 1420/3, 110 00  Praha 1, Czech Republic</publisherAddress>
 <journalId>f9f595d7-4116-11e1-99e8-005056a60003</journalId>
 <publisherId></publisherId>
 <publisher>Institute of Czech Literature, Academy of Sciences of the Czech Republic</publisher>
 <journalFrequency>6x ročně</journalFrequency>
 <journalWWW>https://www.ucl.cas.cz/cs/casopis-ceska-literatura</journalWWW>
 <institutionWWW>http://www.ucl.cas.cz/cs/</institutionWWW>
 <editorialOffice></editorialOffice>
 <depositorName>Ústav pro českou literaturu AV ČR, v. v. i.</depositorName>
 <emailAddress>dlib@lib.cas.cz</emailAddress>
</journal>
```

# Ukázka celého souboru #
```properties
<?xml version="1.0" encoding="UTF-8"?>
<cejsh>
    <journal issn="0231-5955">
        <title>Acta Comeniana</title>
        <discipline>PHILOSOPHY</discipline>
        <publisherAddress>Acta Comeniana, redakce, Filosofický ústav AV ČR, v.v.i., Jilská 1, 110 00  Praha 1, Czech Republic</publisherAddress>
        <journalId>9358223b-b135-388f-a71e-24ac2c8422c7</journalId>
        <publisherId>18ec9101-da63-3687-b222-87ff0f2b4978</publisherId>
        <publisher>Institute of the Czech Language, Academy of Sciences of the Czech Republic</publisher>
        <journalFrequency></journalFrequency>
        <journalWWW></journalWWW>
        <institutionWWW></institutionWWW>
        <editorialOffice></editorialOffice>
        <depositorName>Ústav pro jazyk český AV ČR, v. v. i.</depositorName>
        <emailAddress>test@seznam.cz</emailAddress>
    </journal>
    <journal issn="1211-4413">
        <title>Acta Onomastica</title>
        <discipline>PHILOLOGY___LINGUISTICS</discipline>
        <publisherAddress>Acta onomastica, redakce, Ústav pro jazyk český AV ČR, v.v.i., Letenská 4, 118 51  Praha 1, Czech Republic</publisherAddress>
        <publisher>Institute of the Czech Language, Academy of Sciences of the Czech Republic</publisher>
        <journalId>7bb33933-19b8-30c2-b6e2-0001b3e8b6fc</journalId>
        <publisherId>c72cc013-68ec-3954-9ac5-9a760e1d62e9</publisherId>
        <journalFrequency>ANNUAL</journalFrequency>
        <journalWWW>http://www.ujc.cas.cz/casopisy/acta-onomastica/current-issue-archive/</journalWWW>
        <institutionWWW>http://www.ujc.cas.cz/casopisy/acta-onomastica/</institutionWWW>
        <editorialOffice>Ústav pro jazyk český AV ČR, v. v. i., oddělení onomastiky, Valentinská 1, 116 46 Praha 1, Czech Republic</editorialOffice>
        <depositorName>Ústav pro jazyk český AV ČR, v. v. i.</depositorName>
        <emailAddress></emailAddress>
    </journal>
</cejsh>
```

