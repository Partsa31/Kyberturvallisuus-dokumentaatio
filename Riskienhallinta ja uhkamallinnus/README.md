# Riskienhallinta ja uhkamallinnus

Tässä kansiossa on **Kehittynyt kyberturvallisuus** -opintojakson riskienhallintaan, standardisoveltamiseen ja uhkamallinnukseen liittyvät tehtävät. Materiaalit osoittavat kykyä arvioida organisaation riskejä, soveltaa ISO-standardien suosituksia käytännössä ja dokumentoidusti mallintaa hyökkäyksiä IT-ympäristöissä.

## Työt ja osaaminen

| Tehtävä | Kohde | Keskeinen sisältö | Osoitettu osaaminen |
| --- | --- | --- | --- |
| [Case X: Smartlock Oy:n riskihallintaprosessi](<Case X.pdf>) | Älykäs pääsynhallinta, IoT, pilvipalvelut ja tehdasympäristö | Assetit, STRIDE-analyysi, hyökkäyspuut, riskien evaluointi, käsittely, vastuut ja jatkuva seuranta | Liiketoimintaympäristön rajaus, riskien tunnistaminen ja priorisointi, riskirekisterin ja käsittelysuunnitelmien kuvaaminen |
| [ISO 27001 -kontrollien soveltaminen](<ISO-27001-Controls-List tehtävä.pdf>) | Finnair / Statement of Applicability | ISO/IEC 27001:n Annex A -kontrollien vaatimukset, nykyinen soveltuvuus ja toteutustarve | Riskiperusteinen kontrollien arviointi, vaatimustenmukaisuustyö ja toteuttamiskelpoisten toimenpiteiden nimeäminen |
| [Pohjolan pankin riskienhallintaraportti](<Riskienhallinta oppimistehtävä.pdf>) | Kuvitteellinen suomalainen pankki | ISO 31000 -prosessit, kolmen puolustuslinjan malli, sääntely, luotto-, markkina-, operatiivinen ja kyberturvallisuusriski | Riskienhallinnan hallintomalli, pankkisektorin sääntelyympäristö, riskien omistajuus ja jatkuva riskiseuranta |
| [Kaupungin älyvalvonnan esitys](<Kaupungin älyvalvontajärjestelmä.pdf>) | Kaupungin kameravalvonta ja analytiikka | Kohdeympäristö, komponentit, DFD-tietovirta, STRIDE ja uhkaluokittelu | Järjestelmän rajaus, selkeä tiedonkulkukaavio ja uhkien kommunikointi |
| [Kaupungin älyvalvonnan uhkamallinnus](<Uhkamallinnus_KaupunginÄlyvalvonta.pdf>) | Kaupungin älyvalvontajärjestelmä | Järjestelmärajaus, DFD, STRIDE, uhkalistaus, DREAD-arviointi ja mitigointi | Kattava uhkamallinnus, riskien priorisointi ja konkreettisten torjuntatoimenpiteiden ehdottaminen |

## Case X: älykäiden lukitusratkaisujen riskikartoitus

Case X kuvaa **Smartlock Oy:n** riskihallintaprosessia. Kohteena on liikkumisenhallintaa tukeva ekosysteemi, jossa älylukot, biometrinen tunnistaminen, mobiilisovellukset, tehdasympäristö ja pilvipalvelut ovat yhteydessä toisiinsa.

Työssä tunnistetaan keskeiset assetit ja niihin liittyvät kyberturvallisuusriskit. STRIDE-mallia sovelletaan uhkien luokitteluun, ja hyökkäyspuiden avulla kuvataan luvattoman etäkäytön ja asiakasdatan vuotamisen mahdollisia etenemispolkuja. Lopuksi riskeille määritetään evaluointi, omistajat, hallintatoimet ja jatkuvan seurannan käytännöt.

**Keskeiset työvaiheet**

- Kohteen ja ympäristön sekä riskienhallinnan rajauksen määrittely.
- Toimintaympäristön, järjestelmäkomponenttien ja keskeisten tietovarantojen kuvaus.
- STRIDE-pohjainen uhka-analyysi monikerroksiselle IoT- ja pilviympäristölle.
- Hyökkäyspuiden laatiminen kriittisille hyökkäysketjuille.
- Riskien arviointi vaikutuksen ja todennäköisyyden perusteella.
- Riskien käsittelyjen, vastuuorganisaatioiden ja jatkuvan seurannan suunnittelu.

## ISO/IEC 27001: kontrollien soveltuvuusarviointi

ISO 27001 -tehtävässä laaditaan **Statement of Applicability** -muotoinen kontrolliluettelo Finnairin toimintaan. Työ käy läpi Annex A:n organisatoriset, henkilöstöön liittyvät, fyysiset ja teknologiset kontrollit sekä arvioi niiden soveltuvuutta ja toteutustilaa.

Keskeisiä tarkasteltavia alueita ovat tietoturvapolitiikat, roolit ja vastuut, resurssien hallinta, henkilöstöturvallisuus, palvelinsuhteet, pilvipalvelut, tapausreaktiot, jatkuvuus, kryptografia, sovelluskehitys ja lokityö.

**Keskeiset työvaiheet**

- ISO/IEC 27001 -vaatimusten ja Annex A -kontrollien tunnistaminen.
- Kontrollien soveltuvuuden arviointi organisaation liiketoiminnan ja ympäristön perusteella.
- Nykyisten käytäntöjen vertailu kontrollien tavoitteisiin.
- Toteuttamaton tai puutteellinen kontrolli sekä siihen liittyvä riskitaso.

## Riskienhallinta pankkikontekstissa

Pohjolan pankin tehtävässä sovelletaan **ISO 31000:n** riskienhallintakehää sekä kolmen puolustuslinjan mallia. Raportti käsittelee luotto-, markkina-, operatiivisia, maineeseen ja kyberturvallisuuteen liittyviä riskejä sekä sääntelyvaatimuksia.

Työ kuvaa hallituksen, riskijohtajan, liiketoimintayksiköiden, compliance-toiminnon ja sisäisen tarkastuksen rooleja. Lisäksi se havainnollistaa, miten riskejä tunnistetaan, arvioidaan, käsitellään, raportoidaan ja seurataan läpi organisaation.

**Keskeiset työvaiheet**

- Riskikontekstin, säännösten ja vastuualueiden määrittely.
- Kolmen puolustuslinjan mallin soveltaminen pankkiympäristöön.
- Luotto-, markkina-, operatiivisen, maineen ja kyberturvallisuusriskien arviointi.
- Mitigointitoimien, vastuuhenkilöiden ja jatkuvan seurannan kuvaus.

## Kaupungin älyvalvonta: uhkamallinnus

Kaupunkityössä kaksi tehtävämuotoa muodostavat yhdessä kokonaisuuden: esityksessä rajataan kohdeympäristö ja kuvataan järjestelmän komponentit sekä tietovirta; laajemmassa raportissa tehdään STRIDE- ja DREAD-pohjainen uhkamallinnus.

Kohdejärjestelmä käsittää liikenne- ja valvontakameroita, ANPR-laitteistoa, kaupungin kuituverkon, valvomon työasemat, tietokanta- ja analytiikkapalvelut sekä pilvipalvelut. Järjestelmänä on julkisia alueita ja viranomaiskäyttöä palveleva älyvalvonta, joten saatavuuden, tietosuojan, lokitettavuuden ja luvattoman pääsyn riskit ovat keskeisiä.

**Keskeiset työvaiheet**

- Järjestelmän ja tiedon omistajien sekä luottamusrajojen määrittely.
- Fyysisten ja ohjelmistokomponenttien sekä ulkoisten rajapintojen luetteloiminen.
- DFD:n laatiminen ja tietovirtojen tarkastelu.
- STRIDE-luokitus kaikille tai keskeisille järjestelmäelementeille.
- DREAD-pohjainen uhkien priorisointi.
- Mitigointitoimenpiteiden jakaminen kriittisiin, korkean prioriteetin ja pitkän aikavälin toimiksi.
- Jatkuvan seurannan ja toistettavan uhkamallinnusprosessin huomioiminen.

## Työkalut ja menetelmät

- ISO/IEC 27001 ja Annex A -kontrollit
- ISO 31000 -riskienhallintakehikko
- Kolmen puolustuslinjan malli
- STRIDE-uhkamallinnus
- DREAD-uhkien priorisointi
- Hyökkäyspuut
- Data Flow Diagrams (DFD)
- Riskien evaluointi, käsittely, omistajuus ja seuranta
