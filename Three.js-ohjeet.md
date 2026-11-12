# Three.js:n perusteet
 
## 1. Mikä Three.js on?
 
**Three.js** on JavaScript-kirjasto, jolla 3D-grafiikkaa piirretään selaimessa. Se on avoimen lähdekoodin projekti ja yksi suosituimmista web-3D-kirjastoista.
 
Selain osaa piirtää 3D-grafiikkaa näytönohjaimella **WebGL**- (ja uudemmin **WebGPU**-) rajapinnan kautta. Pelkällä WebGL:llä yksinkertaisen kolmion piirtäminen vaatii noin sata riviä matalan tason koodia. Three.js piilottaa tämän monimutkaisuuden ja antaa tilalle selkeät oliot: kamera, valo, kappale, materiaali.
 
Vertaus verkkosivuihin:
 
| Verkkosivut | Three.js |
|---|---|
| HTML-dokumentti | `Scene` (kohtaus) |
| Selainikkuna | `Camera` + `Renderer` |
| HTML-elementti | `Mesh` (kappale) |
| CSS-tyylit | `Material` (materiaali) |
| Elementin muoto | `Geometry` (muoto) |
 
### Mihin sitä käytetään?
- Tuote- ja mallinäkymät verkkokaupoissa (esim. kenkä, jota voi pyörittää)
- Interaktiiviset esittelysivut, portfoliot, datavisualisoinnit
- Selainpelit ja -demot, AR/VR (WebXR)
- Karttojen ja arkkitehtuurin 3D-näkymät
### Yhteys Blenderiin
Blenderissä rakennetaan 3D-malli ja katsotaan sitä Blenderin omalla renderöijällä. Three.js on **ajonaikainen** tapa näyttää 3D-sisältöä verkkosivulla, jossa käyttäjä voi vuorovaikuttaa sen kanssa. Käytännön työnkulku on usein: **mallinnus Blenderissä → vienti glTF-muodossa → lataus Three.js:llä**. Oma donitsi pääsee siis lopuksi pyörimään omalle verkkosivulle.
 
---

## 2. Työkalut: npm ja Vite
 
Ennen kuin siirrytään itse Three.js:ään, tutustutaan kahteen työkaluun, joita nykyaikainen front end -kehitys käyttää lähes aina: **npm**:ään ja **Viteen**. Ne eivät liity 3D-grafiikkaan, mutta tulevat vastaan jokaisessa JavaScript-projektissa, joten niiden oppiminen kannattaa.

 
### 2.1 npm
 
**npm** (*Node Package Manager*) on JavaScript-ekosysteemin paketinhallinta. Se asentuu Node.js:n mukana. Sillä on kaksi tehtävää:
 
1. **Rekisteri (registry):** valtava verkossa oleva kokoelma valmiita JavaScript-paketteja (kirjastoja ja työkaluja), kuten `three`, `vite` ja `chalk`.
2. **Komentorivityökalu (`npm`):** lataa paketit koneellesi, pitää kirjaa siitä, mitä projekti tarvitsee, ja ajaa projektin skriptejä.
Vertaus: pip Pythonissa, NuGet C#:ssa, Maven/Gradle Javassa.
 
#### Projektin tärkeät tiedostot
 
| Tiedosto / kansio | Mitä se on | Versionhallintaan? |
|---|---|---|
| `package.json` | Projektin kuvaus: nimi, skriptit, riippuvuudet | Kyllä |
| `package-lock.json` | Lukitsee tarkalleen, mitkä versiot asennettiin (myös riippuvuuksien riippuvuudet) | **Kyllä** |
| `node_modules/` | Ladatut paketit. Voi olla tuhansia tiedostoja. | **Ei** (lisää `.gitignore`en) |
 
Esimerkki `package.json`-tiedostosta Vite-projektissa:
 
```json
{
  "name": "threejs-harjoitus",
  "private": true,
  "version": "0.0.0",
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview"
  },
  "dependencies": {
    "three": "^0.187.0"
  },
  "devDependencies": {
    "vite": "^8.0.0"
  }
}
```
 
- `dependencies`: tarvitaan, kun sovellus ajetaan (`three`).
- `devDependencies`: tarvitaan vain kehityksessä ja buildissa (`vite`).
- `scripts`: omat lyhennekomennot. `npm run dev` ajaa `vite`-komennon.
- `^0.187.0`: *semver*-versioalue. `^` sallii päivitykset tiettyyn rajaan asti. Tarkka versio on kuitenkin aina `package-lock.json`issa.
#### Peruskomennot
 
| Komento | Mitä se tekee |
|---|---|
| `npm install` | Asentaa kaikki `package.json`in riippuvuudet (päivittää tarvittaessa lukitustiedoston) |
| `npm ci` | Asentaa **täsmälleen** lukitustiedoston mukaiset versiot. Tarkoitettu CI:hin ja toistettaviin asennuksiin. |
| `npm install three` | Lisää paketin projektiin (`dependencies`) |
| `npm install -D vite` | Lisää kehitysaikaisen paketin (`devDependencies`) |
| `npm run dev` | Ajaa `scripts`-kohdan `dev`-skriptin |
| `npm audit` | Tarkistaa tunnettuja haavoittuvuuksia riippuvuuksista |
| `npm ls` | Näyttää asennetut paketit ja riippuvuuspuun |
| `npx <komento>` | Ajaa paketin komennon asentamatta sitä pysyvästi |
 
> **Muista:** Kun asennat yhden paketin, saat usein kymmeniä tai satoja *epäsuoria* riippuvuuksia. Tämä on npm-ekosysteemin vahvuus (ei tarvitse keksiä pyörää uudelleen) ja samalla sen suurin turvallisuushaaste (ks. 2.4).
 
### 2.2 Vite
 
**Vite** (ranskaksi "nopea", ääntyy suunnilleen *viit*) on front end -työkalu, joka tekee kaksi asiaa:
 
1. **Kehityspalvelin:** käynnistää paikallisen palvelimen (oletuksena <http://localhost:5173>), joka päivittää selaimen muutokset lähes heti tallennuksen jälkeen (*Hot Module Replacement*, HMR). Ei tarvitse painaa F5:ttä.
2. **Tuotantobuild:** paketoi, pienentää ja optimoi koodin julkaisua varten `dist/`-kansioon (`npm run build`).
#### Miksi sitä tarvitaan, kun tavallinen HTML + `<script type="module">` toimii?
 
- **Paketit toimivat suoraan:** `import * as THREE from 'three'` toimii ilman import mapia ja CDN-osoitteita, koska Vite osaa etsiä paketin `node_modules`ista. Se hoitaa myös `three/addons/...`-polut.
- **Ei `file://`-ongelmaa:** kehityspalvelin tarjoaa sivun HTTP:llä.
- **Nopea palaute:** muutos näkyy selaimessa heti.
- **Optimoitu julkaisu:** build yhdistää tiedostot, poistaa käyttämättömän koodin (*tree-shaking*), pienentää ne ja lisää tiedostonimiin hajautusarvon (välimuistin hallinta).
- **Pohja muille työkaluille:** Vite on pohjana monelle frameworkille (React, Vue, Svelte ym.), ja sama työnkulku toimii niissä.
Vite on kehittyvä projekti. Uusimmassa pääversiossa (8) buildin taustalla toimii Rolldown-niminen paketoija. Käyttäjälle komennot ovat silti samat. Vite vaatii Node.js:n version **20.19+ tai 22.12+**, joten tarkista `node --version` ennen kuin aloitat.
 
#### Projektin luominen
 
```bash
node --version                      # tarkista: 20.19+ tai 22.12+
npm create vite@latest threejs-harjoitus -- --template vanilla
cd threejs-harjoitus
npm install
npm install three
npm run dev
```
 
Avaa terminaalin näyttämä osoite (tyypillisesti `http://localhost:5173`).
 
Syntyvä rakenne:
 
```
threejs-harjoitus/
├── index.html          ← sivun runko, Vite käyttää tätä aloituspisteenä
├── package.json
├── package-lock.json
├── public/             ← tiedostot, jotka kopioidaan sellaisenaan (esim. .glb-mallit)
└── src/
    └── main.js         ← oma koodisi
```
 
`index.html`issa ladataan oma skripti moduulina:
 
```html
<script type="module" src="/src/main.js"></script>
```
 
Ja `main.js`ssä aloitat suoraan:
 
```js
import * as THREE from 'three';
import { OrbitControls } from 'three/addons/controls/OrbitControls.js';
```
 
#### Viten komennot
 
| Komento | Tarkoitus |
|---|---|
| `npm run dev` | Kehityspalvelin (HMR) |
| `npm run build` | Tuotantobuild kansioon `dist/` |
| `npm run preview` | Esikatselu paikallisesti buildatusta versiosta |
 
> **Huomio malleista:** `public/`-kansiossa olevat tiedostot (esim. `donitsi.glb`) haetaan polulla, joka alkaa juuresta: `loader.load('/donitsi.glb', ...)`.
 
### 2.3 Miksi nämä kannattaa ottaa haltuun?
 
- **Alan standardityökalut.** Lähes jokainen front end- tai full stack -työpaikka käyttää npm:ää (tai sen lähisukulaisia kuten pnpm ja yarn) ja Viten kaltaista build-työkalua. Työpaikkailmoituksissa ja projektien README-tiedostoissa asennusohje alkaa useimmiten sanoilla `npm install`.
- **Toistettavuus.** `package.json` ja lukitustiedosto kertovat, mitä projekti tarvitsee. Toinen kehittäjä (tai sinä kuukauden päästä toisella koneella) saa saman ympäristön yhdellä komennolla.
- **Ei kopioida kirjastoja käsin.** Ei enää "lataa zip, pura, kopioi `lib/`-kansioon".
- **Hallittu päivittäminen.** Versiot ovat näkyvissä, ja haavoittuvuudet voi tarkistaa (`npm audit`).
- **Nopeampi kehitys.** Kehityspalvelin ja HMR säästävät paljon aikaa.
- **Julkaisukelpoinen tulos.** Build tuottaa pienen ja optimoidun paketin, jonka voi viedä mille tahansa staattiselle palvelimelle.
- **Siirrettävä osaaminen.** Samat taidot toimivat Reactissa, Vuessa, Node.js-palvelimissa ja testauksessa.
- **Oma portfolio.** Kun hallitset työkalut, voit rakentaa ja julkaista omia projekteja (esim. GitHub Pages, Netlify).

### 2.4 Turvallisuus: pitääkö npm:ää pelätä?
 
**Lyhyt vastaus: ei, mutta pitää käyttää järjellä.**
 
npm on maailman suurin ohjelmistorekisteri, ja sitä käyttävät miljoonat kehittäjät ja suuret yritykset päivittäin. Sen käyttö on täysin normaalia ja välttämätöntä alalla. **Mutta** suosio tekee siitä myös houkuttelevan kohteen hyökkääjille. Siksi on hyvä tietää, mistä riskit tulevat ja miten ne hallitaan. Se on parempi kuin joko pelko tai sinisilmäisyys.
 
#### Mistä riskit tulevat?
 
Riski ei yleensä ole npm-komentorivityökalussa itsessään. Riski on **toimitusketjussa** (*supply chain*): käytät paketteja, jotka ovat muiden ihmisten tekemiä, ja ne taas käyttävät muiden tekemiä paketteja. Jos jonkun paketin ylläpitäjän tunnukset joutuvat vääriin käsiin, hyökkääjä voi julkaista paketista haitallisen version, ja se leviää kaikille, jotka päivittävät tai asentavat sen.
 
#### Tapauksia (tilanne marraskuu 2026)
 
| Aika | Tapaus | Mitä tapahtui |
|---|---|---|
| Syyskuu 2025 | **chalk / debug** | Ylläpitäjä huijattiin tietojenkalastelusähköpostilla (viesti esiintyi npm-tukena). Haitalliset versiot olivat tarjolla noin kaksi tuntia ennen kuin ne havaittiin ja poistettiin. |
| Syyskuu 2025 | **Shai-Hulud** | Itseään levittävä mato: haitallinen koodi etsi koneelta salaisuuksia ja npm-tunnuksia ja käytti niitä seuraavien pakettien saastuttamiseen. Saastui satoja paketteja. |
| Maaliskuu 2026 | **axios** | Suosittuun axios-pakettiin julkaistiin kaksi takaoviversiota. Google yhdisti hyökkäyksen pohjoiskorealaiseen UNC1069-ryhmään, joka oli huijannut ylläpitäjää väärällä videopuhelulla. |
| Elo 2026 | **Shai-Hulud -tyyppinen aalto** | Varastetuilla kehittäjätunnuksilla julkaistiin haitallisia versioita yli 400 pakettiin. |
 
Yhteinen piirre on se, että **hyökkäys alkoi lähes aina ylläpitäjän tunnuksen varastamisesta tai huijaamisesta**, ei niinkään npm-työkalun ohjelmointivirheestä. Haitalliset versiot myös huomataan ja poistetaan: esimerkiksi chalk- ja debug-versiot ehdittiin poistaa noin kahdessa tunnissa. Se ei silti auta niitä, jotka ehtivät asentaa version tuona aikana.
 
> **Rehellinen yhteenveto:** npm on turvallinen käyttää samassa mielessä kuin verkkopankki tai sähköposti: se on laajasti käytetty ja jatkuvasti valvottu, mutta siihen kohdistuu jatkuvasti hyökkäyksiä, ja käyttäjän omat tavat vaikuttavat paljon lopputulokseen. Vuonna 2026 hyökkäyksiä on ollut poikkeuksellisen paljon, ja siksi tämä osio on mukana.
 
#### Entä Vite?
 
Viten kehityspalvelimessa on ollut useita haavoittuvuuksia, jotka koskevat `server.fs.deny`-asetusta. Sen tarkoitus on estää arkaluontoisten tiedostojen (esim. `.env`, avaintiedostot) palvelemista kehityspalvelimelta. Ne ovat tyypillisesti vaatineet, että kehityspalvelin on **avattu verkkoon** (`--host`-valitsin tai `server.host`-asetus). Oletuksena palvelin kuuntelee vain omalla koneellasi (`localhost`). Haavoittuvuuksia on korjattu päivityksillä (esimerkiksi versioissa 6.4.2, 7.3.2 ja 8.0.5 korjattiin yksi kyselyparametreihin liittyvä ohitus), ja uusia on löytynyt myöhemminkin, esimerkiksi Windows-spesifinen CVE-2026-53571.
 
Tästä opitaan kaksi asiaa:
1. Kaikessa ohjelmistossa löytyy haavoittuvuuksia. Tärkeintä on, että projektilla on aktiivinen ylläpito ja että **päivität** työkalut.
2. Oletusasetukset ovat tärkeitä. Älä avaa kehityspalvelinta koulun tai kahvilan verkkoon (`--host`) ilman syytä.

#### Hyvät tavat: miten npm:ää käytetään turvallisemmin
 
1. **Commitoi `package-lock.json`** ja käytä sitä: asenna `npm ci`-komennolla, kun haluat täsmälleen samat versiot kuin lukitustiedostossa. Silloin uusi haitallinen versio ei hiivi mukaan huomaamatta.
2. **Älä asenna sokkona.** Tarkista paketin nimi (kirjoitusvirheet, väärennetyt kopiot, eli *typosquatting*), viikkolataukset, ylläpitäjä ja repositorio. Älä kopioi `npm install`-komentoja satunnaisista tutoriaaleista ajattelematta.
3. **Pidä riippuvuudet vähäisinä.** Jokainen paketti on lisää luotettavaa koodia. Jos tarvitset kymmenen riviä koodia, kirjoita ne itse.
4. **Harkitse `--ignore-scripts`-valitsinta** (`npm install --ignore-scripts`). Monet hyökkäykset ovat ajaneet koodia pakettien asennusskriptien (`postinstall`) kautta. Valitsin estää niiden ajon. Joskus paketti tarvitsee skriptin toimiakseen, joten se ei sovi aina.
5. **Aja `npm audit` ja päivitä säännöllisesti.** Haavoittuvuuksien korjaukset tulevat päivityksinä. Päivitä kuitenkin harkiten ja lue muutokset. Älä päivitä kaikkea sokkona viime hetkellä.
6. **Suojaa omat tunnuksesi.** Jos julkaiset paketteja tai käytät GitHubia, ota käyttöön kaksivaiheinen tunnistautuminen ja ole varovainen sähköpostien kanssa, jotka pyytävät kirjautumaan tai nollaamaan tunnukset. Juuri näin chalk- ja axios-ylläpitäjät huijattiin.
7. **Älä pidä salaisuuksia (API-avaimia, tokeneita) koodissa tai `.env`-tiedostossa, joka on commitattu.** Haitalliset paketit etsivät juuri näitä.
8. **Pidä kehityspalvelin `localhostissa`.** Käytä `--host`-valitsinta vain tarkoituksella.
9. **Tarkista Node.js:n ja Viten versiot** ja pidä ne tuettuina.
 
---

## Sivustoja, jotka on tehty Three.js:llä

- [Bruno Simon](https://www.bruno-simon.com/)
- [Jovani Reyes MC Portfolio](https://www.jreyes-mc-portfolio.com/)
- [SMSY-Gen02](https://samsy.ninja/)