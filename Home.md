# Näkymien tuottaminen Express-Handlebars-kirjatolla
Jotta palvelin osaa tuottaa Express-Handlebars-näkymät palvelin on alusettava käyttämään oikeita kirjastoja. Seuraavassa koodikatkelmassa on tyypilliset palvelimen asetukset. Esimerkissä sovellus on kirjoitettu tiedostoon `app.js`.

```js
// NODE.JS-POHJAINEN WEB-PALVELIN EXPRESS-KIRJASTOLLA TOTEUTETTUNA
// ===============================================================

// KIRJASTOT
// ---------

const express = require('express');
const {engine} = require('express-handlebars');

// Luodaan palvelin
const app = express();

// Määritellään TCP-portti, jota palvelin kuuntelee
// Se luetaan ympärisömuuttujasta PORT tai jos sitä ei ole käytetään porttia 8080
const PORT = process.env.PORT || 8080;

// Määritellään polut kansioihin
// Määritellään polku staattisten tiedostojen kansioon
app.use(express.static('public'));

// Määritellään polku sivujen näkymiin
app.set('views', './views');

// Tehdään palvelimen express-asetukset
app.engine('handlebars', engine());
app.set('view engine','handlebars');

```
Edellä kuvatun koodin jälkeen kirjoitetaan palvelimen varsinainen ohjelmakoodi, jonka ytimen muodostaa URL-reititys. Viimeisenä riveinä `app.js`-tiedostossa on palvelimen käynnistys ja mahdolliset lokitulostukset.

```js
app.listen(PORT)
console.log('Started server on port', PORT)
```

## URL-reititys

Seuraavassa esimerkissä on reitit koti- ja about-sivulle:

```js
// MÄÄRITELLÄÄN URL-REITIT
// -----------------------

// Kotisivu, so. URL pelkästään palvelimen osoite
app.get('/',(req, res) => {

    // Tämä on leikisti dynaamista dataa, joka on tullut tietokannasta
    let today = 'keskiviikko';
    let food = 'nakit ja muusi';

    // Mudostetaan JSON-objekti, joka voidaan lähettää sivulle korvaamaan {{}}-muuttujat

    let dataToSend = {
    'dayName': today,
    'menu': food
    };

    // Renderöidään kotisivu lähettämällä sinne data
    res.render('index', dataToSend);
});

// URL-reitti About-sivulle
app.get('/about',(req, res) => {
    // Simuloidaan dynaamista dataa
    let aboutData = {
        'team': 'TiVi20oa'
    };
    res.render('about', aboutData);

});

```
