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