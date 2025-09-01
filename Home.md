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
Palvelimen voi käynnistää komennolla `node app.js` ja sammuttaa konsolista `ctrl`+ `c`. Jos koodiin tehdään runsaasti muutoksia käynnistäminen ja sammuttaminen muuttuu vaivalloiseksi. `Nodemon` on työkalu, joka mahdollistaa sivujen päivittymisen aina, kun pääohjelman `app.js` muutokset tallennetaan. Nodemon asennetaan yleensä ns. globaalisti, jolloin se toimii kaikissa paikallisissa repositorioissa. Asennus tehdään komennolla `npm install -g nodemon`. Jos Visual Studio Code ilmoittaa, ettei komentoa löydy, syynä on se, että ohjelma puuttuu Windowsin `PATH`-määrityksestä. Asennuksen polku selviää seuraavalla komennolla: `npm config get prefix`. Komennon tuloste kertoo, minne nodemon on asennettu. Tämä lisätään koneen ympäristömuuttujiin.

<img width="618" height="587" alt="image" src="https://github.com/user-attachments/assets/4d5342ca-5b6b-49e0-a340-817284b1b746" />
