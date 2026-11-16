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
 
Ennen kuin siirrytään itse Three.js:ään, tutustutaan kahteen työkaluun, joita nykyaikainen front end -kehitys käyttää lähes aina: **npm**:ään ja **Viteen**. Ne eivät liity 3D-grafiikkaan, mutta tulevat vastaan jokaisessa JavaScript-projektissa, joten niiden oppiminen kannattaa. **Mahdolliset koodiesimerkit on tehty sillä oletuksella, että käytössä on Vite**.

 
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

## 3. Käyttöönotto
 
Kaksi tapaa. Valitse sen mukaan, mitä haluat opetella.
 
### Tapa A: Import map + CDN (nopein aloitus, ei asennuksia)
 
Luo `index.html`:
 
```html
<!DOCTYPE html>
<html lang="fi">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Ensimmäinen Three.js-sivuni</title>
  <style>
    body { margin: 0; overflow: hidden; }
  </style>
 
  <!-- Kertoo selaimelle, mitä 'three' tarkoittaa -->
  <script type="importmap">
  {
    "imports": {
      "three": "https://cdn.jsdelivr.net/npm/three@0.187.0/build/three.module.js",
      "three/addons/": "https://cdn.jsdelivr.net/npm/three@0.187.0/examples/jsm/"
    }
  }
  </script>
</head>
<body>
  <script type="module" src="main.js"></script>
</body>
</html>
```
 
Huomioita:
- **Kiinnitä versio** (`@0.187.0`), älä käytä `@latest`. Kirjaston rajapinta muuttuu eri julkaisujen välillä, ja `@latest` voi rikkoa sivun yön yli. Tarkista tuorein versio osoitteesta <https://threejs.org/docs/#manual/en/introduction/Installation> ja päivitä numero.
- Kaikki Three.js:n osat (ydin ja `addons`) on ladattava **samasta versiosta ja samasta CDN:stä**. Muuten sivulle voi tulla kaksi kopiota kirjastosta ja syntyy outoja virheitä.
- Loppukavassa slash: `"three/addons/"` tarvitsee päättävän `/`-merkin.
- Sivu pitää avata **HTTP-palvelimen kautta** (`file://` ei toimi moduuleille). Esimerkiksi VS Coden Live Server tai `python -m http.server`.
- Ulkopuolinen CDN on riippuvuus: jos se on alhaalla, sivusi ei toimi. Oikeissa projekteissa suositaan tapaa B.

### Tapa B: npm + Vite (oikea projektityönkulku)
 
```bash
node --version                      # tarkista: 20.19+ tai 22.12+
npm create vite@latest threejs-harjoitus -- --template vanilla
cd threejs-harjoitus
npm install
npm install three
npm run dev
```
 
Tällöin `import * as THREE from 'three';` toimii suoraan, eikä import mapia tarvita. Vite hoitaa kehityspalvelimen ja tuotantobuildin (`npm run build`). Työkalut on esitelty tarkemmin osiossa 2.

---
 
## 4. Kolme peruspalaa
 
Jokainen Three.js-sovellus tarvitsee vähintään kolme asiaa:
 
1. **Scene** – kohtaus, jonka sisälle kaikki lisätään
2. **Camera** – mistä kohtausta katsotaan
3. **Renderer** – piirtää kamerasta nähtävän kuvan `<canvas>`-elementtiin
```js
import * as THREE from 'three';
 
// 1. Kohtaus
const scene = new THREE.Scene();
scene.background = new THREE.Color(0x202030);
 
// 2. Kamera (näkökenttä astetta, kuvasuhde, lähin ja kaukaisin piirrettävä etäisyys)
const camera = new THREE.PerspectiveCamera(
  75,
  window.innerWidth / window.innerHeight,
  0.1,
  100
);
camera.position.z = 5;
 
// 3. Renderöijä
const renderer = new THREE.WebGLRenderer({ antialias: true });
renderer.setSize(window.innerWidth, window.innerHeight);
renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
document.body.appendChild(renderer.domElement); // renderer luo <canvas>-elementin
```
 
Kuvan piirtäminen:
 
```js
renderer.render(scene, camera);
```
 
Tässä vaiheessa ruutu on vain taustavärin värinen, koska kohtauksessa ei ole mitään näkyvää.
 
---
 
## 5. Kappale = geometria + materiaali
 
Näkyvä kappale on **`Mesh`**, joka yhdistää kaksi asiaa:
 
- **Geometry**: muoto (verteksit, pinnat). Samaa tietoa, jota Blenderin Edit Modessa muokataan.
- **Material**: miltä pinta näyttää (väri, kiilto, karheus, tekstuuri).
Tehdään donitsi. Three.js:ssä se on valmis muoto nimeltä `TorusGeometry`:
 
```js
const geometry = new THREE.TorusGeometry(1, 0.4, 16, 48);
//                                        |   |   |   └ segmenttejä renkaan ympäri
//                                        |   |   └ segmenttejä putken ympäri
//                                        |   └ putken säde
//                                        └ renkaan säde
 
const material = new THREE.MeshStandardMaterial({
  color: 0xf5a3c7,
  roughness: 0.5,
  metalness: 0.0,
});
 
const donut = new THREE.Mesh(geometry, material);
scene.add(donut);
```
 
Mitään ei vieläkään näy, koska **`MeshStandardMaterial` tarvitsee valoa**. Ilman valoa se on musta.
 
> **Vertailu Blenderiin:** Blenderin *Torus*-primitiivin asetukset (Major/Minor Radius, Segments) vastaavat suoraan `TorusGeometry`:n parametreja. `MeshStandardMaterial` vastaa Blenderin *Principled BSDF* -shaderin perusominaisuuksia (väri, roughness, metalness).
 
### Yleisiä geometrioita
`BoxGeometry`, `SphereGeometry`, `PlaneGeometry`, `CylinderGeometry`, `ConeGeometry`, `TorusKnotGeometry`.
 
### Yleisiä materiaaleja
 
| Materiaali | Käyttö |
|---|---|
| `MeshBasicMaterial` | Ei reagoi valoon, litteä väri. Hyvä vianetsintään. |
| `MeshStandardMaterial` | Fysikaalinen materiaali (roughness/metalness). Hyvä oletus. |
| `MeshPhysicalMaterial` | Kuten Standard, lisäominaisuuksia (lakkapinta, lasi). |
| `MeshNormalMaterial` | Värjää pinnan normaalin suunnan mukaan. Kätevä testaukseen ilman valoja. |
 
---
 
## 6. Valot
 
```js
const ambient = new THREE.AmbientLight(0xffffff, 0.4);      // tasainen perusvalaistus
scene.add(ambient);
 
const sun = new THREE.DirectionalLight(0xffffff, 3);        // aurinkomainen, yhdensuuntainen
sun.position.set(3, 4, 5);
scene.add(sun);
```
 
Muita valotyyppejä: `PointLight` (hehkulamppu), `SpotLight` (kohdevalo), `HemisphereLight` (taivas/maa).
 
> Valojen intensiteettiarvot ovat nykyisin fysikaalisia. Vanhemmissa tutoriaaleissa arvot ovat usein aivan eri suuruusluokkaa, joten jos esimerkki näyttää liian tummalta tai ylivalottuneelta, säädä intensiteettiä.
 
---

## 7. Koordinaatisto ja muunnokset
 
Three.js käyttää oikeakätistä koordinaatistoa:
 
- **X** oikealle
- **Y** ylös
- **Z** kohti katsojaa

> **Muistutus Blenderistä:** Blenderissä **Z on ylös**, Three.js:ssä **Y on ylös**. glTF-vienti hoitaa muunnoksen automaattisesti, mutta ero kannattaa tietää.
 
Jokaisella kappaleella (`Object3D`) on kolme perusominaisuutta:
 
```js
donut.position.set(0, 1, 0);      // sijainti
donut.rotation.x = Math.PI / 4;   // kierto RADIAANEINA (ei asteina!)
donut.scale.set(2, 2, 2);         // skaalaus
```
 
Astemuunnos: `THREE.MathUtils.degToRad(45)`.
 
Kappaleet voi ryhmitellä: `Group` toimii kuin Blenderin *Empty* tai vanhempi–lapsi-suhde. Ryhmän siirtäminen siirtää kaikki sen lapset.
 
```js
const group = new THREE.Group();
group.add(donut);
group.add(sprinkle);
scene.add(group);
```
 
---
 
## 8. Animaatio
 
Staattinen kuva ei vielä innosta. Tarvitaan **animaatiosilmukka**, joka piirtää uuden kuvan jokaisella ruudunpäivityksellä (tyypillisesti 60 kertaa sekunnissa).
 
```js
let edellinenAika = 0;
 
function animate(aika) {                 // aika = millisekuntteja sivun latauksesta
  const delta = (aika - edellinenAika) / 1000;  // sekunteja edellisestä ruudusta
  edellinenAika = aika;
 
  donut.rotation.y += 1.0 * delta;       // 1 radiaania sekunnissa
  donut.rotation.x += 0.5 * delta;
 
  renderer.render(scene, camera);
}
 
renderer.setAnimationLoop(animate);
```
 
### Miksi `delta`?
Jos kierrät kappaletta vakiomäärän **per ruutu** (`rotation.y += 0.01`), se pyörii nopeammin 144 Hz:n näytöllä kuin 60 Hz:n näytöllä. Kun kerrot muutoksen **kuluneella ajalla**, nopeus on sama kaikilla laitteilla. Tätä sanotaan *frame-rate independence*, ja se on tärkeä periaate kaikessa pelikehityksessä.
 
> `renderer.setAnimationLoop` käyttää taustalla `requestAnimationFrame`-funktiota. Se pysäyttää piirtämisen automaattisesti, kun välilehti ei ole näkyvissä, joten akkua ei turhaan kulu.
 
---
 
## 9. Ikkunan koon muuttuminen
 
Ilman tätä kuva venyy, kun ikkunan kokoa muutetaan:
 
```js
window.addEventListener('resize', () => {
  camera.aspect = window.innerWidth / window.innerHeight;
  camera.updateProjectionMatrix();       // pakollinen, kun kameran asetuksia muutetaan
  renderer.setSize(window.innerWidth, window.innerHeight);
});
```
 
---
 
## 10. Kameran ohjaus: OrbitControls
 
Hiirellä kiertäminen, zoomaus ja panorointi onnistuu **addon-moduulilla**. Addonit eivät ole osa pääkirjastoa vaan erillisiä lisäosia:
 
```js
import { OrbitControls } from 'three/addons/controls/OrbitControls.js';
 
const controls = new OrbitControls(camera, renderer.domElement);
controls.enableDamping = true;           // pehmeämpi liike
 
// animaatiosilmukan sisällä:
controls.update();
```
 
---
 
## 11. Blender-donitsi verkkosivulle (glTF)
 
Tämä on kurssin kohokohta: oma Blender-malli omalle sivulle.
 
### Vienti Blenderistä

1. Varmista, että mallissa on materiaalit ja (halutessa) tekstuurit.
2. **File → Export → glTF 2.0 (.glb/.gltf)**
3. Valitse **glTF Binary (.glb)**: yksi tiedosto, helppo käsitellä.
4. Tallenna `donitsi.glb` projektisi kansioon (Vitessä `public/`-kansioon).

### Lataus Three.js:ssä
 
```js
import { GLTFLoader } from 'three/addons/loaders/GLTFLoader.js';
 
const loader = new GLTFLoader();
loader.load(
  'donitsi.glb',
  (gltf) => {
    scene.add(gltf.scene);               // onnistui
  },
  undefined,                             // latauksen edistyminen (valinnainen)
  (virhe) => {
    console.error('Mallin lataus epäonnistui:', virhe);
  }
);
```
 
### Jos malli ei näy
- Onko sivu avattu HTTP-palvelimen kautta (ei `file://`)?
- Katso selaimen konsoli ja Network-välilehti: löytyykö tiedosto (404)?
- Onko malli valtavan suuri tai pikkiriikkinen? Kokeile `gltf.scene.scale.setScalar(0.1)` tai siirrä kameraa kauemmas.
- Onko kohtauksessa valoja? Muuten `MeshStandardMaterial` on musta.
- Blenderin shader-nodet eivät kaikki siirry mukaan: glTF tukee vain Principled BSDF:n perusominaisuuksia.
---
 
## 12. Tekstuurit
 
```js
const loader = new THREE.TextureLoader();
const tekstuuri = loader.load('kuva.jpg');
tekstuuri.colorSpace = THREE.SRGBColorSpace;   // värikuville tärkeä, muuten värit näyttävät haalistuneilta
 
const materiaali = new THREE.MeshStandardMaterial({ map: tekstuuri });
```
 
---
 
## 13. Muisti ja siivous
 
3D-resurssit elävät **näytönohjaimen muistissa**, eikä JavaScriptin roskienkeruu vapauta sitä itsestään. Jos luot ja poistat kappaleita jatkuvasti (esim. pelissä), vapauta ne käsin:
 
```js
mesh.geometry.dispose();
mesh.material.dispose();
scene.remove(mesh);
```
 
Tämä on vähän samaa kuin muistinhallinta C/C++:ssa. Pienessä harjoituksessa sillä ei ole väliä, mutta pidemmässä sovelluksessa muistivuoto kaataa välilehden.
 
---
 
## 14. Yleisimmät virheet
 
| Oire | Todennäköinen syy |
|---|---|
| Musta ruutu, ei virheitä | Kamera on kappaleen sisällä tai väärässä suunnassa; `camera.position.z` on 0 |
| Kappale on musta | Ei valoja, ja materiaali on `MeshStandardMaterial` |
| `Failed to resolve module specifier "three"` | Import map puuttuu tai se on `<script type="module">`-lohkon jälkeen |
| `Access to script blocked by CORS` / moduulit eivät lataudu | Sivu avattu `file://`-osoitteella |
| Kuva venyy | Resize-käsittelijä puuttuu tai `updateProjectionMatrix()` unohtui |
| Kappale pyörii eri nopeudella eri koneilla | Käytetty kiinteää kulmaa per ruutu `delta`-ajan sijaan |
| Kaksi `THREE`-instanssia -varoitus | Addonit ja ydin ladattu eri versioista/lähteistä |
| Värit haaleita | `colorSpace` asettamatta tekstuureille |
 
Hyvä vianetsintävinkki: vaihda hetkeksi materiaaliksi `MeshNormalMaterial`. Jos kappale ilmestyy näkyviin, ongelma on valoissa tai materiaalissa. Jos ei, ongelma on kamerassa tai sijainnissa.
 
---


## Sivustoja, jotka on tehty Three.js:llä

- [Bruno Simon](https://www.bruno-simon.com/)
- [Jovani Reyes MC Portfolio](https://www.jreyes-mc-portfolio.com/)
- [SMSY-Gen02](https://samsy.ninja/)