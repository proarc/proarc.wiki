Na starý Tomcat (verze 7) je potřeba nasadit warko, které je builděné pod Javou 8 ale obsahuje nějaké dependencies, které jsou pod Javou 9 a novější (11, 14, 18).

V takovém případě může Tomcat házet chybu např: org.apache.tomcat.util.bcel.classfile.ClassFormatException: Invalid byte tag in constant pool: 19

Řešením je zjistit aktuální verzi Tomcatu:
```
cd @CATALINA_HOME/lib/
java -cp catalina.jar org.apache.catalina.util.ServerInfo
```

Pokud je verze starší než 7.0.76 tak je řešením nahradit Tomcat verzi 7.0.76. Nový Tomcat je samozřejmě potřeba [nakonfigurovat](https://github.com/proarc/proarc/wiki/Instalace#konfigurace-tomcat).

Obdoba je i pro ostatni tomcaty.
Fixnuto by melo byt ve verzich:

- trunk for 9.0.0.M18 onwards
- 8.5.x for 8.5.12 onwards
- 8.0.x for 8.0.42 onwards
- 7.0.x for 7.0.76 onwards