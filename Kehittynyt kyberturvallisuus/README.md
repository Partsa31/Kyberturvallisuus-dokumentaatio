# Kehittynyt kyberturvallisuus

Tama kansio kokoaa edistyneelle kyberturvallisuuden opintojaksolle tehdyt tyot. Materiaalit keskittyvat riskienhallintaan, tietoturvasuunnitteluun, uhkamallinnukseen ja vaatimustenmukaisuuteen. Tyot ovat oppimistehtavia ja olosuhteisiin rajattuja esimerkkitarkasteluja, eivat tuotantoympariston auditointeja tai valmiita toteutussuunnitelmia.

## Tehtavayhteenveto

| Tehtava | Tarkoitus | Keskeiset tulokset |
| --- | --- | --- |
| [Smartlock-riskienhallintatarkastelu](<Case%20X.pdf>) | Kuvata Smartlock-yrityksen kyberturvallisuusriskeja, hallintatoimia ja jatkuvaa seurantaa. | STRIDE-analyysi, hyökkäyspuut, riskiluokittelu, mitigoinnit ja jatkuvan riskiseurannan malli. |
| [Pohjola-pankki riskienhallinta](<Riskienhallinta%20oppimistehtävä.pdf>) | Soveltaa riskienhallintaa pankkialan säädöksiin, toiminnallisiin riskeihin ja jatkuvuuteen. | ISO 31000 -prosessin, kolmen puolustuslinjan, luotto-, markkina-, likviditeetti- ja operaatiöriskien sekä jatkuvuuden tarkastelu. |
| [Finnairin ISO 27001 -Statement of Applicability](<ISO-27001-Controls-List%20tehtävä.pdf>) | Tarkastella ISO 27001 -standardin liitteen A kontrollien soveltamista Finnairin toimintaan. | 93 kontrollia ja niiden tavoitteita koskeva taulukko, Finnairiin sovitetut käytännöt sekä matalan ja keskitasoisten riskien arvioinnit. |
| [Kaupungin älyvalvonnan uhkamallinnus](<Uhkamallinnus_KaupunginÄlyvalvonta.pdf>) | Tunnistaa ja priorisoida kaupunkitason kameravalvonta- ja analytiikkajärjestelmän uhkia. | STRIDE- ja DREAD-analyysi, DFD-arkkitehtuuri, kuuden luottamusrajan tarkastelu sekä priorisoidut mitigoinnit. |
| [Kaupungin älyvalvonnan esitys](<Kaupungin%20älyvalvontajärjestelmä.pdf>) | Esittää älyvalvontajärjestelmän kohdeympäristö, komponentit, tietovirrat ja pääuhat. | Tiivis DFD:n, STRIDE:n ja uhkamallinnuksen yhteenveto ilman kattavaa raportin teknistä läpikäyntiä. |

## 1. Smartlock-riskienhallintatapaus

**Mitä tehtävässä tehtiin:** Työssä kuvattiin Smartlock Oy:n älylukkoihin, mobiili- ja web-käyttöliittymiin, pilvipalveluihin, biometriseen tunnistukseen ja tehdasympäristöön liittyvä kokonaisuus. Työ rajasi tarkastelun IoT-laitteisiin, pilvikomponentteihin, käyttäjärajapintoihin ja tehdasjärjestelmiin.

**Tavoitteet:** tunnistaa keskeiset assetit; arvioida uhat ja hyökkäyspolut; määrittää hallintatoimet; kuvata riskien omistajuus, vastuuhenkilöt, jäännösriskit ja seuranta.

**Menetelmät ja työkalut:** STRIDE-uhka-analyysi, hyökkäyspuu, riskien todennäköisyys-vaikutus -arviointi, riskirekisterin ja jatkuvan seurannan periaatteet sekä vertailut NIST CSF 2.0:aan, ISO 31000:aan ja kotimaisiin riskienhallintaohjeisiin.

**Toteutus ja tulokset:** STRIDE käytettiin järjestelmän IoT-, pilvi-, käyttäjä- ja API-kerrosten systemaattiseen tarkasteluun. Kriittisiksi riskeiksi tunnistettiin lukkojen mekaaninen rikkominen, RFID-tunnisteiden kopiointi ja avauskomentojen tallennus ja toisto. Hallintatoimina esitettiin vaihtuvat tunnistekoodit, vahvempi tunnistautuminen, TLS-suojaus, API:n syötteenvalidointi, vähimmäisoikeudet, segmentointi, avainhallinta ja lokitietojen valvonta.

**Oppimistulokset:** Kokoarkkitehtuurin rajaus, riskien priorisointi, teknisten ja organisatoristen hallintakeinojen yhdistäminen sekä jatkuvan riskiseurannan ja viestinnän merkitys palvelukokonaisuuden hallinnassa.

## 2. Pohjola-pankki riskienhallinta

**Mitä tehtävässä tehtiin:** Harjoituksessa kuvattiin kuvitteellisen Pohjola-pankin riskienhallintamallia ja keskeisiä riskejä. Tarkasteluun sisältyivät pankin johto ja hallinto, kolme puolustuslinjaa, sääntelyympäristö sekä operatiiviset, likviditeetti-, luotto- ja markkinariskit.

**Tavoitteet:** ymmärtää pankkitoiminnan riskikategoriat ja sääntelyvaatimukset sekä arvioida, miten liiketoiminta mittaa, hallitsee ja raportoi riskejä.

**Menetelmät ja työkalut:** ISO 31000:n riskienhallintaprosessi, kolmen puolustuslinjan malli, Baselin ohjeistus, Euroopan unionin sääntely, luottotappiovarausten, Value at Risk -mallien, stressitestien, likviditeettipuskureiden ja DORA-tietoturvanäkökulman tutkiminen.

**Toteutus ja tulokset:** Työssä sovitettiin riskien tunnistaminen, mittarit, vastuut, hallintakeinot, testaus ja raportointi pankin liiketoimintaan. Luottoriskin hallinnassa huomioitiin vakuudet ja IFRS 9 -varaukset, markkinariskin käsittelyssä korkoriski ja VaR, likviditeettiriskissä puskurit ja hätasuunnitelma sekä operatiivisessa riskissä DORA-vaatimukset, henkilöstökoulutus, jatkuvuus ja kriisiskenaarioiden testaus.

**Oppimistulokset:** Taloudellisten ja kyberturvallisuusriskien yhteys, esimiesten ja hallituksen vastuut, mittareihin perustuva ohjaus sekä jatkuvuuden ja sidosryhmäsääntelyn merkitys rahoitusalan organisaatiossa.

## 3. ISO 27001 -Statement of Applicability

**Mitä tehtävässä tehtiin:** Dokumentti listaa ISO 27001:2022:n liitteen A organisatoriset, henkilöstöön, fyysiseen turvallisuuteen ja teknologiaan liittyvät kontrollit ja arvioi niiden soveltamista kuvitteelliseen Finnairin toimintaympäristöön.

**Tavoitteet:** harjoitella kontrollien tavoitteiden tulkintaa, soveltuvuuden arviointia, evidenssin tunnistamista ja kontrollien riskitasojen perusteellista dokumentointia Statement of Applicability -muodossa.

**Menetelmät ja työkalut:** ISO 27001 Annex A:lla, tiedonsiirtosääntöihin, CMDB-omaisuuksien hallintaan, RBAC-pääsynhallintaan, MFA:han, CSPM:ään, pilvipalveluihin, compliance-rekisteriin, BCP:hen, asiakirjahallintaan ja organisaation koulutuksiin liittyvä kontrollianalyysi.

**Toteutus ja tulokset:** Työssä käytiin läpi 93 kontrollia organisaatiotasolta teknisiin suojauksiin. Arviot yhdistivät dokumentoidun käytännön, riskitason ja havaintoevidenssin; esimerkkejä ovat tietoturvapolitiikka ja johtoryhmän vuosiraportointi, RBAC ja säännölliset pääsyn tarkastukset, MFA kriittisissä järjestelmissä, Azure/AWS/Salesforce-pilvien CSPM-valvonta, lakivaatimusten compliance-seuranta sekä RFID-kulkukortit ja vierailijoiden saattaminen.

**Oppimistulokset:** Standarditulkinnan yhteys käytännön toimintaan, kontrollin olemassaolon ja toimivuuden erottaminen, evidenssipohjainen vaatimustenmukaisuusarviointi sekä riskien asettaminen matalan ja keskitasoisen jäännösriskin viitekehykseen.

## 4. Kaupungin älyvalvonnan uhkamallinnus

**Mitä tehtävässä tehtiin:** Työssä mallinnettiin kaupunkia varten suunniteltua älykästä kameravalvonta-, ANPR-, tietokanta-, analytiikka- ja valvomajärjestelmää. Parityönä aiheen suunnitteli toinen ryhmä ja raportti perustui heidän järjestelmäkuvaukseensa sekä tehtyyn uhkamallinnukseen.

**Tavoitteet:** rajata järjestelmä; kuvata komponentit, riippuvuudet ja luottamusrajat; tunnistaa uhkat; arvioida riskien vakavuus; priorisoida tekniset ja organisatoriset suojaukset.

**Menetelmät ja työkalut:** STRIDE, DFD-tietovirtakaavio, DREAD-pisteytys, kuusi luottamusrajaa, 802.1X, mikrosegmentointi, SHA-256-tietojen eheys varmistus, Zero Trust -ajattelu, TLS, RBAC, MFA, SIEM-lokit ja penetraatiotestaus.

**Toteutus ja tulokset:** DFD:n avulla järjestelmä jaettiin fyysisiin IoT-laitteisiin, valvomoon, pilvipalveluun, analytiikkamoottoriin ja kolmansiin osapuoliin. STRIDE tunnisti identiteetin väärentämisen, datan manipuloinnin, epäluotettavan lokituksen, luvattoman pääsyn, palvelunestohyökkäykset ja oikeuksien korotuksen. DREAD auttoi priorisoimaan uhkat: erityishuomiota saivat tietokanta, videodatan eheyden suojaus, analytiikka, web-sovellus, API, pääsynhallinta ja lokitietojen koskemattomuus.

**Oppimistulokset:** Luottamusrajojen näkyväksi tekeminen, STRIDE:n soveltaminen eri komponenttityypeille, DREAD-arvioinnin hyöty priorisoinnissa, Zero Trust -periaatteiden ja kryptografisen eheyden yhdistäminen sekä riskien mitigation järjestäminen kriittisistä jatkuviin toimenpiteisiin.

## 5. Kaupungin älyvalvonnan esitys

**Mitä tehtävässä tehtiin:** Esitys tiivistää älyvalvontajärjestelmän kohdekuvauksen, käyttäjätavat, komponentit, tietovirran ja STRIDE-kokonaisuuden. Materiaali toimii raportin johdantona ja keskusteluversioiden nopeasti luettavana yhteenvedona.

**Tavoitteet:** viestiä järjestelmän tehtävä, rajaus ja keskeiset tietoturvanäkökulmat selkeästi sidosryhmäesityksessä.

**Menetelmät ja työkalut:** järjestelmäkuvaus, DFD/STRIDE-visualisointi, taulukkomuotoinen uhkalistaus sekä valvonta- ja IoT-komponenttien luokittelu.

**Toteutus ja tulokset:** Esitys kuvaa liikennevirtojen ja häiriöiden seurannan, videomateriaalin säilytyksen, valvomon työpisteet, pilvipalvelut, kamerat, ANPR-laitteet, tietokannan, analytiikan, rajapinnat ja käyttöliittymän.

**Oppimistulokset:** Monimutkaisen järjestelmän viestintä lyhyesti, teknisten komponenttien kytkeminen liiketoiminta- ja turvallisuustavoitteisiin sekä uhkamallinnuksen tulosten jäsentäminen päätöksenteon tueksi.

## Kokonaisoppiminen

Kokoelman tehtävät muodostavat kokonaisuuden, jossa riskien tunnistaminen, standarditulkinta, järjestelmän rajaus ja uhkamallinnus kytketään toisiinsa. Työt kehittivat kykyä analysoida sekä teknisiä että organisatorisia riskejä, perustella valitut hallintatoimet ja tuottaa päättäjille ymmärrettävää dokumentaatiota. Keskeiset osa-alueet ovat:

- riskienhallintaprosessit, riskirekisterit ja jäännösriskien hyväksyntä;
- ISO 31000-, ISO 27001- ja NIST CSF 2.0 -viitekehysten soveltaminen;
- liikenne- ja IoT-ympäristöjen tietovirtojen sekä luottamusrajojen kuvaus;
- STRIDE-uhkat ja DREAD-pisteytys riskien priorisoinnissa;
- RBAC, MFA, TLS, Zero Trust, SIEM-lokit, varmistusmekanismit ja jatkuva valvonta;
- sääntelyn, liiketoiminnan jatkuvuuden, vastuuorganisaation ja evidenssipohjaisen raportoinnin yhdistäminen.
