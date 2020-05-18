V ProArcu ve správě uživatelů, je možné u každého uživatele vyplnit pole `Organizace` a `Role`.

Obě pole slouží k filtrování objektů ve vyhledávání.

## Pole Organizace ##
### Vyplnění hodnoty ###
V nabídce jsou organizace, o kterých víme, že systém používají. Pokud zde vaše organizace není, je možné sem vepsat jakoukoli hodnotu, která neobsahuje bílé znaky a pomčku. 

Při tvorbě objektů se každému objektu nastaví organizace, které je shodná s organizací uživatele, který tento objekt vytvořil.

### Filtrování podle objektů podle Organizace ###
Uživatelé kteří mají vyplněnou organizaci vidí pouze objekty této organizace. Pokud jednu aplikaci využívá více knihoven, je doporučené aby uživatelé byly rozděleni podle organizací a poté jsou i objekty rozdělené podle organizací. Uživetelé z jedné organizace tak nemůžou přistupovat k objektům jiné organizace.



## Pole Role ##
V nabídce jsou tři možnosti: `SuperAdmin`, `Admin` a `User`. 

### Role SuperAdmin ###
Uživatel s rolí `SuperAdmin` je administrátor celé aplikace. Ve vyhledávání vidí všechny objekty všech institucí. Doporučené je tuto roli dát uživateli `proarc` a případně dalším. 

Tento uživatel může editovat v záložce `ATM` organizaci objektů a zpracoavatele objektu. 


### Role Admin ###
Uživatel s rolí `Admin` je lokální administrátor. Když jsou v aplikaci uživatelé s alespoň dvěmi institucemi, lokální administrátor je ten, který vidí všechny objekty jeho organizace. 

Tento uživatel nemůže editovat v záložce `ATM` organizaci objektů, smí ale editovat zpracovatel objektu.

### Role User ###
Uživatel s rolí `User` je brán jako zpracovatel dat. 
Smí pouze editovat metadata, nemůže editovat v záložce `ATM` organizaci objektů ani zpracovatele objektu.



### ATM - zpracovatel objektu ###
Pokud je v konfiguraci zapnuté filtrování objektů podle zpracovatele:
`search.filter.processor=true`
Vyhledá mu proarc jen objekty, které má přiřazené ke zpracování (přiřazení probíhá v záložce `ATM` vybráním příslušného uživatel v poli `Zpracovatel`) a objekty, které mají všichni nastavený ke zpracování (defaultní hodnot). 

Ostatní uživatelé s rolí `User` nevidí ve vyhledávání objekty, které má přiřazený jiný uživatel.
Uživatelé s rolí `SuperAdmin` a `Admin` vidí všechny objekty bez ohledu na to, kdo je má přiřazené na zpracování.


Defaulně je toto filtrování vypnuté. Pokud je nastaveno:
`search.filter.processor=false`
nebo pokud se používá defaulní hodnota, vidí všichni uživatelé s rolí `User` to samé jako uživatel s rolí `Admin`.


