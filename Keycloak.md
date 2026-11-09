# Přihlášení přes Keycloak

Tento návod popisuje implementaci ve větvi `master` k verzi 5.1.5 (ověřeno proti commitu `ff1c9fd99`). Při nasazení starší verze nejprve ověřte, že obsahuje podporu uvedených properties a endpointu `/auth/config`.

ProArc používá právě jeden způsob přihlášení: místní účty (`authenticators=proarc`, výchozí nastavení) nebo Keycloak (`authenticators=keycloak`). Kombinace obou hodnot a neznámé hodnoty zabrání inicializaci autentizace. V režimu Keycloak vyžadují `/rest`, `/rest/*` a `/isLogged` přístupový token v hlavičce `Authorization: Bearer <access_token>`. Místní session přístup nenahradí.

## Příprava Keycloaku

Lze použít samostatný realm pro ProArc nebo realm sdílený s Krameriem. Pro sdílené SSO používejte stejný realm; pouhé přidání druhého realmu mezi důvěryhodné issuery společné SSO nevytvoří.

1. V realmu vytvořte OpenID Connect klienta, například `proarc`. Nastavte `Client authentication` na `Off`, zapněte `Standard flow` a používejte Authorization Code s PKCE `S256`. Prohlížečový klient nemá client secret. Postup pro veřejného klienta, redirect URI a origins popisuje [dokumentace JavaScript adaptéru](https://www.keycloak.org/securing-apps/javascript-adapter).
2. Vyplňte `Valid Redirect URIs`, `Web Origins` a `Valid post logout redirect URIs` podle skutečné adresy klienta ProArcu a jeho návratových URL. Rozlišujte adresu webového klienta a adresu API.
3. Vytvořte **realm roli** `proarc` a přiřaďte ji uživatelům nebo skupinám, které smějí aplikaci používat. Zajistěte, aby mapper rolí vkládal tuto roli do `realm_access.roles` přístupového tokenu. Samotná client role stejného jména tuto podmínku nesplní.
4. Přidejte mapper typu `Audience` do scope přiřazeného klientovi. Pro níže uvedený příklad nastavte audience `proarc` a její vložení do access tokenu. Audience prohlížečového klienta se do access tokenu automaticky přidávat nemusí; viz [správa audience a mapperů](https://www.keycloak.org/docs/latest/server_admin/index.html#_audience).
5. Pro přihlášení žádejte scope `openid` a pro první propojení místního účtu také `email`. Zajistěte vložení `email` do access tokenu. Nepoužívejte `offline_access`; API takové tokeny odmítá. Přístupový token musí mít podpis `RS256`.

## Minimální konfigurace API

Do `$PROARC_HOME/proarc.cfg` vložte vlastní hodnoty:

```properties
authenticators=keycloak
keycloak.issuer=https://sso.example.org/realms/proarc
keycloak.clientId=proarc
keycloak.trustedIssuers=https://sso.example.org/realms/proarc
```

Po změně autentizace restartujte ProArc. Úpravy provádějte v `proarc.cfg`; generovaný `proarc.cfg.template` se přepisuje.

| Property | Povinnost a význam |
| --- | --- |
| `authenticators` | Právě jedna hodnota `proarc` nebo `keycloak`. Výchozí je `proarc`. |
| `keycloak.issuer` | Povinná URL hlavního realmu; musí přesně odpovídat tokenovému `iss` a být v `keycloak.trustedIssuers`. Tuto URL API zveřejňuje pro přihlášení webového klienta. |
| `keycloak.clientId` | Povinné ID veřejného klienta. API vyžaduje stejnou hodnotu v tokenovém `azp`. |
| `keycloak.trustedIssuers` | Povinný seznam přesných URL důvěryhodných realmů, oddělených čárkou nebo uvedených v opakovaných položkách. Bez seznamu režim Keycloak nenastartuje. |
| `keycloak.audience` | Hodnota, kterou musí obsahovat tokenové `aud`. Pokud property chybí, použije se `keycloak.clientId`. |
| `keycloak.httpTimeoutMillis` | Timeout připojení i čtení při volání Keycloaku v milisekundách. Výchozí `5000`, povolený rozsah `1` až `60000`. |
| `keycloak.issuerProfiles` | Volitelný seznam jmen profilů oddělených čárkou. Jména mohou obsahovat pouze písmena ASCII, číslice, `_` a `-`. |
| `keycloak.issuerProfiles.<id>.issuer` | Povinná URL realmu daného profilu, která již musí být v `keycloak.trustedIssuers`. Jeden issuer smí mít nejvýše jeden profil. |
| `keycloak.issuerProfiles.<id>.clientId` | Volitelné očekávané `azp` pro tento issuer. Bez hodnoty dědí hlavní `keycloak.clientId`. U hlavního issueru musí zůstat shodné s hlavním client ID. |
| `keycloak.issuerProfiles.<id>.audience` | Volitelné očekávané `aud` pro tento issuer. Pokud profil obsahuje vlastní `clientId`, výchozí audience je toto ID; jinak dědí hlavní audience. |

URL issuerů musí používat HTTPS a nesmí končit lomítkem ani obsahovat přihlašovací údaje, query nebo fragment. HTTP je povoleno pouze pro hostitele `localhost` a `127.0.0.1`. Je-li Keycloak publikovaný například pod `/auth`, patří tento prefix i do issuer URL.

API ze serveru ProArcu volá `<issuer>/protocol/openid-connect/certs` a `<issuer>/protocol/openid-connect/userinfo`. Zajistěte dostupnost těchto adres a důvěryhodný TLS certifikát pro JVM. Přesměrování se při těchto voláních nenásledují. Kontrola `userinfo` probíhá u každého chráněného požadavku, takže dostupnost Keycloaku ovlivňuje dostupnost API. Pro tuto kontrolu se používá předložený bearer token; další klient ani secret se nekonfiguruje.

### Více důvěryhodných realmů

Bez profilů platí stejné client ID a audience pro všechny povolené issuery. Pokud další realm používá jiné hodnoty, doplňte profil:

```properties
keycloak.trustedIssuers=https://sso.example.org/realms/proarc,https://sso.other.org/realms/library
keycloak.issuerProfiles=library
keycloak.issuerProfiles.library.issuer=https://sso.other.org/realms/library
keycloak.issuerProfiles.library.clientId=library-proarc
keycloak.issuerProfiles.library.audience=library-proarc
```

Tento blok doplňuje minimální konfiguraci výše a nahrazuje její `keycloak.trustedIssuers`. Webovému klientovi `/auth/config` zveřejňuje pouze hlavní issuer a client ID; přidání důvěryhodného realmu samo o sobě nevytvoří volbu realmu v přihlašovacím formuláři.

## Místní účty a oprávnění

Uživatel musí mít účet také v ProArcu. Keycloak ověřuje identitu a realm roli `proarc`; organizace, aplikační role `SuperAdmin`, `Admin`, `User`, skupiny a další oprávnění zůstávají v místním profilu. Podrobnosti jsou ve [Správě uživatelů](Správa-uživatelů).

Před přepnutím připravte alespoň účet správce se stejným e-mailem, jaký bude v access tokenu Keycloaku. Při prvním přístupu API vyhledá právě jeden místní účet se shodným e-mailem po oříznutí mezer a převodu na malá písmena. Dosud nepropojený účet naváže na dvojici `(iss, sub)`. Další přístupy používají tuto dvojici; změna e-mailu neprovede nové propojení. Nový místní účet se při přihlášení automaticky nezakládá.

Chybějící e-mail při prvním propojení, duplicitní e-maily nebo účet již propojený s jinou identitou vedou k odmítnutí přístupu. Jeden místní účet se automaticky nespojí s identitami z více realmů. Aktuální implementace čte e-mail z ověřeného podepsaného access tokenu, ale nekontroluje claim `email_verified`; správnost a ověření e-mailu proto zajistěte v nastavení a správě identit Keycloaku.

V režimu Keycloak se novým místním účtům neukládá heslo a změna místního hesla neovlivní heslo v Keycloaku.

## Webový klient, API a odhlášení

Použijte verzi webového klienta s podporou Keycloaku. Veřejný endpoint `GET <api>/auth/config` vrací například:

```json
{"mode":"keycloak","issuer":"https://sso.example.org/realms/proarc","clientId":"proarc"}
```

Klient zajišťuje OIDC přihlášení, obnovu tokenu a odhlášení v Keycloaku. Pro volání API posílá access token v hlavičce `Authorization`. API nepřijímá jako náhradu ID token, refresh token, token v URL ani místní session cookie. V místním režimu `/auth/config` vrací `{"mode":"proarc"}` a bearer autentizace chráněného API je vypnutá.

V režimu Keycloak je `POST /proarclogin` vypnutý (`403 local_login_disabled`); `DELETE /proarclogin` vrací `405 use_keycloak_logout`. Odhlášení musí klient provést přes Keycloak. `GET /isLogged` s platným tokenem vrací `state`, místní `login` a `mode=keycloak`, nikoli údaje `remaining` a `maximum` místní session. `proarc.sessionTimeout` v tomto režimu neurčuje délku přihlášení; tu řídí platnost tokenu a session v Keycloaku. API při každém chráněném požadavku ověřuje také aktivitu session přes `userinfo`.

Nastavení `krameriusInstance.<id>.clientId`, `clientSecret`, `grantType`, `urlKeycloak` a `urlLogin` patří k serverové komunikaci s Krameriem, popsané v [konfiguraci instancí Krameria](Konfigurace#instance-krameria). Přihlášení uživatelů ProArcu se nastavuje samostatnými `keycloak.*` properties výše.

## Ověření a řešení potíží

1. Po restartu ověřte, že `/auth/config` vrací správný režim, issuer a client ID.
2. Přihlaste uživatele s realm rolí `proarc` a připraveným místním účtem. Ověřte, že access token obsahuje správné `iss`, `azp`, `aud`, `sub`, `typ=Bearer`, scope `openid`, platnou expiraci a `realm_access.roles` s rolí `proarc`.
3. Zavolejte `/isLogged` a chráněný REST endpoint s hlavičkou `Authorization: Bearer <access_token>`. Ověřte také odmítnutí stejného požadavku bez tokenu.
4. Odhlaste session v Keycloaku a ověřte odmítnutí následného chráněného požadavku s původním tokenem.

Pro ruční ověření lze použít také `<api>/swagger/`. V režimu Keycloak vložte v dialogu `Authorize` samotný access token bez prefixu `Bearer`; obnovu tokenu Swagger nezajišťuje.

| HTTP a `error` | Co ověřit |
| --- | --- |
| `401 invalid_token` | Hlavičku bearer, přesnou shodu issueru s whitelistem, `azp`, `aud`, RS256 podpis, platnost tokenu, scope `openid` bez `offline_access` a aktivní session v Keycloaku. |
| `403 missing_realm_role` | Roli `proarc` v `realm_access.roles` access tokenu. |
| `403 account_not_linked` | Existenci místního účtu, jednoznačný e-mail pro první propojení a dosavadní vazbu `(iss, sub)`. |
| `503 identity_provider_unavailable` | Dostupnost endpointů `certs` a `userinfo`, DNS, TLS a timeout. |
| `503 account_lookup_unavailable` | Dostupnost místní databáze a serverový log. |

Chybějící povinné properties, neplatná URL, profil mimo whitelist nebo timeout mimo povolený rozsah jsou chybou inicializace konfigurace. Opravte `proarc.cfg` a restartujte aplikaci.
