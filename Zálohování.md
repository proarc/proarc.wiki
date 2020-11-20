# Data k objektům
Data v ProArcu jsou ukládána v dvou různých adresářích. Všechny soubory, které se do proarcu nahrávají (tif, jp2, alto, txt, wav, mp2, pdf,...) a foxml objekty jsou ukádány do $FEDORA_HOME/data.
V této složce jsou kromě nahraných souborů, také uloženy všechny indexy, podle kterých se hledá.
Pro zálohování je nutné yálohovat celou složku `$FEDORA_HOME/data`.

# Data o uživatelích, RDFlow a importech
Data ohledně uživatelů, importů a RDFlow jsou ukládány do postgresu do $POSTGRES_HOME. V této složce je složka data, ve které je vše uloženo.
K zálohování dat o uživatelích, importech nebo RDFlow je nutné zálohovat `$POSTGRES_HOME/data`.

