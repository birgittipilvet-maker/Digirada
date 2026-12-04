# Digirada

Õpetaja digipädevuse arendamise platvorm (TLÜ "Õpikeskkonnad" grupitöö).

**Live:** https://digirada.laserdaja.ee · **Praegune versioon:** 1.0 (vaata allpool [Versioonid](#versioonid))

## Sisukord

* [Sisu](#sisu)
* [Ülesandetüübid](#ülesandetüübid)
* [Arendus](#arendus)
* [Näidiskoodid](#näidiskoodid-ainult-arenduseks)
* [Serverisse paigaldamine](#serverisse-paigaldamine)
* [Seaded](#seaded)
* [Versioonid](#versioonid)

## Sisu

* `themes/digirada` on plokiteema: välimus, värvid (`theme.json`) ja komponendid (`assets/css/components.css`)
* `plugins/digirada-core` sisaldab kogu loogikat: rollid, koodiga sisselogimine, moodulid ja ülesanded, docx kontroll, tehisaru kontroll, enesetest ja haldus

## Ülesandetüübid

| Tüüp | Kuidas kontrollitakse |
|---|---|
| Valikvastus | üks õige vastus, variandid võivad olla ka pildid |
| Lihtne kinnitus | õpetaja märgib ülesande tehtuks |
| H5P | H5P teatab õigest lahendusest või piisab läbivaatamisest |
| Vorminda siin | redaktor platvormis, automaatkontroll: pealkirjad, loend, asendustekst |
| Wordi fail | automaatkontroll: pealkirjad, loend, asendustekst, tabeli päis |
| Tekstivastus või pilt | tehisaru hindab kriteeriumide järgi, ilma tehisaruta hindab õpetaja end ise |

## Arendus

1. Local by Flywheel, sait `digirada`. Repo juur on `app/public/wp-content/`.
2. Aktiveeri teema **Digirada** ja plugin **Digirada Core**.
3. Plugin loob esimesel avamisel vajalikud lehed. Näidisandmed (12 moodulit, näidiskool, koodid) lae vajadusel WP Admin, Digirada lehelt nupuga "Lae näidisandmed".

## Näidiskoodid (ainult arenduseks)

Need tekivad ainult näidisandmete laadimisel ja on kergesti arvatavad. **Ära lae näidisandmeid live serverisse.**

* Õpetaja: `NÄIDIS-4821`
* Kooli haldur: `NÄIDIS-HALDUR-2026`
* Digiraja haldur: `DIGIRADA-HALDUR-2026`

Päris koode ei panda kunagi repositooriumisse. Need jagatakse isiklikult.

## Serverisse paigaldamine

Live serveris on ainult WP Admin ligipääs.

1. Tõsta versiooninumbrit: plugin failis `digirada-core.php` (päis ja `DIGIRADA_VERSION`), teema failis `style.css`.
2. Paki `plugins/digirada-core` ja `themes/digirada` eraldi zip failideks (kaust zipi juures, ilma `.DS_Store` failideta).
3. Pluginad, Lisa uus, Laadi plugin üles. Vali "Asenda praegune üleslaaditud versiooniga".
4. Välimus, Teemad, Lisa uus, Laadi teema üles. Vali "Asenda praegune üleslaaditud versiooniga".
5. Kontrolli, et lehe allservas on uus versiooninumber.
6. Lisa allpool [Versioonid](#versioonid) alla uue versiooni kirje.

Tagasi saab minna, kui laadid samamoodi üles eelmise versiooni zipi. Andmebaasi see ei muuda.

## Seaded

**Tehisaru (Gemini):** WP Admin, Digirada, Tehisaru (Gemini). Sisesta Google AI Studio API võti ja mudel (vaikimisi `gemini-3.5-flash-lite`), seejärel vajuta "Testi ühendust".

Kui on ligipääs failile `wp-config.php`, võib seal kasutada ka konstante. Need on eelistatud WP Admini seadetele:

* `DIGIRADA_GEMINI_KEY`, `DIGIRADA_GEMINI_MODEL` tehisaru jaoks
* `DIGIRADA_PRIVATE_DIR` esitatud failide kausta jaoks väljaspool veebijuurt (vaikimisi `../digirada-private`)

**NB!** Koodide räsi võti on `wp_salt('auth')`. Kui serveri soolasid muudetakse, lakkavad kõik koodid töötamast ja need tuleb uuesti luua.

## Versioonid

Uusim versioon on alati kõige üleval. Iga versiooni juures on lühiülevaade ja täpne ülevaade avanevate plokkidena.

<!--
Uue versiooni mall (kopeeri see 0.7.1 kohale):

### X.Y.Z (PP.KK.AAAA)

**Plugin** X.Y.Z · **Teema** X.Y

**Lühiülevaade**

* ...

<details>
<summary><strong>Uus</strong></summary>

* ...

</details>

<details>
<summary><strong>Muudetud</strong></summary>

* ...

</details>

<details>
<summary><strong>Parandatud</strong></summary>

* ...

</details>
-->
## 1.0 (04.12.2026)

**Lühidalt**
* Sisseloginud kasutaja suunatakse avalehelt otse oma lehele.
* Uuendatud sisselogimiskaart: rohkem õhku, suurem nupp, teade tühja koodi korral.
* Avaleht ei keri ja taustal on dekoratiivne märk.
* Logofailides on kiri teisendatud kujunditeks.

<details>
<summary>Täpne ülevaade</summary>

### Uus
* **Suunamine töölauale.** Sisseloginud kasutaja, kes avab avalehe, suunatakse kohe oma lehele (õpetaja töölauale, kooli haldur kooli haldusse, Digiraja haldur koolidesse). `?avaleht=1` näitab avalehte siiski.
* **Teade tühja koodi korral.** Kui vajutada „Sisene“ tühja väljaga, tuleb teade „Sisesta oma kood“. Brauseri ingliskeelset hüpikut enam ei tule.
* **Dekoratiivne märk** avalehe vasakus allnurgas. Telefonis on see peidetud.

### Muudetud
* Sisselogimiskaart: suurem pealkiri, koodiväli ja nupp, nupp on kaardi laiune, lingid on joonega eraldatud.
* Avaleht ei keri suurel ekraanil. Väikesel ekraanil jääb kerimine alles, et nupp ei kaoks.
* Pärast veateadet on kursor kohe koodiväljal.
* Logofailid (`assets/brand/`) on kirjaga kujunditeks teisendatud, Inter-fonti pole vaja.

### Parandatud
* Tühi sisselogimiskatse ei lähe enam katsete piirangu hulka.

</details>

## 0.9 (26.11.2026)

**Lühidalt**
* Tekstiülesandes saab valida, kas tööd kontrollib tehisaru või hindad ise.
* Uus privaatsuse ja kasutustingimuste leht.
* Mooduli koostaja näeb hoiatusi, kui ülesandes on midagi puudu.
* Koolil võib olla mitu haldurit, haldurit saab vahetada.
* Peatatud kasutaja logitakse kohe välja.

<details>
<summary>Täpne ülevaade</summary>

### Uus
* **Tehisaru või enesehindamine.** Tekstiülesandes valib õpetaja, kas tööd kontrollib Google Gemini või hindab ta ise kriteeriumide järgi. Valiku juures on teade, et tehisaru kontrolli korral saadetakse tekst ja pilt Google'ile.
* **Privaatsus ja kasutustingimused.** Leht luuakse automaatselt ja määratakse WordPressi privaatsuslehe kohale. Link on jaluses ja tehisaru teate juures.
* **Mooduli koostaja hoiatused.** Ülesande kaardil on kollane raam ja nimekiri sellest, mis on puudu: tühi lähtetekst, pildireegel ilma pildita, alla kahe vastusevariandi, puuduv Wordi põhifail, puuduvad kriteeriumid või valimata H5P sisu.
* **Mitu haldurit kooli kohta.** Koolide lehel on iga kooli kaardil "Lisa haldur". Sama kooli õpetaja saab tõsta halduriks ja tema sooritused jäävad alles.
* **Kooli nime muutmine** kooli kaardil.

### Muudetud
* Koolide leht on kaartidena: olek, õpetajate arv, haldurid ning iga halduri juures "Uus kood" ja "Peata".
* Hoiatus, kui koolil pole ühtegi aktiivset haldurit, ja soovitus lisada teine haldur.
* Redaktori sammus ei näidata välise tööriista (Canva) kasti. Adminis on lingi rida "Vorminda siin" tüübi puhul peidetud.
* Info koolile ja privaatsuslehel on kirjas, mida kooli haldur näeb: õpetaja nime, e-posti ja läbitud moodulite arvu, mitte enesetesti tulemusi ega vastuseid.

### Parandatud
* Peatatud õpetaja või peatatud kooli kasutaja logitakse kohe välja, mitte alles järgmisel sisselogimisel.
* Peatatud koodiga sisselogimisel öeldakse "konto või kool on peatatud", mitte "koodi ei leitud".
* Õpetajate lisamisel ei lõhu koma enam nime ("Kask, Mari").
* Sama nimekirja teist korda kleepides ei teki topelt õpetajaid. Vahele jäänud ridade juures on põhjus.
* Sama nimega kooli ei saa lisada kaks korda.

### Teada olevad piirangud
* Tehisaru kasutab Gemini tasuta taset. Enne päris kasutust on vaja tasulist taset, sest tasuta taset ei tohi kasutada EMP kasutajatele.
* Kooli haldur ei saa õpetajat eemaldada, ainult peatada.

</details>

### 0.8 (24.11.2026)

**Plugin** 0.8 · **Teema** 0.4

**Lühiülevaade**

* Uus ülesandetüüp "Vorminda siin": õpetaja harjutab vormindamist otse platvormis, enne kui teeb sama päris Wordis.
* Valikküsimuse vastusevariandid võivad olla pildid.
* Ülesande juurde saab lisada välise tööriista nupu, mis avab tööriista uues aknas.
* Mooduli saab kopeerida koos kõigi ülesannetega.
* Muudatused tulid kursakaaslaste testi tagasisidest: vähem akende vahel liikumist.

<details>
<summary><strong>Uus</strong></summary>

* **"Vorminda siin".** Platvormis on Wordiga sarnane redaktor. Admin annab lähteteksti ja pildi, õpetaja vormindab pealkirjad, nummerdatud loendi ja pildi kirjelduse. Kontroll kasutab samu reegleid nagu Wordi faili ülesanne. Tekst jääb alles, kui midagi on puudu, ja nupuga "Alusta algsest tekstist" saab otsast alustada.
* **Piltidega valikküsimus.** Igale variandile saab lisada pildi. Pildid on õpetajale suurte kaartidena kõrvuti.
* **Selgitus õigele vastusele.** Valikküsimusele saab lisada selgituse, mida näidatakse pärast õiget vastust.
* **Väline tööriist.** Ülesandele saab lisada aadressi ja nupu teksti. Õpetaja näeb kaarti "Selles sammus töötad teises keskkonnas" koos juhisega, kuidas tagasi tulla. Pildi ülesande juures on ka ekraanipildi tegemise klahvid.
* **Mooduli kopeerimine.** Moodulite nimekirjas on "Kopeeri moodul". Koopia tekib mustandina koos ülesannete, seadete ja valdkonnaga.
* **Demomoodul ühe nupuga.** WP Admin, Digirada lehel loob nupp "Loo demomoodul" testmooduli koos piltide ja Wordi põhjafailiga (mustandina).

</details>

<details>
<summary><strong>Muudetud</strong></summary>

* **Tulemuse leht:** plokkide vahel on rohkem õhku ja nõuete read on hõredamad.
* **"Sinu vastus"** on oma kaart sinise äärejoonega. Pildiga vastuse puhul on näha valitud pilt.
* **Wordi ülesanne:** "Enne esitamist kontrolli" on tavaline nimekiri, mitte tühjad ruudud.
* **Tervitus:** kui kasutaja nimi on e-posti aadress, näidatakse ainult eesnime osa.

</details>

<details>
<summary><strong>Parandatud</strong></summary>

* Plokiteema muutis redaktori tekstis jutumärgid eesti jutumärkideks, mistõttu pildi aadress läks katki.
* Redaktorisse kirjutatud nurksulgudes tekst oleks võinud käivituda lühikoodina.

</details>

<details>
<summary><strong>Teada olevad piirangud</strong></summary>

* Redaktoris ei saa uusi pilte üles laadida. Pilt tuleb admini lähtetekstist.
* Tabeli päiserida saab kontrollida ainult Wordi faili ülesandes.
* Pildi lisamise eelvaade valikküsimuse tulemuses töötab ainult vastustele, mis on antud alates versioonist 0.8.

</details>

### 0.7.1 (24.11.2026)

**Plugin** 0.7.1 · **Teema** 0.3

**Lühiülevaade**

* Moodulid koosnevad nüüd mitmest ülesandest, mis avanevad järjest.
* Tehisaru (Gemini) kontrollib ka avatud vastuseid: teksti ja pilti.
* Mooduli leht on ümber tehtud, et õpitee ja edenemine oleks selgelt näha.
* Värvid näitavad olekut ja kirjad on vanemale sihtrühmale suuremad.
* Adminis saab mooduleid peita ja Gemini võtme otse WP Adminis seadistada.

<details>
<summary><strong>Uus</strong></summary>

* **Mitmesammulised moodulid.** Moodulisse saab lisada mitu ülesannet, mida õpetaja lahendab järjest. Järgmine ülesanne avaneb alles siis, kui eelmine on õigesti tehtud.
* **Sammulukk ka serveris.** Ülesandeid ei saa vahele jätta ka vormi käsitsi muutes.
* **Uus ülesandetüüp "Tekstivastus või pilt".** Admin määrab 2 kuni 6 kriteeriumi ja õpetaja esitab teksti (näiteks prompt) või pildi (näiteks Canva ekraanipilt). Tehisaru hindab tööd iga kriteeriumi järgi ja annab soovituse. Ilma tehisaruta hindab õpetaja end ise.
* **H5P ülesanded.** Ülesandeks saab valida H5P sisu. Sooritusena saab valida "Nõua õiget vastust" või "Piisab läbivaatamisest" (esitlused, infokaardid).
* **Moodulite peitmine.** Moodulite nimekirjas on valikud "Peida õpetajate eest" ja "Too nähtavale", lisaks hulgitoiming ja filter "Peidetud". Sisu ja tulemused jäävad alles. Kui peidetud moodul on teise mooduli eeldus, kuvatakse hoiatus.
* **Tehisaru seaded WP Adminis.** Digirada lehel saab sisestada Gemini API võtme ja mudeli ning testida ühendust. WordPressi konfiguratsioonifaili seaded on endiselt eelistatud.
* **Versiooninumber** on nähtav iga lehe allservas.

</details>

<details>
<summary><strong>Muudetud</strong></summary>

* **Mooduli leht:** tagasilink moodulite juurde, olekusilt (Sooritatud, Pooleli, Alustamata), edenemisriba, klikitav sammude riba ja "Sinu õpitee" ülesannete nimekirjaga. Sooritatud moodulil on nupp "Järgmine moodul".
* **Tagasiside leht:** suur olekukaart, roheline "Sooritatud" või kollane "Ei sooritatud".
* **Värvid näitavad tähendust:** roheline on hästi, kollane on hoiatus või veel mitte, sinakas on tehisaru soovitus. Veateated on punase asemel kollased.
* **Loetavus:** põhitekst 18 px, väikesed tekstid 13 px asemel 16 px, sildid 14 px.
* **Ühtsed nupud:** kõik nupud on 48 px kõrged, väike variant 40 px. Lisandus kolmanda astme nupp (sinine tekst ilma taustata).
* **Märkeruudud ja raadionupud** on suured klikitavad read (22 px) ja valitud rida muutub värviliseks.
* **Seaded:** iga osa on oma kaardil ja teksti suuruse valikul on näidis "Aa". Lisandus selgitus, miks sisselogimise koodi ei näidata.
* **Töölaud:** kui kõik moodulid on tehtud, on "Vaata saavutusi" põhinupp.

</details>

<details>
<summary><strong>Parandatud</strong></summary>

* Adminis loodud uued moodulid ei olnud õpetajale lahendatavad, sest kasutaja leht luges vanu välju.
* Esitamine läks alati esimese ülesande alla.
* Tagasiside teatas "Moodul lõpetatud" juba pärast esimest ülesannet.
* Gemini vastus lõigati pooleks, kui see tuli mitmes osas. Vastuse pikkuse limiit oli liiga väike.
* Ülekoormuse korral (vead 429 ja 503) proovitakse päringut automaatselt uuesti.
* Kriteeriumide nimekirjas olid tühjad ruudud, mis nägid välja nagu märkeruudud.
* Tehisaru kastis oli vale teade "Tehisaru ei otsusta sooritamist" ülesandetüübis, kus tehisaru otsustab.
* Seadete lehe vahed ei rakendunud inline stiili tõttu.

</details>

<details>
<summary><strong>Teada olevad piirangud</strong></summary>

* Tasuta Gemini tase võib päringuid mudeli treenimiseks kasutada. Kasuta ainult testsisu.
* Tasuta mudelil on päevane limiit. Kui see täitub, läheb platvorm üle enesehindamisele.
* Pildi hindamine on ebatäpsem kui teksti hindamine.
* H5P sisu, millel pole hinnatavat küsimust, vajab valikut "Piisab läbivaatamisest".

</details>

### 0.6 ja varasemad

Muudatuste logi algab versioonist 0.7.1. Varasemad versioonid olid arendusjärgud enne esimest testimist kursakaaslastega.

<details>
<summary># Digiloovtöö mall</summary>

See repositoorium on GitHubi mall digiloovtöö jaoks.  
Malli eesmärk on anda õpilastele ja juhendajatele kohe kasutatav tööruum, kus on olemas:
- projekti põhidokumendid,
- juhendid,
- issue mallid,
- töö planeerimise ja kokkuvõtete failid.

## Milleks see mall on?

See mall aitab:
- alustada projekti ühtse struktuuriga;
- hoida tööfailid ühes kohas;
- planeerida ülesandeid GitHubi issue'dega;
- toetada juhendamist ja töö edenemise jälgimist.

## Mis tuleb malliga kaasa?

Selle malli kasutamisel luuakse uus repositoorium sama põhistruktuuriga.

Peamised osad on:
- [`WIKI/`](./WIKI/README.md) – projekti peamised tööfailid ja dokumentatsioon
- [`juhendid/`](./juhendid/README.md) – juhendid õpilasele, juhendajale ja GitHubi kasutamiseks
- [`issue template'id`](./.github/ISSUE_TEMPLATE) – ülesannete loomiseks
- [`discussion template'id`](./.github/DISCUSSION_TEMPLATE) – arutelude loomiseks
- [`workflows`](./.github/workflows) – automaatsete tegevuste jaoks

## Alusta siit

1. Vajuta **Use this template** (Kasuta seda malli)
2. Loo selle põhjal uus repositoorium
3. Ava fail [`WIKI/projekti-kirjeldus.md`](./WIKI/projekti-kirjeldus.md)
4. Täida projekti põhiandmed
5. Tutvu failiga [`WIKI/README.md`](./WIKI/README.md)
6. Ava sobiv juhend kaustas [`juhendid/`](./juhendid/README.md)

## Kiirlingid

### Põhifailid
- [WIKI avaleht](./WIKI/README.md)
- [Projekti kirjeldus](./WIKI/projekti-kirjeldus.md)
- [Persoonad](./WIKI/persoonad.md)
- [Stsenaariumid](./WIKI/stsenaariumid.md)
- [Teooria](./WIKI/teooria.md)
- [Ajakava (üldine)](./WIKI/ajakava-%C3%BCldine.md)
- [Ajakava (sprindid)](./WIKI/ajakava-sprindid.md)
- [Planeeritavad issue'd](./WIKI/planeeritavad-issued.md)
- [Vahekokkuvõtted](./WIKI/vahekokkuv%C3%B5tted.md)
- [Retrospektiivid](./WIKI/retrospektiivid.md)
- [Lõppkokkuvõte](./WIKI/l%C3%B5ppkokkuv%C3%B5te.md)

### Juhendid
- [Juhend õpilasele](./juhendid/juhend-%C3%B5pilasele.md)
- [Juhend juhendajale](./juhendid/juhend-juhendajale.md)
- [Mõisted GitHubis](./juhendid/m%C3%B5isted-githubis.md)
- [Juhend issue'de kohta](./juhendid/juhend-issuede-kohta.md)
- [Markdown-juhend](./juhendid/Markdown-juhend.md)
- [Edasijõudnutele: Wiki ja Discussions](./juhendid/edasij%C3%B5udnutele-wiki-ja-discussions.md)

## WIKI kaust

Kaust [`WIKI/`](./WIKI/README.md) sisaldab projekti peamisi tööfaile.

Soovituslik tööjärjekord on:
1. [projekti-kirjeldus.md](./WIKI/projekti-kirjeldus.md)
2. [persoonad.md](./WIKI/persoonad.md)
3. [stsenaariumid.md](./WIKI/stsenaariumid.md)
4. [teooria.md](./WIKI/teooria.md)
5. [ajakava-üldine.md](./WIKI/ajakava-%C3%BCldine.md)
6. [ajakava-sprindid.md](./WIKI/ajakava-sprindid.md)
7. [planeeritavad-issued.md](./WIKI/planeeritavad-issued.md)
8. [vahekokkuvõtted.md](./WIKI/vahekokkuv%C3%B5tted.md)
9. [retrospektiivid.md](./WIKI/retrospektiivid.md)
10. [lõppkokkuvõte.md](./WIKI/l%C3%B5ppkokkuv%C3%B5te.md)

## Juhendid

Kaust [`juhendid/`](./juhendid/README.md) aitab kasutada malli erinevates rollides.

- Õpilane saab alustada failist [juhend-õpilasele.md](./juhendid/juhend-%C3%B5pilasele.md)
- Juhendaja saab alustada failist [juhend-juhendajale.md](./juhendid/juhend-juhendajale.md)
- GitHubi põhimõistete jaoks on fail [mõisted-githubis.md](./juhendid/m%C3%B5isted-githubis.md)
- Issue'de kasutamiseks on fail [juhend-issuede-kohta.md](./juhendid/juhend-issuede-kohta.md)

## Issue'd

Selles mallis kasutatakse GitHubi issue'sid tööülesannete, küsimuste, probleemide ja ideede kirjapanekuks.

Soovitus:
- alusta tavalistest ehk põhi-issue'dest (peamised ülesanded);
- jaga suur töö vajadusel mitmeks eraldi issue'ks (ülesandeks);
- kasuta faili [`WIKI/planeeritavad-issued.md`](./WIKI/planeeritavad-issued.md), et ülesanded enne läbi mõelda;
- loe juhendit [`juhendid/juhend-issuede-kohta.md`](./juhendid/juhend-issuede-kohta.md)

## Mis tuleb vajadusel eraldi seadistada?

Mõned GitHubi töövahendid ei pruugi olla uues repositooriumis kohe kasutusvalmis ja need tuleb vajadusel üle vaadata.

Näiteks:
- **Projects** (projektid) – projektitahvel tuleb vajadusel eraldi luua või seadistada
- **Discussions** (vestlused) – võib kasutada küsimuste ja ideede jaoks
- **GitHub Wiki**  – ei ole selle malli põhivoo osa, vaid lisavõimalus edasijõudnutele

## Automaatne algseadistus

Repositooriumis on olemas GitHub Actionsi töövood, mida saab kasutada projekti käivitamise toetamiseks.

Kui kasutate alguse issue'de loomise töövoogu:
1. ava mallist loodud uus repositoorium
2. mine vaatesse **Actions**
3. vali sobiv töövoog
4. käivita see vajadusel käsitsi

## Tähtis

- Selle malli põhifookus on repo sees olev **WIKI** kaust.
- `WIKI` kaust ei ole sama asi mis GitHubi eraldi **Wiki** funktsioon.
- Kõiki faile ei pea täitma korraga.
- Failid on mallid, mida võib projekti järgi kohandada.
</details>
