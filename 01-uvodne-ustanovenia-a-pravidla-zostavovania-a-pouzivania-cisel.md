# Kapitola komentára 01 — Úvodné ustanovenia a pravidlá zostavovania a používania čísel (§ 1 – § 15)

### § 1 — Úvodné ustanovenia

**Znenie predpisu:**

> (1) Touto vyhláškou sa ustanovuje národný číslovací plán pre verejné elektronické komunikačné siete a verejne dostupné elektronické komunikačné služby.
>
> (2) Národným číslovacím plánom sa ustanovujú pravidlá zostavovania a používania čísel, pravidlá tvorby adries a mien a všeobecné podmienky na ich prideľovanie v rozsahu potrebnom na zabezpečenie poskytovania verejne dostupných elektronických komunikačných služieb.

Úvodné ustanovenie vymedzuje predmet úpravy vyhlášky a súčasne ukazuje, ako úrad naplnil splnomocnenie, na základe ktorého predpis vydal. Úrad pre reguláciu elektronických komunikácií a poštových služieb vydal vyhlášku podľa § 54 ods. 14 zákona č. 452/2021 Z. z. o elektronických komunikáciách, ktorý ustanovuje, že národný číslovací plán ustanoví všeobecne záväzný právny predpis vydaný úradom. Národný číslovací plán teda nemá formu interného dokumentu ani individuálneho rozhodnutia, ale formu vyhlášky publikovanej v Zbierke zákonov, a je preto záväzný pre všetky podniky, ktoré prevádzkujú verejné siete alebo poskytujú verejne dostupné elektronické komunikačné služby.

Odsek 1 vymedzuje osobný a vecný dosah plánu: vzťahuje sa na verejné elektronické komunikačné siete a verejne dostupné elektronické komunikačné služby. Neverejné siete (§ 2 písm. ad)) zostávajú mimo jeho priameho dosahu, pokiaľ vyhláška výslovne neustanovuje inak – napríklad pri kódoch neverejných mobilných sietí v § 22 ods. 2 písm. b) alebo pri pripojených privátnych sieťach v definícii adresy (§ 2 písm. a)).

Odsek 2 vymenúva tri obsahové zložky plánu: (i) pravidlá zostavovania a používania čísel, ktoré vyhláška rozvádza v § 3 až § 15 (formát medzinárodného, národného a účastníckeho čísla, služby so špeciálnym očíslovaním, dátové siete, signalizačné body, identita IMSI, karty a sieťové smerovacie čísla), (ii) pravidlá tvorby adries a mien, kam patria najmä § 9 a § 10 o použití URI a URN, a (iii) všeobecné podmienky prideľovania, ktoré obsahujú § 16 až § 24. Slovné spojenie „v rozsahu potrebnom na zabezpečenie poskytovania verejne dostupných elektronických komunikačných služieb“ zdôrazňuje obslužný charakter plánu: číslovanie nie je samoúčelné, ale je technickým predpokladom smerovania, prepojenia a tarifikácie volaní a správ. Pri výklade nejasných pravidiel vyhlášky treba preto uprednostniť taký výklad, ktorý zachováva jednoznačnosť a interoperabilitu číslovania medzi sieťami rôznych podnikov.

### § 2 — Vymedzenie základných pojmov

**Znenie predpisu:**

> Na účely tejto vyhlášky sa rozumie
>
> a) adresou reťazec alebo kombinácia dekadických číslic, symbolov a doplňujúcich informácií, ktoré identifikujú špecifický koncový bod vo verejnej sieti alebo v pripojenej privátnej sieti,
>
> b) bránovým signalizačným bodom signalizačný bod realizujúci prechod medzi signalizačnými sieťami,
>
> c) číslom reťazec dekadických číslic, ktoré jednoznačne identifikujú koncový bod verejnej siete; číslo obsahuje informácie potrebné na smerovanie volaní k tomuto koncovému bodu,
>
> d) číslom E.164 číslo, ktorého formát a štruktúra spĺňajú požiadavky vymedzené odporúčaním ITU-T E.164)[1] a ktoré je súčasťou číslovacieho plánu E.164,
>
> e) číslom X.121 číslo, ktorého formát a štruktúra spĺňajú požiadavky vymedzené odporúčaním ITU-T X.121[2] a ktoré je súčasťou číslovacieho plánu X.121.
>
> f) číslovacím plánom špecifikácia formátu a štruktúry čísel používaných v tomto pláne; typicky pozostáva z dekadických číslic rozdelených do skupín na identifikáciu špecifických prvkov používaných na identifikáciu, smerovanie a tarifikáciu, nezahŕňa prefixy a iné doplňujúce informácie požadované na úplnú voľbu,
>
> g) dátovým kódom krajiny (DCC) číslo pozostávajúce z troch číslic, ktoré jedinečne identifikuje krajinu v číslovacom pláne X.121 pre verejné dátové siete,
>
> h) extrateritoriálnym používaním čísel E.164 používanie čísel E.164 jednej krajiny na území inej krajiny na permanentnej báze,
>
> i) formátom čísla pravidlá určujúce spôsob vytvárania čísel v číslovacom pláne,
>
> j) harmonizovaným európskym číslom[3] jednotné číslo záväzné na základe rozhodnutia Európskej komisie alebo Konferencie európskych poštových a telekomunikačných správ pre krajiny uvedené v rozhodnutí,
>
> k) identifikačným kódom podniku voliteľné kódové pole v číslovacom pláne E.164, ktoré identifikuje vybraný podnik pre službu výber podniku individuálnou voľbou a predvoľbou,
>
> l) identifikačným kódom siete voliteľné kódové pole v číslovacom pláne E.164, ktoré identifikuje cieľovú sieť obsluhujúcu volaného účastníka, tvorené kombináciou dvoch dekadických číslic, ktorá neobsahuje žiadne rozlišovacie číslo,
>
> m) internetovým protokolom (IP)[4] komunikačný protokol sieťovej vrstvy poskytujúci sieťovú službu bez spojovej orientácie a zodpovedný za prenos dátových jednotiek – datagramov, od zdroja k cieľu na základe sieťových adries obsiahnutých v hlavičkách datagramov,
>
> n) jednotným identifikátorom zdroja (URI)[5] kompaktný reťazec znakov používaný na identifikáciu alebo pomenovanie zdroja, ktorý identifikuje logický – abstraktný alebo fyzický zdroj zvyčajne, ale nie vždy, pripojený k internetu,
>
> o) jednotným názvom zdroja (URN)[6] pre mená služieb kompaktný reťazec znakov identifikujúci službu alebo špecifický zdroj vytvorený pre službu,
>
> p) kódom krajiny (CC) číslo pozostávajúce z jednej číslice až troch číslic, ktoré jedinečne identifikuje krajinu alebo viac krajín v integrovanom číslovacom pláne E.164 alebo špecifickú geografickú oblasť,
>
> q) kódom medzinárodného signalizačného bodu binárne číslo označujúce signalizačný bod v rámci medzinárodnej signalizačnej siete; pozostáva z kódu signalizačnej oblasti alebo siete a kódu identifikácie signalizačného bodu,
>
> r) kódom signalizačného bodu binárne číslo označujúce signalizačný bod v rámci signalizačnej siete; môže byť v závislosti od jeho umiestnenia v smerovacej hlavičke správy použitý ako kód zdrojového signalizačného bodu alebo kód cieľového signalizačného bodu,
>
> s) kódom signalizačnej oblasti alebo siete binárne číslo označujúce svetovú geografickú zónu a geografickú oblasť alebo sieť v tejto špecifickej zóne,
>
> t) komunikáciou stroj-stroj (M2M) forma dátovej komunikácie medzi dvoma alebo viacerými entitami s automatizovanou výmenou informácií medzi zlučiteľnými entitami bez interakcie alebo manuálneho zásahu človeka do procesu komunikácie,
>
> u) medzinárodnou signalizačnou sieťou SS7 signalizačná sieť, ktorá slúži na prepojenie národných signalizačných sietí,
>
> v) medzinárodným číslom číslo, ktoré sa volí za medzinárodným rozlišovacím číslom; skladá sa z kódu krajiny a národného čísla volaného účastníka,
>
> w) medzinárodným rozlišovacím číslom číslo, ktoré sa volí pred medzinárodným číslom pri volaní účastníka v inej krajine; medzinárodné rozlišovacie číslo používané v Slovenskej republike je 00,
>
> x) MMS[7] služba multimediálnych správ založená na dátovom prenose a umožňujúca zasielanie textu, fotografií, zvukových nahrávok a krátkych videonahrávok jednotlivo alebo v ľubovoľnej kombinácii prostredníctvom multimediálnych správ medzi užívateľmi bez požiadavky na ich prenos v reálnom čase,
>
> y) mobilným kódom krajiny (MCC) číslo pozostávajúce z troch číslic, ktoré jedinečne identifikuje domovskú krajinu mobilného účastníka (subskripcie),
>
> z) národnou signalizačnou sieťou SS7 signalizačná sieť na území jedného štátu, tvorená signalizačnými sieťami všetkých podnikov a prechodovými signalizačnými sieťami,
>
> aa) národným číslom číslo, ktoré sa volí za národným rozlišovacím číslom; skladá sa z národného cieľového kódu a účastníckeho čísla,
>
> ab) národným rozlišovacím číslom číslo, ktoré sa volí pred národným číslom pri volaní účastníka v rámci národnej siete, ale v inej číslovacej oblasti; používa sa aj pri volaní do inej siete alebo na iné služby s prideleným národným cieľovým kódom; národné rozlišovacie číslo používané v Slovenskej republike je 0,
>
> ac) národným cieľovým kódom číslo pozostávajúce z jednej číslice alebo viacerých číslic, ktoré identifikuje v rámci národnej siete samostatnú geograficky určenú číslovaciu oblasť, obvod alebo funkčne určenú číslovaciu oblasť, sieť alebo službu,
>
> ad) neverejnou sieťou sieť, ktorá nie je určená na poskytovanie verejne dostupných elektronických komunikačných služieb,
>
> ae) otvoreným číslovacím plánom hierarchická štruktúra číslovania, v ktorej sú účastníci rozdelení do číslovacích oblastí identifikovaných národným cieľovým kódom; pri volaniach medzi účastníkmi vlastnej číslovacej oblasti stačí voliť účastnícke číslo, pri volaniach medzi účastníkmi z rôznych číslovacích oblastí je potrebné voliť národné rozlišovacie číslo, národný cieľový kód a účastnícke číslo,
>
> af) personálnou komunikačnou službou služba umožňujúca dosiahnuť účastníka služby prostredníctvom priradeného čísla, pričom volanie môže byť smerované na rozličné ciele podľa zadania účastníka služby,
>
> ag) prechodovou signalizačnou sieťou SS7 časť národnej signalizačnej siete oddeľujúca signalizačné siete jednotlivých podnikov, tvorená bránovými signalizačnými bodmi a prepájajúcimi signalizačnými spojmi; táto časť národnej signalizačnej siete sa vyznačuje používaním odlišnej hodnoty sieťového indikátora od hodnoty používanej v rámci signalizačných sietí jednotlivých podnikov a používaním vlastného číslovacieho plánu signalizačných bodov,
>
> ah) primárnou oblasťou celistvé územie v rámci Slovenskej republiky, ktoré je definované národným cieľovým kódom,
>
> ai) rozlišovacím číslom číslo pozostávajúce z jednej číslice alebo viacerých číslic, ktoré umožňuje rozlíšiť rôzne typy formátov čísel, sietí alebo služieb,
>
> aj) sieťovým smerovacím číslom číslo, ktoré je odvodené a používané sieťou na smerovanie volaní k prenesenému číslu,
>
> ak) sieťovým indikátorom (NI)[8] informácia prenášaná v oktete služobnej informácie, ktorá je používaná na rozlíšenie správ prináležiacich jednotlivým signalizačným sieťam medzinárodnej, národnej a prechodovej,
>
> al) signalizačnou sieťou SS7 sieť umožňujúca prenos signalizácie v spoločnom signalizačnom kanále pri použití protokolu SS7, vytvorená zo signalizačných bodov a prepájajúcich signalizačných spojov,
>
> am) signalizačnou správou súbor signalizačných informácií prislúchajúcich k volaniu, riadiacej akcii, ktorý tvorí nedeliteľný celok,
>
> an) signalizačným bodom fyzický bod alebo uzol signalizačnej siete, ktorý vysiela a prijíma signalizačné správy alebo prenáša signalizačné správy z jedného signalizačného spoja na iný signalizačný spoj alebo oboje; uzol signalizačnej siete môže byť v špecifických prípadoch rozdelený z hľadiska funkcie SS7 do logicky oddelených jednotiek, pre jeden uzol môže byť definovaný viac než jeden signalizačný bod,
>
> ao) signalizačným spojom prenosový prostriedok skladajúci sa zo signalizačného dátového spoja a jeho riadiacich funkcií, ktorý sa používa na zabezpečený prenos signalizačných správ,
>
> ap) signalizačným systémom č. 7 (SS7)[8] normalizovaný signalizačný systém tvorený súborom protokolov pre sieťovú signalizáciu, používaný v pevných aj mobilných elektronických komunikačných sieťach, prenášaný v spoločnom signalizačnom kanále,
>
> aq) signalizačným tranzitným bodom signalizačný bod s funkciou prenosu signalizačných správ z jedného signalizačného spoja na iný signalizačný spoj, uvažovaný výhradne z hľadiska tohto prenosu,
>
> ar) službou priamy marketing akákoľvek forma prezentácie tovarov a služieb v písomnej forme alebo ústnej forme, zaslaná alebo prezentovaná prostredníctvom verejne dostupnej elektronickej komunikačnej služby priamo jednému koncovému užívateľovi alebo viacerým koncovým užívateľom,
>
> as) službou prevoľba služba, ktorá umožňuje volajúcemu účastníkovi volať cez verejnú elektronickú komunikačnú sieť priamo účastníka pripojeného do pobočkovej ústredne alebo iného privátneho systému použitím číslovacieho plánu verejnej siete bez sprostredkovania spojovateľkou,
>
> at) službou s pridanou hodnotou služba, ktorá vyžaduje spracovanie prevádzkových alebo lokalizačných údajov iných ako prevádzkových nad rámec toho, čo je potrebné na prenos správy alebo fakturáciu tejto služby; poskytovateľ služby s pridanou hodnotou pridáva hodnotu k informácii pre zákazníka najmä zlepšením formy alebo obsahu informácie alebo poskytnutím jej uloženia a vyhľadania,
>
> au) službou s rozdelením poplatkov služba s pridanou hodnotou, pri ktorej poplatky za volanie sú účtované volajúcemu účastníkovi i volanému účastníkovi v určenom pomere,
>
> av) službou so špeciálnym očíslovaním služba dostupná voľbou trojmiestneho až šesťmiestneho čísla typu 1xx(xxx),
>
> aw) službou so zvýšenou tarifou služba ponúkaná alebo poskytovaná koncovému užívateľovi prostredníctvom hlasovej komunikačnej služby, textovej (SMS) alebo multimediálnej správy (MMS), webovej stránky alebo aplikácie za zvýšenú tarifu,
>
> ax) službou tretej strany služba poskytovaná koncovému užívateľovi treťou stranou, ktorú podnik poskytujúci službu prístupu k internetu alebo verejne dostupné interpersonálne komunikačné služby založené na číslach môže vyúčtovať v prospech tretej strany prostredníctvom faktúry za služby podniku,
>
> ay) službou volanie na účet volaného služba s pridanou hodnotou, pri ktorej poplatky za volanie sú účtované volanému účastníkovi; pre volajúceho účastníka je volanie bezplatné,
>
> az) službou výber podniku individuálnou voľbou služba, ktorej prostredníctvom si môže volajúci účastník individuálnou voľbou vybrať podnik na prenos volania za prístupovou sieťou,
>
> ba) službou výber podniku predvoľbou služba, ktorej prostredníctvom má volajúci účastník predvolený podnik na prenos volania za prístupovou sieťou a účastníkov výber je uložený v pamäti miestnej ústredne alebo iného prípojného systému,
>
> bb) SMS[9] služba krátkych správ umožňujúca zasielanie krátkych textových informácií prostredníctvom krátkych správ medzi užívateľmi bez požiadavky na ich prenos v reálnom čase,
>
> bc) subskribciou identifikátor, ktorý jednoznačne identifikuje individuálneho účastníka v rámci domácej mobilnej elektronickej komunikačnej siete,
>
> bd) účastníckym číslom číslo, ktoré identifikuje účastníka pri volaniach v rámci vlastnej číslovacej oblasti,
>
> be) verejnou sieťou verejná elektronická komunikačná sieť,
>
> bf) viacnásobným účastníckym číslom služba poskytujúca možnosť prideliť viac čísel jednému verejnému alebo neverejnému prístupu používaných na identifikáciu koncových zariadení pripojených na tento prístup,
>
> bg) volacím plánom reťazec alebo kombinácia dekadických číslic, symbolov a doplňujúcich informácií, ktoré definujú metódu používania číslovacieho plánu; volací plán zahŕňa prefixy a iné doplňujúce informácie požadované na úplnú voľbu.

*Poznámka pod čiarou:* [1] ITU-T Recommendation E.164: The international public telecommunication numbering plan.

*Poznámka pod čiarou:* [2] ITU-T Recommendation X.121: International numbering plan for public data networks.

*Poznámka pod čiarou:* [3] Rozhodnutie Komisie 2007/116/ES z 15. februára 2007 o rezervovaní národného číselného rozsahu začínajúceho sa 116 pre harmonizované čísla pre harmonizované služby sociálneho významu (Ú. v. EÚ L49, 17. 2. 2007) v platnom znení.

*Poznámka pod čiarou:* [4] IETF RFC 791: Internet Protocol, IETF RFC 8200: Internet Protocol, Version 6 (IPv6) Specification.

*Poznámka pod čiarou:* [5] IETF RFC 3986: Uniform Resource Identifier (URI): Generic Syntax.

*Poznámka pod čiarou:* [6] IETF RFC 5031: A Uniform Resource Name (URN) for Emergency and Other Well-Known Services.

*Poznámka pod čiarou:* [7] ETSI TS 122 140 (3GPP TS 22.140): Multimedia Messaging Service (MMS); Stage 1.

*Poznámka pod čiarou:* [8] ITU-T Recommendation Q.700: Introduction to CCITT Signalling System No. 7.

*Poznámka pod čiarou:* [9] ETSI TS 123 040 (3GPP TS 23.040): Technical realization of the Short Message Service (SMS).

Ustanovenie obsahuje rozsiahly slovník pojmov (písmená a) až bg)), ktorý tvorí kľúč k celej vyhláške. Väčšina pojmov má technický pôvod a je prevzatá z medzinárodných štandardov, na ktoré odkazujú poznámky pod čiarou – odporúčania ITU-T E.164 a X.121, normy ETSI pre SMS a MMS, dokumenty IETF RFC pre internetový protokol, URI a URN, či odporúčanie ITU-T Q.700 o signalizačnom systéme č. 7. Definície platia „na účely tejto vyhlášky“; nemenia význam pojmov definovaných v zákone, na ktoré vyhláška samostatne odkazuje (napríklad § 2 ods. 20 a ods. 23 zákona v § 4).

Pojmy možno rozdeliť do niekoľkých skupín. Prvú skupinu tvoria **základné stavebné prvky čísla**: číslo (písm. c)), číslo E.164 a X.121 (písm. d) a e)), číslovací plán (písm. f)), formát čísla (písm. i)), kód krajiny (písm. p)), medzinárodné a národné číslo (písm. v) a aa)), národný cieľový kód (písm. ac)), účastnícke číslo (písm. bd)) a rozlišovacie čísla – medzinárodné 00 (písm. w)), národné 0 (písm. ab)) a všeobecný pojem rozlišovacieho čísla (písm. ai)). Z týchto definícií vyplýva hierarchia, ktorú vyhláška ďalej rozvádza v § 5 až § 7: medzinárodné číslo = kód krajiny + národné číslo; národné číslo = národný cieľový kód + účastnícke číslo. Rozlišovacie čísla nie sú súčasťou čísla, ale volacieho plánu (písm. bg)), ktorý na rozdiel od číslovacieho plánu zahŕňa aj prefixy a doplňujúce informácie potrebné na úplnú voľbu. Rozlíšenie číslovacieho a volacieho plánu je dôležité: vyhláška určuje štruktúru čísel, a len v obmedzenom rozsahu aj to, aké číslice volajúci volí.

Druhú skupinu tvoria **pojmy z oblasti signalizácie SS7** (písm. b), q) až s), u), z), ag), ak) až ao), ap), aq)), ktoré sú podkladom pre § 12, § 20 a § 21. Kľúčové je rozlíšenie medzinárodnej, národnej a prechodovej signalizačnej siete a funkcia sieťového indikátora (NI), ktorý rozlišuje, ku ktorej sieti signalizačná správa patrí. Tretiu skupinu tvoria **identifikátory mobilných sietí a dátových sietí** – mobilný kód krajiny (písm. y)), subskripcia (písm. bc)), dátový kód krajiny (písm. g)) – využívané v § 11, § 13, § 19 a § 22. Štvrtú skupinu predstavujú **pojmy internetového sveta** – internetový protokol, URI a URN (písm. m) až o)) – na ktoré nadväzujú § 9 a § 10.

Piatu skupinu tvoria **druhy služieb**, ktorým plán vyhradzuje osobitné množiny čísel: služba s pridanou hodnotou (písm. at)), služba s rozdelením poplatkov (písm. au)), služba volanie na účet volaného (písm. ay)), služba so zvýšenou tarifou (písm. aw)), služba priamy marketing (písm. ar)), služba tretej strany (písm. ax)), personálna komunikačná služba (písm. af)), služba so špeciálnym očíslovaním (písm. av)) a služby výberu podniku individuálnou voľbou a predvoľbou (písm. az) a ba)). Tieto definície majú priamy význam pre prideľovanie podľa § 17 a § 18: napríklad volanie na číslo z množiny (0)800 je pre volajúceho bezodplatné práve preto, že ide o službu volanie na účet volaného. Definícia služby so zvýšenou tarifou je formulovaná technologicky neutrálne – zahŕňa hlasové volanie, SMS, MMS, webovú stránku aj aplikáciu.

Pri výklade treba upozorniť na niekoľko formálnych nepresností textu: v písmene d) je za označením odporúčania nadbytočná zátvorka, písmeno e) končí bodkou namiesto čiarky a v písmene bc) sa používa pravopisný tvar „subskribciou“, hoci inde vyhláška hovorí o „subskripcii“. Ide o redakčné chyby, ktoré nemajú vplyv na obsah definícií. Vecne významnejšie je, že definícia čísla (písm. c)) vyžaduje jednoznačnú identifikáciu koncového bodu verejnej siete, kým adresa (písm. a)) môže identifikovať aj koncový bod v pripojenej privátnej sieti; to zodpovedá rozdielnemu účelu oboch pojmov.

Príklad: Podnik ponúka zákazníkom aplikáciu, v ktorej možno za zvýšenú cenu zakúpiť doplnkový obsah a cena sa účtuje cez faktúru za mobilné služby. Z hľadiska vyhlášky môže ísť o službu so zvýšenou tarifou (písm. aw)) aj o službu tretej strany (písm. ax)); zaradenie sa prejaví pri voľbe množiny čísel podľa § 18 ods. 16 alebo pri použití krátkych čísel podľa § 8 ods. 12.

#### Pravidlá zostavovania a používania čísel

### § 3

**Znenie predpisu:**

> Čísla špecifikované národným číslovacím plánom sa používajú vo verejných sieťach Slovenskej republiky.

Ustanovenie § 3 otvára skupinu pravidiel zostavovania a používania čísel a vyjadruje územnú a sieťovú pôsobnosť národného číslovacieho plánu: čísla, ktoré plán špecifikuje, sa používajú vo verejných sieťach Slovenskej republiky. Pojem verejnej siete vymedzuje § 2 písm. be) ako verejnú elektronickú komunikačnú sieť.

Ustanovenie má predovšetkým systematický význam. Potvrdzuje, že národný číslovací plán je jednotný pre všetky verejné siete bez ohľadu na technológiu (pevné, mobilné, IP siete) a že podnik nemôže vo verejnej sieti zavádzať vlastné číslovanie, ktoré by bolo s plánom v rozpore. Výnimky, keď sa vo verejnej sieti používajú čísla mimo plánu, musí ustanoviť vyhláška sama – typicky krátke čísla pre SMS a MMS v rámci siete podniku podľa § 8 ods. 12, ktoré „nie sú súčasťou číslovacieho plánu“, alebo samostatná správa číslovania signalizačných bodov vo vlastnej signalizačnej sieti podniku podľa § 12 ods. 9.

Opačne, ustanovenie neznamená, že čísla národného plánu nemožno vôbec používať mimo územia Slovenskej republiky. Vyhláška sama pozná čísla na komunikáciu stroj-stroj (M2M) určené na použitie na celom území Európskej únie (§ 17 ods. 8) a v slovníku definuje extrateritoriálne používanie čísel E.164 (§ 2 písm. h)). Paragraf 3 tak treba čítať ako základné pravidlo, že čísla plánu patria do slovenských verejných sietí, nie ako zákaz ich používania v cezhraničnom kontexte, ak ho umožňujú osobitné pravidlá.

### § 4

**Znenie predpisu:**

> Vo verejnej elektronickej komunikačnej sieti pre interpersonálne komunikačné služby založené na číslach E.164 podľa § 2 ods. 20 zákona sa používa otvorený číslovací plán, ak ide o hlasovú komunikačnú službu podľa § 2 ods. 23 zákona, SMS[9] a MMS[7].

*Poznámka pod čiarou:* [9] ETSI TS 123 040 (3GPP TS 23.040): Technical realization of the Short Message Service (SMS).

*Poznámka pod čiarou:* [7] ETSI TS 122 140 (3GPP TS 22.140): Multimedia Messaging Service (MMS); Stage 1.

Paragraf 4 určuje, aký typ číslovacieho plánu sa používa vo verejnej sieti pre interpersonálne komunikačné služby založené na číslach E.164: ide o **otvorený číslovací plán**. Pojem interpersonálnej komunikačnej služby založenej na číslach vyhláška nedefinuje sama, ale odkazuje na § 2 ods. 20 zákona; obdobne pri hlasovej komunikačnej službe odkazuje na § 2 ods. 23 zákona. Otvorený plán sa uplatní pri hlasovej komunikačnej službe, pri SMS a pri MMS (pojmy podľa § 2 písm. bb) a x)).

Obsah otvoreného číslovacieho plánu vymedzuje § 2 písm. ae): účastníci sú rozdelení do číslovacích oblastí identifikovaných národným cieľovým kódom; pri volaní v rámci vlastnej oblasti stačí voliť účastnícke číslo, kým pri volaní do inej oblasti treba voliť národné rozlišovacie číslo 0, národný cieľový kód a účastnícke číslo. Tento princíp sa konkrétne premieta do § 6 ods. 1 a § 7 ods. 1 a 6. Súčasne však vyhláška otvorený plán viacnásobne modifikuje – napríklad národné číslo má vo verejnej sieti pevnú dĺžku deväť číslic (§ 6 ods. 4) a pri volaní medzi verejnými sieťami sa číslo vždy posiela v národnom alebo medzinárodnom formáte (§ 6 ods. 8, § 7 ods. 4). Otvorený plán sa tak prejavuje najmä na strane voľby koncovým užívateľom, nie v prepojení sietí.

Dôsledkom otvoreného plánu je aj pravidlo § 17 ods. 5, podľa ktorého množinu čísel začínajúcu sa číslicou 0 nemožno v otvorenom číslovacom pláne použiť – číslica 0 je vyhradená ako národné rozlišovacie číslo. Ustanovenie § 4 sa nevzťahuje na iné identifikátory, ktoré vyhláška upravuje (čísla X.121, kódy signalizačných bodov, IMSI), pretože tie majú vlastnú, uzavretú štruktúru.

### § 5 — Medzinárodné číslo

**Znenie predpisu:**

> (1) Pri volaniach z národnej siete do medzinárodnej siete sa prijímajú volené číslice v poradí medzinárodný rozlišovací znak 00 a následne medzinárodné číslo. Pri volaniach z verejnej mobilnej elektronickej komunikačnej siete sa akceptuje medzinárodný rozlišovací znak + namiesto medzinárodného rozlišovacieho čísla 00 a následne medzinárodné číslo.
>
> (2) Štruktúra medzinárodného čísla E.164 pre očíslovanie účastníkov vo verejnej elektronickej komunikačnej sieti v Slovenskej republike je uvedená v prílohe č. 1.
>
> (3) Kód krajiny pridelený Slovenskej republike podľa osobitného predpisu[10] je 421.
>
> (4) Dĺžka medzinárodných čísel pre očíslovanie účastníkov vo verejnej elektronickej komunikačnej sieti v Slovenskej republike je 12 číslic. Dĺžka medzinárodných čísel určených výlučne na komunikáciu stroj-stroj (M2M) podľa osobitného predpisu[11] je 15 číslic.
>
> (5) Pri službe výber podniku individuálnou voľbou a predvoľbou vo svojej verejnej sieti zabezpečí analýzu medzinárodného čísla podľa osobitného predpisu.[12]

*Poznámka pod čiarou:* [10] ITU-T Recommendation E.164.1: Criteria and procedures for the reservation, assignment and reclamation of E.164 country codes and associated identification codes (ICs).

*Poznámka pod čiarou:* [11] ECC Recommendation (11)03: Numbering and addressing for machine-to-machine (M2M) communications.

*Poznámka pod čiarou:* [12] ITU-T Recommendation E.164 Supplement 1: Alternatives for carrier selection and network identification.

Paragraf 5 upravuje medzinárodné číslo, teda formát, v ktorom je účastník slovenskej verejnej siete dosiahnuteľný zo zahraničia a v ktorom sa volia čísla iných krajín.

Odsek 1 určuje poradie volených číslic pri volaní z národnej siete do zahraničia: medzinárodný rozlišovací znak 00 a medzinárodné číslo. V mobilnej sieti sa akceptuje namiesto 00 aj znak „+“. Text tu používa pojem „medzinárodný rozlišovací znak 00“, hoci § 2 písm. w) definuje „medzinárodné rozlišovacie číslo“ 00; ide o terminologickú nedôslednosť bez vecného dopadu. Rovnako znak „+“ je povinný v užívateľskej časti URI podľa § 9 ods. 1.

Odsek 2 odkazuje na prílohu č. 1, ktorá zobrazuje štruktúru medzinárodného čísla E.164 pre slovenské verejné siete. Odsek 3 uvádza kód krajiny 421 pridelený Slovenskej republike podľa medzinárodných pravidiel (odporúčanie ITU-T E.164.1 v poznámke pod čiarou). Kód krajiny je teda daný zvonka a vyhláška ho len deklaruje.

Odsek 4 ustanovuje dĺžku medzinárodného čísla: 12 číslic pre očíslovanie účastníkov a 15 číslic pre čísla určené výlučne na komunikáciu stroj-stroj (M2M), s odkazom na odporúčanie ECC (11)03. Tieto hodnoty sú v súlade s § 6 ods. 4 a 7: trojmiestny kód krajiny 421 a deväťmiestne národné číslo dávajú 12 číslic, trojmiestny kód krajiny a dvanásťmiestne národné číslo M2M dávajú 15 číslic, čo je zároveň maximálna dĺžka čísla E.164.

Odsek 5 sa týka služby výber podniku individuálnou voľbou a predvoľbou (§ 2 písm. az) a ba)): vo vlastnej verejnej sieti sa zabezpečí analýza medzinárodného čísla podľa doplnku 1 k odporúčaniu ITU-T E.164. Veta nemá výslovne uvedený podmet; z kontextu a z § 18 ods. 1 vyplýva, že povinnosť smeruje na podnik, ktorý v sieti umožňuje výber podniku. Analýza čísla je potrebná na to, aby sieť správne rozpoznala volanie, ktoré má odovzdať vybranému podniku.

Príklad: Účastník slovenskej pevnej siete v Bratislave má účastnícke číslo 8-miestne. Zo zahraničia je dosiahnuteľný voľbou 00 421 2 a ôsmich číslic, teda 12-miestnym medzinárodným číslom za medzinárodným rozlišovacím číslom.

### § 6 — Národné číslo

**Znenie predpisu:**

> (1) Pri volaniach medzi jednotlivými číslovacími oblasťami, medzi verejnými pevnými a mobilnými elektronickými komunikačnými sieťami, v rámci rovnakej číslovacej oblasti verejnej mobilnej elektronickej komunikačnej siete a medzi verejnými mobilnými elektronickými komunikačnými sieťami sa prijímajú volené číslice v poradí národné rozlišovacie číslo 0 a následne národné číslo.
>
> (2) Národné číslo sa skladá z národného cieľového kódu a účastníckeho čísla.
>
> (3) Národný cieľový kód sa skladá z jednej číslice až štyroch číslic, národné rozlišovacie číslo 0 nie je jeho súčasťou. Každý národný cieľový kód identifikuje samostatnú geograficky určenú číslovaciu oblasť alebo funkčne určenú číslovaciu oblasť, sieť alebo službu.
>
> (4) Národné číslo vo verejnej sieti má pevný počet deväť číslic, a to vrátane služby prevoľba alebo viacnásobného účastníckeho čísla. Výnimkou z počtu číslic národného čísla podľa prvej vety sú čísla určené výlučne na komunikáciu stroj-stroj (M2M) podľa odseku 7 a skrátené čísla na prístup k službám so špeciálnym očíslovaním s celoštátnou dostupnosťou v množinách čísel začínajúcich sa číslicou 1 podľa § 8.
>
> (5) Národné číslo vo verejnej mobilnej elektronickej komunikačnej sieti sa skladá z trojmiestneho národného cieľového kódu a šesťmiestneho účastníckeho čísla alebo štvormiestneho národného cieľového kódu a päťmiestneho účastníckeho čísla.
>
> (6) Národné číslo na prístup k službám s pridanou hodnotou s celoštátnou pôsobnosťou a službám priameho marketingu podľa § 116 ods. 2 zákona má pevný počet deväť číslic.
>
> (7) Národné číslo určené výlučne na komunikáciu stroj-stroj (M2M) má pevný počet 12 číslic.
>
> (8) Pri volaniach medzi verejnými sieťami podnik posiela číslo volaného účastníka v národnom formáte alebo medzinárodnom formáte.
>
> (9) Pri komunikácii z verejnej siete do inej verejnej siete podnik dodržiava pevný počet deväť číslic národného čísla s výnimkou čísel určených výlučne na komunikáciu stroj-stroj (M2M) a skrátených čísel na prístup do spolupracujúcich sietí v množinách čísel začínajúcich sa číslicou 1.
>
> (10) Zoznam národných cieľových kódov (NDC) geografických číslovacích oblastí verejnej pevnej elektronickej komunikačnej siete je uvedený v prílohe č. 2. Zoznam obcí patriacich do jednotlivých geografických číslovacích oblastí je zverejnený na webovom sídle úradu.
>
> (11) Priradenie množín číslovacieho plánu E.164 verejnej elektronickej komunikačnej siete je uvedené v prílohe č. 3.

Paragraf 6 je centrálnym ustanovením o národnom čísle. Odsek 1 určuje, kedy sa volí národné rozlišovacie číslo 0 nasledované národným číslom: pri volaní medzi číslovacími oblasťami, medzi pevnými a mobilnými sieťami, v rámci rovnakej číslovacej oblasti mobilnej siete a medzi mobilnými sieťami. V mobilných sieťach sa teda národné číslo volí vždy celé, čo potvrdzuje aj § 7 ods. 6.

Odseky 2 a 3 opakujú a spresňujú štruktúru národného čísla (národný cieľový kód + účastnícke číslo, § 2 písm. aa)). Národný cieľový kód má jednu až štyri číslice a národné rozlišovacie číslo 0 nie je jeho súčasťou. Každý kód identifikuje buď geograficky určenú, alebo funkčne určenú číslovaciu oblasť, sieť alebo službu; rozdelenie medzi geografické a funkčné kódy podľa prvej číslice upravuje § 17 ods. 2 až 5.

Odsek 4 zakotvuje kľúčové pravidlo **pevnej dĺžky národného čísla – deväť číslic**, a to aj pri službe prevoľba a viacnásobnom účastníckom čísle (§ 2 písm. as) a bf)). Výnimkami sú čísla M2M (12 číslic podľa odseku 7) a skrátené čísla služieb so špeciálnym očíslovaním začínajúce číslicou 1 (§ 8). Pevná dĺžka umožňuje sieťam jednoznačne rozpoznať koniec voľby a zjednodušuje smerovanie. Dôsledok je viditeľný v prílohe č. 2: Bratislava s jednomiestnym kódom 2 má osemmiestne účastnícke čísla, ostatné primárne oblasti s dvojmiestnym kódom majú sedemmiestne účastnícke čísla.

Odsek 5 pre mobilné siete pripúšťa dve kombinácie: trojmiestny kód a šesťmiestne účastnícke číslo, alebo štvormiestny kód a päťmiestne účastnícke číslo. Odsek 6 vyžaduje deväť číslic aj pri číslach na prístup k službám s pridanou hodnotou s celoštátnou pôsobnosťou a službám priameho marketingu podľa § 116 ods. 2 zákona; množiny týchto čísel určuje § 18 ods. 12 až 16.

Odseky 8 a 9 sú adresované podnikom pri prepojení sietí: číslo volaného účastníka sa posiela v národnom alebo medzinárodnom formáte a dodržiava sa pevná deväťmiestna dĺžka (s výnimkou M2M a skrátených čísel do spolupracujúcich sietí začínajúcich číslicou 1). To znamená, že odovzdávajúca sieť nesmie posielať len účastnícke číslo bez národného cieľového kódu, aj keby volajúci volil skrátene v rámci svojej oblasti (pozri tiež § 7 ods. 4).

Odseky 10 a 11 odkazujú na prílohy: príloha č. 2 obsahuje zoznam národných cieľových kódov geografických oblastí pevnej siete, pričom zoznam obcí patriacich do jednotlivých oblastí zverejňuje úrad na webovom sídle; príloha č. 3 obsahuje priradenie množín číslovacieho plánu E.164. Zverejnenie zoznamu obcí mimo vyhlášky je praktickým riešením, ale zoznam nemá povahu všeobecne záväzného predpisu; záväzné je rozdelenie na primárne oblasti podľa prílohy č. 2 a § 17 ods. 3.

### § 7 — Účastnícke číslo

**Znenie predpisu:**

> (1) Pri volaniach v rámci vlastnej geograficky určenej číslovacej oblasti sa prijíma číslo volaného účastníka bez národného rozlišovacieho čísla 0 a bez národného cieľového kódu; číslo volaného účastníka môže byť prijímané aj s národným rozlišovacím číslom 0 a s národným cieľovým kódom.
>
> (2) Pri využití služby výber podniku individuálnou voľbou pre jednotlivé volania sa prijímajú volené číslice v poradí kód výberu podniku a následne národné číslo volaného účastníka s národným rozlišovacím číslom 0 alebo medzinárodné číslo volaného účastníka s medzinárodným rozlišovacím číslom 00.
>
> (3) Na očíslovanie účastníkov v rámci geografickej číslovacej oblasti pevnej siete sa prideľujú čísla z množín začínajúcich číslicami 2 až 9.
>
> (4) Pri volaniach medzi verejnými pevnými sieťami sa posiela číslo volaného účastníka v národnom formáte alebo medzinárodnom formáte aj ak ide o volanie v rámci vlastnej číslovacej oblasti podľa prílohy č. 2.
>
> (5) Na očíslovanie účastníkov verejných mobilných elektronických komunikačných sietí sa prideľujú čísla z množín začínajúcich číslicami 0 až 9.
>
> (6) Pri volaniach v rámci mobilnej elektronickej komunikačnej siete a volaniach do mobilnej elektronickej komunikačnej siete sa prijímajú volené číslice v poradí národné rozlišovacie číslo 0, národný cieľový kód a číslo volaného účastníka.

Paragraf 7 upravuje účastnícke číslo a pravidlá jeho voľby. Odsek 1 vyjadruje podstatu otvoreného číslovacieho plánu (§ 4) v pevnej sieti: v rámci vlastnej geografickej oblasti sa prijíma číslo bez národného rozlišovacieho čísla 0 a bez národného cieľového kódu. Druhá časť vety však umožňuje voliť aj úplné národné číslo s 0 a kódom; sieť musí prijať oba spôsoby. Pre užívateľa to znamená, že voľba úplného čísla je vždy bezpečná.

Odsek 2 upravuje poradie číslic pri službe výber podniku individuálnou voľbou: najprv kód výberu podniku (štvormiestny kód 10XY podľa § 18 ods. 1 a § 8 ods. 2), potom národné číslo s 0 alebo medzinárodné číslo s 00. Pri tejto službe teda neplatí skrátená voľba podľa odseku 1 – vybraný podnik potrebuje úplné číslo na smerovanie. Text odseku 2 sa takmer doslovne opakuje v § 8 ods. 2 druhej vete.

Odsek 3 určuje, že účastnícke čísla v geografických oblastiach pevnej siete začínajú číslicami 2 až 9. Číslica 0 je národné rozlišovacie číslo a číslica 1 je vyhradená pre služby so špeciálnym očíslovaním (§ 8, § 17 ods. 5); keby účastnícke číslo mohlo začínať 0 alebo 1, nebolo by možné pri skrátenej voľbe rozlíšiť účastnícke číslo od iných typov volaní. To isté pravidlo opakuje § 17 ods. 6 pri prideľovaní.

Odsek 4 je adresovaný sieťam: pri volaniach medzi verejnými pevnými sieťami sa číslo posiela v národnom alebo medzinárodnom formáte aj vtedy, ak ide o volanie v rámci vlastnej číslovacej oblasti. Je to logický dôsledok toho, že rôzne pevné siete môžu mať účastníkov v tej istej oblasti, a prijímajúca sieť by bez národného cieľového kódu nemusela číslo jednoznačne rozpoznať.

Odseky 5 a 6 sa týkajú mobilných sietí: účastnícke čísla môžu začínať akoukoľvek číslicou 0 až 9, pretože v mobilnej sieti sa skrátená voľba nepoužíva a vždy sa volí 0, národný cieľový kód a číslo volaného účastníka. Vďaka tomu je k dispozícii celý číselný priestor za národným cieľovým kódom.

Príklad: Účastník pevnej siete v Nitre (kód 37) volá iného účastníka v Nitre. Môže voliť len sedemmiestne účastnícke číslo, alebo 037 a sedem číslic. Sieť volajúceho však pri odovzdaní volania inému podniku pošle číslo vo formáte 37 a sedem číslic, prípadne s kódom krajiny 421.

### § 8 — Služby so špeciálnym očíslovaním

**Znenie predpisu:**

> (1) Zabezpečuje sa prístup k službám so špeciálnym očíslovaním prostredníctvom skrátených čísel. Služby so špeciálnym očíslovaním sú dostupné voľbou trojmiestneho až šesťmiestneho čísla typu 1xx, 1xxx , 1xxxx alebo 1xxxxx.
>
> (2) Skrátené štvormiestne čísla z množiny 10xx sú vyhradené pre výber podniku individuálnou voľbou. Prijímajú sa volené číslice v poradí kód výberu podniku a následne národné číslo volaného účastníka s národným rozlišovacím číslom 0 alebo medzinárodné číslo volaného účastníka s medzinárodným rozlišovacím číslom 00.
>
> (3) Skrátené trojmiestne až šesťmiestne čísla z množiny 11x(xxx) sú vyhradené pre harmonizované európske čísla[3] na služby podľa prílohy č. 4. Číslo podľa prvej vety sa prijíma bez národného rozlišovacieho čísla 0 a bez národného cieľového kódu.
>
> (4) Skrátené päťmiestne čísla z množiny 12xxx sú vyhradené pre celoštátne informačné a operátorské služby poskytované podnikmi a na informačné a pohotovostné služby. Číslo podľa prvej vety sa prijíma bez národného rozlišovacieho čísla 0 a bez národného cieľového kódu.
>
> (5) Skrátené päťmiestne čísla z množiny 13xxx sú vyhradené pre neverejné služobné čísla podnikov na testovanie sietí.
>
> (6) Skrátené päťmiestne čísla z množiny 14xxx sú vyhradené pre celoštátne informačné a asistenčné služby podnikov. Číslo podľa prvej vety sa prijíma bez národného rozlišovacieho čísla 0 a bez národného cieľového kódu.
>
> (7) Skrátené trojmiestne čísla z množiny 15x sú vyhradené pre tiesňové volania okrem čísla 159, ktoré sa používa na volanie obecnej polície a nie je tiesňovým volaním. Číslo podľa prvej vety sa prijíma bez národného rozlišovacieho čísla 0 a bez národného cieľového kódu.
>
> (8) Skrátené päťmiestne čísla z množín 16xxx a 17xxx sú vyhradené pre regionálne informačné služby všeobecne prospešného charakteru, ako sú špeciálne informačné a podporné služby pre fyzické osoby s ťažkým zdravotným postihnutím, fyzické osoby s nepriaznivým zdravotným stavom, fyzické osoby v krízovej sociálnej situácii, služby humanitárneho charakteru, dopravné služby a informácie určené najmä zahraničným návštevníkom. V geograficky určenej číslovacej oblasti vlastného národného cieľového kódu sa prijíma číslo podľa prvej vety bez národného rozlišovacieho čísla 0 a bez národného cieľového kódu. Mimo geograficky určenej číslovacej oblasti vlastného národného cieľového kódu sa prijíma číslo podľa prvej vety s národným rozlišovacím číslom 0 a s národným cieľovým kódom.
>
> (9) Skrátené päťmiestne čísla z množiny 18xxx sú vyhradené pre celoštátne informačné služby všeobecne prospešného charakteru, ako sú špeciálne informačné a podporné služby pre fyzické osoby s ťažkým zdravotným postihnutím, fyzické osoby s nepriaznivým zdravotným stavom, fyzické osoby v krízovej sociálnej situácii, služby humanitárneho charakteru, dopravné služby a informácie určené najmä zahraničným návštevníkom. Číslo podľa prvej vety sa prijíma bez národného rozlišovacieho čísla 0 a bez národného cieľového kódu.
>
> (10) Obslužné kódy na ovládanie doplnkových služieb sú obsiahnuté v technickej norme alebo obdobnej technickej špecifikácie.[13]
>
> (11) Zoznam vybraných služieb so špeciálnym očíslovaním je uvedený v prílohe č. 4.
>
> (12) Pri prevádzke verejnej mobilnej elektronickej komunikačnej siete sa môže na zasielanie SMS alebo MMS súvisiacich so službami s pridanou hodnotou a službami tretích strán používať krátke čísla s dĺžkou 4 až 5 číslic s prvou číslicou v rozmedzí 1 až 9, ktoré nie sú súčasťou číslovacieho plánu. Tieto krátke čísla nesmú kolidovať s číslami pridelenými z číslovacieho plánu a takéto SMS alebo MMS musia byť spracované v rámci siete podniku.

*Poznámka pod čiarou:* [3] Rozhodnutie Komisie 2007/116/ES z 15. februára 2007 o rezervovaní národného číselného rozsahu začínajúceho sa 116 pre harmonizované čísla pre harmonizované služby sociálneho významu (Ú. v. EÚ L49, 17. 2. 2007) v platnom znení.

*Poznámka pod čiarou:* [13] ETSI ETS 300 738: 1997 Human Factors (HF); Minimum Man-Machine Interface (MMI) to public network based supplementary services.

Paragraf 8 upravuje služby so špeciálnym očíslovaním, teda služby dostupné skrátenými trojmiestnymi až šesťmiestnymi číslami začínajúcimi číslicou 1 (§ 2 písm. av)). Odsek 1 vyjadruje všeobecné pravidlo a jednotlivé odseky 2 až 9 rozdeľujú priestor podľa druhej číslice.

Množina **10xx** je vyhradená pre výber podniku individuálnou voľbou (odsek 2), čo nadväzuje na § 7 ods. 2 a § 18 ods. 1. Množina **11x(xxx)** je vyhradená pre harmonizované európske čísla (odsek 3) s odkazom na rozhodnutie Komisie 2007/116/ES o rezervovaní rozsahu 116; ide o čísla záväzné na základe rozhodnutí Európskej komisie alebo CEPT (§ 2 písm. j)). Množina **12xxx** slúži pre celoštátne informačné a operátorské služby podnikov a informačné a pohotovostné služby (odsek 4), **13xxx** pre neverejné služobné čísla podnikov na testovanie sietí (odsek 5), **14xxx** pre celoštátne informačné a asistenčné služby podnikov (odsek 6).

Odsek 7 vyhradzuje množinu **15x** pre tiesňové volania s výslovnou výnimkou čísla 159, ktoré slúži na volanie obecnej polície a nie je tiesňovým volaním. Konkrétne tiesňové čísla vymenúva § 18 ods. 6 (112, 150, 153, 155, 158). Rozlíšenie má praktický význam, pretože na tiesňové volania sa viažu osobitné technické a organizačné požiadavky, ktoré sa na číslo 159 neuplatnia.

Odseky 8 a 9 rozlišujú regionálne (**16xxx, 17xxx**) a celoštátne (**18xxx**) informačné služby všeobecne prospešného charakteru – podporné služby pre osoby so zdravotným postihnutím alebo v krízovej sociálnej situácii, humanitárne služby, dopravné služby či informácie pre zahraničných návštevníkov. Pri regionálnych číslach sa uplatňuje princíp otvoreného plánu: v oblasti vlastného národného cieľového kódu sa volí bez 0 a kódu, mimo nej s 0 a kódom. To znamená, že rovnaké päťmiestne číslo môže byť v rôznych oblastiach pridelené rôznym poskytovateľom; preto § 18 ods. 7 vyžaduje, aby používanie nespôsobilo nejednoznačnosť identifikácie poskytovateľa pri prípadnom uzavretí plánu. Pri ostatných celoštátnych množinách (11, 12, 14, 15, 18) sa číslo prijíma bez 0 a bez kódu.

Odsek 10 odkazuje pri obslužných kódoch na ovládanie doplnkových služieb (napríklad aktivácia presmerovania) na technickú normu ETSI ETS 300 738; tieto kódy nie sú predmetom prideľovania. Odsek 11 odkazuje na prílohu č. 4 so zoznamom vybraných služieb so špeciálnym očíslovaním.

Odsek 12 povoľuje v mobilnej sieti používanie krátkych štvor- až päťmiestnych čísel s prvou číslicou 1 až 9 na zasielanie SMS a MMS súvisiacich so službami s pridanou hodnotou a službami tretích strán. Tieto čísla „nie sú súčasťou číslovacieho plánu“, nesmú kolidovať s pridelenými číslami a správy musia byť spracované v rámci siete podniku. Ide teda o vnútrosieťový priestor, ktorý úrad neprideľuje a ktorý nemožno použiť na prepojenie s inými sieťami.

Príklad: Mobilný operátor zriadi vo svojej sieti päťmiestne krátke číslo na objednávanie cestovných lístkov prostredníctvom SMS. Keby zvolil číslo, ktoré je zároveň pridelené inému subjektu z množiny 14xxx alebo 18xxx, išlo by o kolíziu s číslom prideleným z číslovacieho plánu, ktorú odsek 12 zakazuje; zvolené číslo preto musí ležať mimo pridelených čísel a správy na neho sa nesmú odovzdávať do iných sietí.

### § 9 — Použitie jednotného identifikátora zdroja (URI) na prenos čísel E.164

**Znenie predpisu:**

> (1) V užívateľskej časti jednotného identifikátora zdroja (URI)[5] sa posiela číslo E.164 vždy v tvare medzinárodného čísla s medzinárodným rozlišovacím znakom + ako prvým znakom v reťazci.
>
> (2) Jednotný identifikátor zdroja (URI) prenášajúci číslo E.164 musí vždy obsahovať parameter user = phone, ktorý indikuje, že v užívateľskej časti identifikátora sa nachádza číslo E.164.

*Poznámka pod čiarou:* [5] IETF RFC 3986: Uniform Resource Identifier (URI): Generic Syntax.

Paragraf 9 upravuje prenos čísla E.164 v jednotnom identifikátore zdroja (URI), čo je typické pre siete založené na internetovom protokole a signalizácii, ktorá číslo prenáša v podobe URI (pojem podľa § 2 písm. n) a dokumentu IETF RFC 3986 v poznámke pod čiarou). Ustanovenie patrí k pravidlám tvorby adries a mien, ktoré podľa § 1 ods. 2 tvoria súčasť národného číslovacieho plánu.

Odsek 1 vyžaduje, aby sa číslo E.164 v užívateľskej časti URI posielalo **vždy v medzinárodnom tvare** s úvodným znakom „+“. Na rozdiel od klasických sietí, kde § 6 ods. 8 pripúšťa národný aj medzinárodný formát, tu vyhláška národný formát nepripúšťa. Dôvodom je, že URI môže byť spracúvaný sieťovými prvkami mimo slovenskej národnej siete a len medzinárodný formát je jednoznačný bez kontextu.

Odsek 2 vyžaduje parameter „user = phone“, ktorý signalizuje, že užívateľská časť identifikátora obsahuje číslo E.164 a nie iný druh mena užívateľa. Bez tohto parametra by sieťový prvok nemusel rozpoznať, že má s reťazcom zaobchádzať ako s telefónnym číslom (napríklad uplatniť smerovanie podľa číslovacieho plánu alebo prenositeľnosť čísla podľa § 15 ods. 2).

Ustanovenie je formulované ako povinnosť („musí vždy obsahovať“), ktorá smeruje na podniky prenášajúce čísla E.164 v URI, najmä pri prepojení sietí. Nadväzuje naň § 15 ods. 2 druhá veta, podľa ktorej sa pri prenose volaného čísla v URI použijú na prenos sieťového smerovacieho čísla postupy podľa odporúčania ITU-T Q.1912.5.

### § 10 — Použitie jednotného názvu zdroja (URN) pre názvy služieb

**Znenie predpisu:**

> (1) Jednotný názov zdroja (URN)[6] pre názvy služieb môže byť použitý namiesto čísla E.164 pre prístup k službe alebo k zdrojom vytvoreným pre službu.
>
> (2) Jednotné názvy služieb sú:[14]
>
> a) urn:service:sos – volanie na spoločnú tiesňovú linku,
>
> b) urn:service:sos.ambulance – volanie na tiesňovú linku záchrannej zdravotnej služby,
>
> c) urn:service:sos.fire – volanie na tiesňovú linku hasičského a záchranného zboru,
>
> d) urn:service:sos.mountain – volanie na tiesňovú linku Horskej záchrannej služby,
>
> e) urn:service:sos.police – volanie na tiesňovú linku polície,
>
> f) urn:service:sos.ecall.automatic – volanie eCall automaticky aktivované,
>
> g) urn:service:sos.ecall.manual – volanie eCall manuálne aktivované,
>
> h) urn:service:test.sos.ecall – testovacie (nie tiesňové) volanie eCall.

*Poznámka pod čiarou:* [6] IETF RFC 5031: A Uniform Resource Name (URN) for Emergency and Other Well-Known Services.

*Poznámka pod čiarou:* [14] IETF RFC 5031: A Uniform Resource Name (URN) for Emergency and Other Well-Known Services, IETF RFC 8147: Next-Generation Pan-European eCall.

Paragraf 10 upravuje použitie jednotného názvu zdroja (URN) pre názvy služieb (pojem podľa § 2 písm. o)). Odsek 1 umožňuje použiť URN namiesto čísla E.164 na prístup k službe alebo k zdrojom vytvoreným pre službu. Ide o fakultatívnu možnosť („môže byť použitý“), ktorá číslovanie nenahrádza, ale dopĺňa.

Odsek 2 vymenúva jednotné názvy služieb s odkazom na IETF RFC 5031 a RFC 8147. Všetky uvedené názvy sa týkajú tiesňovej komunikácie: spoločná tiesňová linka (písm. a)), záchranná zdravotná služba (písm. b)), hasičský a záchranný zbor (písm. c)), Horská záchranná služba (písm. d)), polícia (písm. e)) a tri názvy pre systém eCall – automaticky aktivované volanie (písm. f)), manuálne aktivované volanie (písm. g)) a testovacie volanie, ktoré nie je tiesňové (písm. h)).

Zoznam zodpovedá tiesňovým číslam podľa § 18 ods. 6: spoločná tiesňová linka nadväzuje na číslo 112, záchranná zdravotná služba na 155, hasičský a záchranný zbor na 150, Horská záchranná služba na 153 a polícia na 158. V sieťach založených na internetovom protokole tak možno tiesňové volanie identifikovať nielen číslom, ale aj štandardizovaným názvom služby, čo uľahčuje jeho smerovanie na príslušné pracovisko. Osobitné rozlíšenie testovacieho volania eCall (písm. h)) zabraňuje tomu, aby sa testovanie zariadení vo vozidlách spracúvalo ako skutočné tiesňové volanie.

Formulácia odseku 2 („Jednotné názvy služieb sú:“) je taxatívna – vyhláška nepozná iné URN pre názvy služieb. Ak by sa v praxi použil iný názov, nešlo by o názov podľa národného číslovacieho plánu.

### § 11 — Číslovanie vo verejných dátových sieťach

**Znenie predpisu:**

> (1) Na identifikáciu rozhrania koncových zariadení dátovej siete prevádzkovanej podľa osobitného predpisu[15] sa používajú medzinárodné čísla X.121 dátovej siete podľa osobitného predpisu.[2]
>
> (2) Štruktúra medzinárodného čísla X.121 na identifikáciu rozhraní koncových zariadení dátovej siete je uvedená v prílohe č. 5.
>
> (3) Dátový kód krajiny pridelený Slovenskej republike je 231.
>
> (4) Prvé tri číslice identifikačného kódu označujú dátový kód krajiny, posledná číslica z množiny 0 až 9 označuje číslo siete v rámci krajiny.
>
> (5) Číslo koncového zariadenia siete identifikuje rozhranie dátového koncového zariadenia a zariadenia ukončujúceho dátový okruh v rámci príslušnej dátovej siete.

*Poznámka pod čiarou:* [15] ITU-T Recommendation X.25: Interface between Data Terminal Equipment (DTE) and Data Circuit-terminating Equipment (DCE) for terminals operating in the packet mode and connected to public data. networks by dedicated circuit, ITU-T Recommendation X.75: Packet-switched signalling system between public networks providing data transmission services.

*Poznámka pod čiarou:* [2] ITU-T Recommendation X.121: International numbering plan for public data networks.

Paragraf 11 upravuje číslovanie vo verejných dátových sieťach, ktoré sa riadi odporúčaním ITU-T X.121 (§ 2 písm. e) a g)). Ide o číslovanie rozhraní koncových zariadení paketových dátových sietí prevádzkovaných podľa odporúčaní ITU-T X.25 a X.75 uvedených v poznámke pod čiarou.

Odsek 1 ustanovuje, že na identifikáciu rozhrania koncových zariadení takejto dátovej siete sa používajú medzinárodné čísla X.121. Odsek 2 odkazuje na prílohu č. 5, ktorá zobrazuje ich štruktúru. Odsek 3 uvádza dátový kód krajiny 231 pridelený Slovenskej republike; tento kód je odlišný od kódu krajiny E.164 (421), hoci číselne zhodný s mobilným kódom krajiny podľa § 13 ods. 2.

Odsek 4 opisuje identifikačný kód dátovej siete: prvé tri číslice tvorí dátový kód krajiny a posledná číslica (0 až 9) označuje číslo siete v rámci krajiny. Na Slovensku tak môže existovať najviac desať verejných dátových sietí s vlastným identifikačným kódom; postup prideľovania čísla siete upravuje § 19. Odsek 5 vymedzuje funkciu čísla koncového zariadenia, ktoré identifikuje rozhranie dátového koncového zariadenia a zariadenia ukončujúceho dátový okruh v rámci príslušnej siete; jeho štruktúru v rámci siete vyhláška neupravuje a ponecháva ju prevádzkovateľovi siete.

S číslovaním dátových sietí súvisí aj § 18 ods. 9, ktorý vyhradzuje skrátené čísla (0)19XY s X = 9 na prechody z verejnej elektronickej komunikačnej siete do verejných dátových sietí. Kým § 11 upravuje adresovanie vnútri dátovej siete, § 18 ods. 9 rieši prístup do nej z telefónnej siete.

### § 12 — Signalizačné body signalizačnej siete signalizačného systému č. 7

**Znenie predpisu:**

> (1) Pri číslovaní sa dodržiava rozdelenie celosvetovej signalizačnej siete SS7[8] na medzinárodnú signalizačnú sieť SS7 a národné signalizačné siete SS7.
>
> (2) Národná signalizačná sieť SS7 sa delí na prechodovú signalizačnú sieť SS7 a signalizačné siete SS7 jednotlivých podnikov. Pri komunikácii medzi národnými signalizačnými sieťami SS7 podnikov sa smeruje signalizačná prevádzka cez prechodovú signalizačnú sieť SS7.
>
> (3) Usporiadanie národnej signalizačnej siete SS7 a jej pripojenie k medzinárodnej signalizačnej sieti SS7 vrátane využitia sieťového indikátora (NI) sú uvedené v prílohe č. 6.
>
> (4) Na očíslovanie signalizačných bodov medzinárodnej signalizačnej siete SS7 sa používa kód medzinárodného signalizačného bodu priradený podľa osobitného predpisu.[16]
>
> (5) Kód medzinárodného signalizačného bodu pozostáva z kódu signalizačnej oblasti alebo siete a kódu identifikácie signalizačného bodu. Medzinárodný signalizačný bod je používaný v signalizačných správach so sieťovým indikátorom NI = 00.
>
> (6) Štruktúra kódu medzinárodného signalizačného bodu signalizačnej siete SS7 je uvedená v prílohe č. 6.
>
> (7) Kódy signalizačnej oblasti[16] pridelené Slovenskej republike sú 2 232, 2 233, 2 234, 2 235, 4 251, 7 239. Kódy identifikácie signalizačného bodu sa prideľujú pre príslušné kódy signalizačnej oblasti. Kódy sa prideľujú a sú vedené v štruktúre bitov 3-8-3, pričom každá skupina bitov je prezentovaná dekadicky.
>
> (8) Na očíslovanie signalizačných bodov prechodovej signalizačnej siete SS7 sa používa kód signalizačného bodu s počtom 14 bitov. Kód signalizačného bodu v prechodovej signalizačnej sieti SS7 je používaný v signalizačných správach so sieťovým indikátorom NI = 11. Kódy signalizačného bodu v prechodovej signalizačnej sieti SS7 sa prideľujú a sú vedené v štruktúre bitov 5-4-5, pričom každá skupina bitov je prezentovaná dekadicky.
>
> (9) Správu číslovania signalizačných bodov v rámci signalizačných sietí SS7 jednotlivých podnikov (NI = 10) sa vykonajú samostatne.

*Poznámka pod čiarou:* [8] ITU-T Recommendation Q.700: Introduction to CCITT Signalling System No. 7.

*Poznámka pod čiarou:* [16] ITU-T Recommendation Q.708: Assignment procedures for international signalling point codes.

Paragraf 12 upravuje číslovanie signalizačných bodov signalizačnej siete signalizačného systému č. 7 (SS7), ktorý slúži na výmenu riadiacich informácií medzi ústredňami a inými prvkami sietí (§ 2 písm. ap)). Hoci ide o vysoko technickú oblasť, správne číslovanie signalizačných bodov je predpokladom toho, aby sa signalizačné správy pri prepojení sietí doručili správnemu prvku.

Odseky 1 a 2 opisujú trojúrovňové členenie: celosvetová sieť SS7 sa delí na medzinárodnú a národné siete; národná sieť sa ďalej delí na prechodovú signalizačnú sieť a siete jednotlivých podnikov. Komunikácia medzi signalizačnými sieťami podnikov musí ísť cez prechodovú sieť (odsek 2 druhá veta). Prechodová sieť je podľa § 2 písm. ag) tvorená bránovými signalizačnými bodmi a má vlastný číslovací plán signalizačných bodov a odlišnú hodnotu sieťového indikátora; tým sa zabezpečuje, že čísla bodov v sieťach rôznych podnikov si neprekážajú.

Odsek 3 odkazuje na prílohu č. 6 o usporiadaní národnej siete a jej pripojení k medzinárodnej sieti vrátane využitia sieťového indikátora (NI). Z odsekov 5, 8 a 9 vyplývajú hodnoty sieťového indikátora: NI = 00 pre medzinárodnú sieť, NI = 11 pre prechodovú sieť a NI = 10 pre siete jednotlivých podnikov.

Odseky 4 až 7 upravujú kód medzinárodného signalizačného bodu, ktorý sa prideľuje podľa odporúčania ITU-T Q.708 a skladá sa z kódu signalizačnej oblasti alebo siete a kódu identifikácie signalizačného bodu. Slovenskej republike sú pridelené kódy signalizačnej oblasti 2 232, 2 233, 2 234, 2 235, 4 251 a 7 239. Kódy sa vedú v bitovej štruktúre 3-8-3, pričom každá skupina sa vyjadruje dekadicky; postup prideľovania upravuje § 20.

Odsek 8 upravuje kódy v prechodovej sieti: 14 bitov v štruktúre 5-4-5, každá skupina prezentovaná dekadicky; prideľovanie upravuje § 21. Odsek 9 ponecháva správu číslovania signalizačných bodov vo vnútorných sieťach podnikov (NI = 10) na samotné podniky. Text odseku 9 je gramaticky nepresný („Správu … sa vykonajú“), význam je však jasný: tieto kódy úrad neprideľuje a ich jedinečnosť zabezpečuje každý podnik vo svojej sieti.

### § 13 — Identifikácia účastníka v mobilnej elektronickej komunikačnej sieti

**Znenie predpisu:**

> (1) Na identifikáciu účastníka v mobilnej elektronickej komunikačnej sieti sa používa medzinárodná identita IMSI, ktorej štruktúra je definovaná v osobitnom predpise.[17] Skladá sa z trojmiestneho mobilného kódu krajiny, dvojmiestneho alebo trojmiestneho kódu mobilnej elektronickej komunikačnej siete a najviac desaťmiestneho identifikačného čísla mobilného účastníka pre identifikáciu individuálnej subskripcie v rámci siete. Medzinárodná identita IMSI má najviac 15 číslic.
>
> (2) Mobilný kód krajiny[17] pridelený Slovenskej republike je 231. V Slovenskej republike je kód mobilnej elektronickej komunikačnej siete dvojmiestny.
>
> (3) Štruktúra medzinárodnej identity IMSI pre účastníka so subskripciou v mobilnej elektronickej komunikačnej sieti v Slovenskej republike je uvedená v prílohe č. 7.

*Poznámka pod čiarou:* [17] ITU-T Recommendation E.212: The international identification plan for public networks and subscriptions, ETSI TS 123 003 (3GPP TS 23.003): Numbering, addressing and identification.

Paragraf 13 upravuje identifikáciu účastníka v mobilnej sieti prostredníctvom medzinárodnej identity IMSI, ktorej štruktúru definujú odporúčanie ITU-T E.212 a ETSI TS 123 003 uvedené v poznámke pod čiarou. IMSI nie je volacím číslom: neslúži na voľbu, ale na jednoznačnú identifikáciu subskripcie (§ 2 písm. bc)) v sieti, napríklad pri registrácii zariadenia či roamingu.

Odsek 1 opisuje štruktúru IMSI: trojmiestny mobilný kód krajiny (§ 2 písm. y)), dvojmiestny alebo trojmiestny kód mobilnej siete a najviac desaťmiestne identifikačné číslo mobilného účastníka. Celková dĺžka nesmie presiahnuť 15 číslic. Odsek 2 spresňuje slovenské parametre: mobilný kód krajiny je 231 a kód mobilnej siete je v Slovenskej republike dvojmiestny. Pri trojmiestnom kóde krajiny a dvojmiestnom kóde siete tak na identifikačné číslo účastníka zostáva najviac desať číslic, čo zodpovedá limitu 15 číslic.

Odsek 3 odkazuje na prílohu č. 7, ktorá zobrazuje štruktúru IMSI pre účastníka so subskripciou v slovenskej mobilnej sieti.

Na § 13 nadväzuje § 22, ktorý upravuje prideľovanie dvojmiestnych kódov mobilných sietí (231 XY) a rozlišuje hodnoty pre verejné (01 až 49) a neverejné (50 až 99) mobilné siete. Kód mobilnej siete je zdrojom, ktorý prideľuje úrad podľa § 16 ods. 2 písm. d); identifikačné čísla jednotlivých účastníkov v rámci siete už spravuje podnik sám.

Príklad: Podnik, ktorému bol pridelený kód mobilnej siete 231 XY, vydáva SIM karty, ktorých IMSI začína číslicami 231 a dvojmiestnym kódom siete; zvyšných najviac desať číslic určuje podnik tak, aby každá subskripcia v jeho sieti bola jedinečná.

### § 14 — Systém číslovania medzinárodných telekomunikačných kariet

**Znenie predpisu:**

> (1) Štruktúra číslovania medzinárodných telekomunikačných kariet (ďalej len „karta“) je založená na základnom čísle účtu podľa medzinárodnej normy.[18] Štruktúru číslovania pre odvetvie telekomunikácií ustanovuje osobitný predpis.[19]
>
> (2) Základné číslo účtu môže mať najviac 19 číslic a skladá sa z identifikačného čísla vydavateľa karty, čísla identifikujúceho individuálny účet a Luhnovej kontrolnej číslice, ktorá je definovaná v prílohe č. 8.
>
> (3) Identifikačné číslo vydavateľa karty má najviac sedem číslic. Skladá sa z dvojmiestneho identifikátora hlavného priemyselného odvetvia, kódu krajiny a identifikátora vydavateľa karty. Identifikátorom hlavného priemyselného odvetvia pre telekomunikácie je kód 89.[18] V podmienkach Slovenskej republiky potom nasleduje kód krajiny Slovenskej republiky 421 a dvojmiestny identifikátor vydavateľa karty.
>
> (4) Číslo, ktoré identifikuje individuálny účet je číslo s premenným počtom číslic v závislosti od dĺžky identifikačného čísla vydavateľa karty.
>
> (5) Štruktúra čísla medzinárodných telekomunikačných kariet vydaných v Slovenskej republike je uvedená v prílohe č. 8.
>
> (6) Identifikátor vydavateľa karty je v Slovenskej republike dvojmiestny.

*Poznámka pod čiarou:* [18] ISO/IEC 7812-1: Identification cards – Identification of issuers – Part 1: Numbering system, ISO/IEC 7812-2: Identification cards – Identification of issuers – Part 2: Application and registration procedures.

*Poznámka pod čiarou:* [19] ITU-T Recommendation E.118: The international telecommunication charge card.

Paragraf 14 upravuje systém číslovania medzinárodných telekomunikačných kariet (legislatívna skratka „karta“). Štruktúra vychádza zo základného čísla účtu podľa normy ISO/IEC 7812 a pre odvetvie telekomunikácií ju konkretizuje odporúčanie ITU-T E.118 (odsek 1, poznámky pod čiarou).

Odsek 2 určuje, že základné číslo účtu má najviac 19 číslic a skladá sa z troch častí: identifikačného čísla vydavateľa karty, čísla identifikujúceho individuálny účet a Luhnovej kontrolnej číslice, ktorej výpočet definuje príloha č. 8. Kontrolná číslica umožňuje odhaliť bežné chyby pri zápise alebo zadávaní čísla karty.

Odsek 3 opisuje identifikačné číslo vydavateľa karty, ktoré má najviac sedem číslic: dvojmiestny identifikátor hlavného priemyselného odvetvia (pre telekomunikácie kód 89), kód krajiny a identifikátor vydavateľa. V podmienkach Slovenskej republiky nasleduje po kóde 89 kód krajiny 421 a dvojmiestny identifikátor vydavateľa, čo spolu dáva presne sedem číslic (89 421 XY). Odsek 6 to potvrdzuje, keď ustanovuje, že identifikátor vydavateľa karty je v Slovenskej republike dvojmiestny. Prideľovanie identifikátorov upravuje § 23.

Odsek 4 vysvetľuje, že číslo individuálneho účtu má premenlivú dĺžku podľa dĺžky identifikačného čísla vydavateľa – keďže celkový limit je 19 číslic a posledná je kontrolná, na číslo účtu zostáva rozdiel. Pri sedemmiestnom identifikačnom čísle vydavateľa môže mať číslo účtu najviac 11 číslic. Odsek 5 odkazuje na prílohu č. 8 so štruktúrou čísla kariet vydaných v Slovenskej republike.

Ustanovenie má praktický význam pre podniky, ktoré vydávajú telekomunikačné karty. Vyhláška však výslovne neuvádza, na ktoré konkrétne druhy kariet sa systém vzťahuje; rozhodujúci je pojem medzinárodnej telekomunikačnej karty v zmysle citovaného odporúčania ITU-T E.118.

### § 15 — Sieťové smerovacie čísla

**Znenie predpisu:**

> (1) Na smerovanie volaní, SMS a MMS vo verejných elektronických komunikačných sieťach sa používa pri prenositeľnosti čísel sieťové smerovacie čísla.
>
> (2) Pri smerovaní prostredníctvom signalizačného systému č. 7 sa používa metóda združeného adresovania podľa osobitného predpisu.[20] Ak sa volané číslo prenáša v užívateľskej časti jednotného identifikátora zdroja (URI), na prenos sieťového smerovacieho čísla sa použijú postupy podľa osobitného predpisu.[21]
>
> (3) Všeobecná štruktúra sieťového smerovacieho čísla v združenej adrese s volaným číslom v národnom tvare je uvedená v prílohe č. 9.

*Poznámka pod čiarou:* [20] ITU-T Recommendation Q.769.1: Signalling system No. 7 – ISDN user part enhancements for the support of number portability, ETSI EN 302 097: Integrated Services Digital Network (ISDN); Signalling System No. 7 (SS7); ISDN User Part (ISUP); Enhancements for support of Number Portability (NP) [ITU-T Recommendation Q.769.1 (2000), modified].

*Poznámka pod čiarou:* [21] ITU-T Recommendation Q.1912.5: Interworking between Session Initiation Protocol (SIP) and Bearer Independent Call Control Protocol or ISDN user part.

Paragraf 15 upravuje sieťové smerovacie čísla, ktoré sú technickým nástrojom prenositeľnosti čísel. Podľa § 2 písm. aj) ide o čísla odvodené a používané sieťou na smerovanie volaní k prenesenému číslu. Keďže pri prenesení čísla zostáva účastníkovi pôvodné číslo s pôvodným národným cieľovým kódom, sieť nemôže smerovať len podľa čísla samého; potrebuje doplnkovú informáciu o tom, ktorá sieť číslo aktuálne obsluhuje.

Odsek 1 ustanovuje, že sieťové smerovacie čísla sa pri prenositeľnosti používajú na smerovanie volaní, SMS aj MMS vo verejných sieťach. Ide teda nielen o hlasové volania, ale aj o správy.

Odsek 2 určuje technickú metódu. Pri signalizácii SS7 sa používa metóda združeného adresovania podľa odporúčania ITU-T Q.769.1 a normy ETSI EN 302 097, pri ktorej sa sieťové smerovacie číslo spojí s volaným číslom do jednej adresy. Ak sa volané číslo prenáša v užívateľskej časti URI (§ 9), použijú sa postupy podľa odporúčania ITU-T Q.1912.5. Vyhláška tak pokrýva klasické aj IP siete.

Odsek 3 odkazuje na prílohu č. 9, ktorá zobrazuje všeobecnú štruktúru sieťového smerovacieho čísla v združenej adrese s volaným číslom v národnom tvare. Konkrétne prvky sieťového smerovacieho čísla – prístupový kód siete (NAC) a identifikačný kód siete (NIC) – upravuje § 24: v pevných sieťach začína smerovacie číslo hexadecimálnym kódom EE, v mobilných dekadickým kódom 99, a nasleduje dvojmiestny identifikačný kód siete prideľovaný úradom podľa § 16 ods. 2 písm. f).

Príklad: Účastník prenesie svoje mobilné číslo z jednej mobilnej siete do inej. Volanie z tretej siete sa po zistení prenesenia smeruje s adresou, v ktorej pred národným číslom volaného stojí kód 99 a identifikačný kód cieľovej siete; prijímajúca sieť tak volanie spracuje, hoci národný cieľový kód čísla patrí pôvodnej sieti.
