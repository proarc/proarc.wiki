Definice RDFlow (workflow.xml)

Popis struktury workflow a logiky procházení jednotlivých úkolů je definován pomocí XML dokumentu workflow.xml. 

Definice se skládá ze čtyř základních oblastí.
1. Definice předmětů zpracování (material)
2. Definice hodnot pro comba (valuemap)
3. Definice typů prací včetně jejich parametrů (task)
4. Definice profilů zpracování (job)

Definice předmětu zpracování (material)
Předmět zpracování, resp. Materiál je zastřešující pojem pro jak fyzický tak i digitální objekt, který je využíván při realizaci práce na úkolu. Například k úkolu skenování je použita Fyzická předloha a během něho vznikne adresář surových skenů. 
Aby mohl být materiál v RDFlow použit, musí být neprve definován pomocí elementu <material>. Zvolen je unikátní systémový název (name), typ materiálu (type) a jazyková lokalizace (title).
 
Materiál má 3 typy:
PHYSICAL_DOCUMENT
DIGITAL_OBJECT
FOLDER

Příklad:

<material name="material.physicalObject" type="PHYSICAL_DOCUMENT">
        <title lang="cs">Fyzická jednotka</title>
</material>
<material name="material.folder.rawScan" type="FOLDER">
        <title lang="cs">Adresář surových skenů</title>
</material>
<material name="material.folder.masterCopy" type="FOLDER">
        <title lang="cs">Adresář upravených skenů</title>
</material>
<material name="material.folder.ocr" type="FOLDER">
        <title lang="cs">Adresář souborů OCR</title>
</material>
<material name="material.digitalDocument" type="DIGITAL_OBJECT">
        <title lang="cs">Digitální dokument</title>
</material>
    

Definovaný materiál může být použit při definice konkrétního typu práce (task) v elementu "setMaterial", viz. Definice typů práce (task).


Definice hodnot comba (valuemap)
Element <valuemap> umožnuje definovat seznam hodnot, který je pak používán u parametrů reprezentovaných comboboxem.
Systémový název seznamu je uveden v atributu "name". Položky seznamu mohou být definovány buď přímo v XML pomocí elementu "value" nebo  odkazem na externí zdroj pomocí atributu "source". 

Příklad:
<valuemap name="proarc.device.scanner" source="PROARC" ></valuemap>

<valuemap name="wf.valuemap.boolean"  >
        <value key="0">Ne</value>
        <value key="1">Ano</value>
</valuemap>

<valuemap name="wf.valuemap.fileFormat"  >
        <value>tiff</value>
        <value>jp2</value>
        <value>xml</value>
        <value>txt</value>
        <value>pdf</value>
        <value>jpeg</value>
</valuemap>





Definované seznamy hodnot mohou být použity při definici parametrů, viz. Definice typů práce (task)

Definice typů práce (task)
Element "task" slouží k definici typu práce. Unikátní systémový název práce je definován pomocí atributu "name". Dále jsou doplěny jazykové varianty názvu a nápovědy pomocí elemetů "title" a "hint". Použitý materiál je nastaven pomocí elementu "setMaterial", kde atribut "materialRef" obsahuje hodnotu odpovídající "material @name" a atribut "way" určuje jestli se jená o vstup nebo výstup. 

Definice parametrů (param)
V rámci definice typů práce jsou definovány i parametry pomocí elementu "param".  Unikátní systémový název je uveden v atributu "name". Atribut "type" definuje datový typ  (NUMBER, STRING,DATETIME) a reprezentaci atribut "displayType" (COMBOBOX, CHECKBOX, DATETIME, TEXT, TEXTAREA). Atribut "datasource" odkazuje na droj seznamu položek definovaný v elemetu "valuemap". Pokud je parametr povinný je atribut "required" roven TRUE.
Jazykové varianty názvu parametu a nápovědy jsou definovány pomocí elementů "title" a "hint".

Příklad:
<task name = "task.scan">
        <title lang="cs">Skenování</title>
        <hint lang="cs">Skenování.</hint>
        <hint lang="en">Scanning</hint>
        <setMaterial materialRef="material.physicalObject" way="INPUT" />
        <setMaterial materialRef="material.folder.rawScan" way="OUTPUT" />
        <param name="param.scan.numberOfScans" required="true" type="NUMBER" >
            <title lang="cs">Počet skenů</title>
            <hint lang="cs">Počet skenů</hint>
            <title lang="en">Number of scans</title>
            <hint lang="en">Number of scans.</hint>
        </param>
        <param name="param.scan.scanner" type="STRING" displayType="COMBOBOX" datasource="proarc.device.scanner" >
            <title lang="cs">Skener</title>
            <hint lang="cs">Skener</hint>
            <title lang="en">Scanner</title>
            <hint lang="en">Scanner</hint>
        </param>
        <param name="param.scan.fileFormat" type="STRING" displayType="COMBOBOX" datasource="wf.valuemap.fileFormat" >
            <title lang="cs">Formát souboru</title>
            <hint lang="cs">Formát souboru</hint>
            <title lang="en">File format</title>
            <hint lang="en">File format</hint>
        </param>
        <param name="param.scan.date" type="DATETIME" >
            <title lang="cs">Datum skenování</title>
            <hint lang="cs">Datum skenování</hint>
            <title lang="en">Date of scanning</title>
            <hint lang="en">Date of scanning</hint>
        </param>
        <param name="param.scan.dpi" type="NUMBER" >
            <title lang="cs">DPI</title>
            <hint lang="cs">Rozlišení DPI</hint>
            <title lang="en">dpi</title>
            <hint lang="en">Dots per inch.</hint>
        </param>
        </task>        




Definice profilu zpracování (job)

Profil zpracování je sada úkolů, které mají být zpracovány v rámci jednoho záměru. Profil je definován v rámci elementu "job". V atributu "name" je definován systémový název profilu a priorita zpracování  v atributu "priority"  (1-4). Jazykové varianty názvu a nápovědy jsou definované pomocí elementů "title" a "hint". Pomocí elementu "worker" může být nastaven implicitní pracovník. 
Jednotlivé kroky, resp. úkoly jsou poté popsány pomocí elementu "step", jehož  atribut "taskRef" odkazuje na typ práce (task). Pokud je atribut "optional" roven "true", jedná se o nepovinný krok, který není implicitně v záměru vytvořen, ale je nabízen jako volitelný krok v kontextovém menu. 
Pomocí elementu "blocker" jsou definovány závislosti mezi kroky, resp. typy prací. V případě, že jsou předem známy hodnoty některých parametrů, je možé je nastavit pomocí elementu "setParam".

Příklad:
<job name="job.testJob" priority="2">
        <worker>novakJan</worker>
        
        <title lang="cs">Testovací profil</title>
        <title lang="en">Test</title>
        <hint lang="cs">Testovací profil slouží k předvedení základních vlastností.</hint>
        <hint lang="en">Test</hint>
       
        <step taskRef="task.pageCutting" optional="true"></step>
        <step taskRef="task.scan">
            <blocker taskRef="task.pageCutting"/>
            <setParam paramRef="param.scan.dpi">300</setParam>
            <setParam paramRef="param.scan.imageColor">greyscale</setParam>
            <setParam paramRef="param.scan.fileFormat">tiff</setParam>
        </step>
        <step taskRef="task.scanOfCover">
            <setParam paramRef="param.scanOfCover.dpi">300</setParam>
            <setParam paramRef="param.scanOfCover.imageColor">color</setParam>
            <setParam paramRef="param.scanOfCover.fileFormat">tiff</setParam>
        </step>
        <step taskRef="task.kontrolaSkenovani">
            <blocker taskRef="task.scan"/>
            <blocker taskRef="task.scanOfCover"/>
        </step>
        <step taskRef="task.importFolderToProArc">
            <blocker taskRef="task.scan"/>
        </step>
        <step taskRef="task.pageMetadata">
            <blocker taskRef="task.importFolderToProArc"/>
        </step>
        <step taskRef="task.linkingToDigitalObject">
            <blocker taskRef="task.pageMetadata"/>
        </step>
        <step taskRef="task.exportK4">
            <blocker taskRef="task.linkingToDigitalObject"/>
        </step>
        <step taskRef="task.importDigitLibrary">
            <blocker taskRef="task.exportK4"/>
        </step>
        
        
</job>





