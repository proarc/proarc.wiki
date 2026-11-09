V ProArcu ve Správě uživatelů, je možné pro každého uživatele vyplnit pole `Organizace`, `Role` a vlastnost `Smí spustit funkce převody modelů`.
Obě pole slouží k filtrování objektů v Hledání.



## Přihlášení přes Keycloak ##

V režimu `authenticators=keycloak` se uživatel přihlašuje přes Keycloak a musí mít realm roli `proarc`. Místní účet v ProArcu musí existovat před prvním přihlášením; automaticky se propojí podle jednoznačného e-mailu a následně se identifikuje dvojicí issuer a subject (`iss`, `sub`). Organizace, aplikační role a další oprávnění se nadále nastavují v ProArcu. Heslo spravuje Keycloak.

Postup přepnutí, přípravu správce a řešení chyb propojení popisuje [Přihlášení přes Keycloak](Keycloak).

## Pole Organizace ##
### Vyplnění hodnoty ###
V nabídce je seznam organizací, které systém používají. Pokud organizace není uvedena, je možné doplnit název, který neobsahuje bílé znaky a pomlčku. 
Při tvorbě objektů se automaticky každému objektu nastaví organizace, dle uživatele, který tento objekt vytvořil.

### Filtrování objektů dle Organizace ###
Uživatelé kteří mají vyplněnou organizaci vidí pouze objekty své organizace. Pokud jednu aplikaci využívá více oraginzací, je doporučené aby uživatelé byli rozděleni. Uživetelé z jedné organizace tak nemůžou přistupovat k objektům jiné organizace.





## Pole Role ##
V nabídce jsou tři hodnoty: `SuperAdmin`, `Admin` a `User`. 

### Role SuperAdmin ###
Uživatel s rolí `SuperAdmin` je administrátor celé aplikace. Ve vyhledávání vidí všechny objekty všech organizací. Doporučené je tuto roli dát uživateli `proarc` a případně dalším. 

Tento uživatel může editovat v záložce `ATM` organizaci objektů a zpracovatelů. 

### Role Admin ###
Uživatel s rolí `Admin` je lokální administrátor. Když jsou v aplikaci uživatelé s alespoň dvěmi organizacemi, lokální administrátor je ten, který vidí všechny objekty jeho organizace. 

Tento uživatel nemůže editovat v záložce `ATM` organizaci objektů, smí ale editovat zpracovatel objektu.

### Role User ###
Uživatel s rolí `User` je určena pro zpracovatele. 
Uživatel má oprávnění editovat metadata. 





## Vlastnosti uživatelů  ##
### Vlastnost: Smí spustit funkce převody modelů ### 
Možnost převádět modely mezi sebou (klsicky Strana na NDK stranu) smí dělat jen uživatel s rolí SuperAdmin nebo uživatel s povolenou vlastností `Smí spustit funkce převody modelů`. Tím se mu zpřístupní možnost `menu Administrace` u digitálních objektů a v tomto menu vidí pouze možnosti převodů modelů. 

Pozn.: Pokud by byl zájem o další vlastnosti (obnovit modely, update všech modelů) založte prosím issue s odůvodněním, proč to musí být speciální vlastnost a nevyhovuje, aby toto směl dělat jen SuperAdmin.

### Vlastnost: Smí spustit funkce update modelů ### 
Možnost updatovat modely (po změně standardu) smí dělat jen uživatel s rolí SuperAdmin nebo uživatel s povolenou vlastností `Smí spustit funkce update modelů`. Tím se mu zpřístupní možnost `menu Administrace` u digitálních objektů a v tomto menu vidí pouze možnosti updatu modelů. 

Pozn.: Pokud by byl zájem o další vlastnosti (obnovit modely, update všech modelů) založte prosím issue s odůvodněním, proč to musí být speciální vlastnost a nevyhovuje, aby toto směl dělat jen SuperAdmin.




## ATM - zpracovatel objektu ##
Pokud je v konfiguraci zapnuté filtrování objektů podle zpracovatele:
`search.filter.processor=true`
Vyhledá mu proarc jen objekty, které má přiřazené ke zpracování (přiřazení probíhá v záložce `ATM` vybráním příslušného uživatel v poli `Zpracovatel`) a objekty, které mají nastaveny ke zpracování všichni (defaultní hodnota). 

Ostatní uživatelé s rolí `User` nevidí v Hledávání objekty, které má přiřazený jiný uživatel.
Uživatelé s rolí `SuperAdmin` a `Admin` vidí všechny objekty.

Defaulně je toto filtrování vypnuté. Pokud je nastaveno:
`search.filter.processor=false`
nebo pokud se používá defaulní hodnota, vidí všichni uživatelé s rolí `User` to samé jako uživatel s rolí `Admin`.


