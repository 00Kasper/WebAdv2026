# JavaScript Beginner’s Series – Video Notes

## 0
Ekassa videossa kerrottaan minkälainen kurssi kyseessä.
## Video 1
JavaScript on ohjelmointikieli.
Sitä käytetään tekemään verkkosivuista funktionaalisia (esim. painikkeet ja lomakkeet).

## Video 2
JavaScriptiä ajetaan selaimessa, kun käyttäjä klikkaa painiketta tai täyttää lomakkeen.
Palvelimella JavaScriptiä käytetään esimerkiksi tietojen käsittelyyn ja tallentamiseen Node.js avulla

## Video 3
Visual Studio code on rakennettu JavaScriptillä. Eslint, es6 ja prettier hyviä extensioneita.

## Video 4
Nvm on versio manageri node.js.

## Video 5
console.log tulostaa tekstin tai muuttujan arvon konsoliin.
Sitä käytetään esim testaamiseen ja virheiden etsimiseen jotta nähdään mitä koodi tekee

## Video 6
// Tämä on yksi kommentti

/*
Tämä on
useamman rivin kommentti
*/

## Video 7
Hyvät kommentit tekevät koodista helpommin luettavaa
Liikaa kommentteja ei tarvita. vain tärkeisiin kohtiin

## Video 8
JavaScriptissä muuttuja määritellään esimerkiksi sanoilla let, const tai var

## Video 9
let- ja const-muuttujat toimivat vain aaltosulkeiden { } sisällä. let-muuttujaa voi muuttaa myöhemmin, const-muuttujan arvoa ei voi muuttaa, ja var on vanhempi tapa, jota käytetään harvemmin.

## Video 10
String concatenation tarkoittaa kahden tai useamman tekstin yhdistämistä yhdeksi tekstiksi.
JavaScriptissä se tehdään yleensä +-operaattorilla, ja tuloksena syntyy uusi merkkijono

## Video 11
let firstName = "Kasper";
let greeting = "Hei " + firstName;

console.log(greeting);


## Video 12
Template literals ovat tapa kirjoittaa tekstiä helpommin JavaScriptissä.
Niissä käytetään ` ja muuttujat lisätään muotoon ${}

## Video 13
let name = "Kasper";
let message = `Hei ${name}, tervetuloa!`;

console.log(message);


## Video 14
JavaScriptissä yleisiä datatyyppejä ovat string, number, boolean, array ja object.

## Video 15 
typeof kertoo arvon tyypin,
instanceof kertoo, mihin luokkaan olio kuuluu.

## Video 16
Voi tehdä peruslaskuja, yhteen-, vähennys-, kerto- ja jakolaskuja.
 Math- olion avulla voi laskea esim neliöjuuria, pyöristyksiä ja satunnaislukuja.

## Video 17
let a = 10;
let b = 3;

console.log(a + b);  // yhteenlasku
console.log(a * b);  // kertolasku
console.log(Math.round(4.7)); // pyöristys

## Video 18
 
 Number(), parseInt() ja parseFloat() -funktiot
## Video 19
Tekstiä voidaan muuttaa numeroiksi JavaScriptissä. Tämä on hyödyllistä esim user syötteen käsittelyssä

## Video 20
try, catch ja finally -lohkoja käytetään virheiden käsittelyyn

## Video 21
try-osassa ajetaan koodi
catch ottaa virheen kiinni, jos sellainen tapahtuu
finally suoritetaan aina, tapahtuiko virhe tai ei

## Video 22
JavaScriptissä päivämääriä käsitellään Date oliolla.
Sen avulla voidaa hakea nykynen päivämäärä ja aika tai tiettyjä päivämääriä.

## Video 23
let date = new Date();
Luo uuden päivämäärä olion, jossa on nykyinen päivä ja aika.

date.setMonth(5);
Asettaa kuukaudeksi kesäkuun. (Kuukaudet alkavat 0.)

## Video 24
Boolean true tai false.
If-lauseita käytetään tekemään päätöksiä sen perusteella, onko ehto tosi vai epätosi.

## Video 25
let isLoggedIn = true;

if (isLoggedIn) {
  console.log("Käyttäjä on kirjautunut sisään");
} else {
  console.log("Käyttäjä ei ole kirjautunut sisään");
}
## Video 26
switch
Käytetään, kun halutaan verrata yhtä arvoa moneen eri vaihtoehtoon.
case
Yksi mahdollinen arvo, jota verrataan switchissä.
break
Lopettaa switchin suorittamisen, ettei seuraavat caset ajaudu mukaan.
default
Suoritetaan, jos mikään case ei täsmää.
&& (ja)
Molempien ehtojen täytyy olla totta.
|| (tai)
Riittää, että toinen ehto on totta.
! (ei)
Kääntää totuusarvon vastakohdaksi.
## Video 27
let hasTicket = true;
let hasID = false;

if (hasTicket && hasID) {
  console.log("Pääsy sallittu");
} else {
  console.log("Pääsy estetty");
}
## Video 28
Array on lista, johon voidaan tallentaa useita arvoja samaan muuttujaan.
array luodaan  [], ja arvot erotetaan pilkull.

## Video 29
let numbers = [1, 2, 3];

// lisätään arvo loppuun
numbers.push(4);

// poistetaan viimeinen arvo
numbers.pop();

console.log(numbers);

## Video 30
Populating arrays tarkoittaa arrayn täyttämistä arvoilla.
Arvoja voidaan lisätä suoraan luodessa tai myöhemmin esimerkiksi push- tai unshift-metodeilla.
## Video 31
let colors = [];

// lisätään arvoja arrayhin
colors.push("punainen");
colors.push("sininen");
colors.push("vihreä");

console.log(colors);

## Video 32
push() – lisää arvon loppuun

pop() – poistaa viimeisen

shift() – poistaa ensimmäisen

unshift() – lisää alkuun

map() – muokkaa arvoja

filter() – suodattaa arvoja

## Video 33
let numbers = [1, 2, 3, 4];

// lisää loppuun
numbers.push(5);

// poistaa viimeisen
numbers.pop();

// muokkaa arvoja
let doubled = numbers.map(n => n * 2);

// suodattaa arvot
let bigNumbers = numbers.filter(n => n > 2);

console.log(numbers);
console.log(doubled);
console.log(bigNumbers);


## Video 34
or  toistaa koodia tietyn määrän

while toistaa niin kauan kuin ehto on tosi

foreach  käy arrayn arvot läpi

## Video 35
// for-loop
for (let i = 1; i <= 3; i++) {
  console.log("Luku:", i);
}

// while-loop
let count = 0;
while (count < 3) {
  console.log("Count:", count);
  count++;
}

## Video 36
Funktio on koodi jota voidaan käyttää uudelleen.
Se suoritetaan kun funktiota kutsutaan.

## Video 37
function sayHello() {
  console.log("Hei!");
}

sayHello();

## Video 38
Anonyymi funktio on funktio, jolla ei ole nimeä.
Sitä käytetään usein lyhyissä toiminnoissa

Arrow-funktio on lyhyempi tapa kirjoittaa funktio.
Se käyttää =>-syntaksia ja tekee koodista selkeämpää.

## Video 39
// Anonyymi funktio
setTimeout(function () {
  console.log("Hei");
}, 1000);

// Arrow-funktio
setTimeout(() => {
  console.log("Moi");
}, 1000);


## Video 40
JSON (JavaScript Object Notation) on teksti tiedostomuoto jota käytetään tiedon siirtämiseen.
Sitä käytetään usein, kun tietoa lähetetään palvelimen ja selaimen välillä.

## Video 41
let user = {
  name: "Kasper",
  age: 22
};

let jsonText = JSON.stringify(user);
console.log(jsonText);

let parsedUser = JSON.parse(jsonText);
console.log(parsedUser);


## Video 42
Objekti on kokoelma avain–arvo-pareja, joilla kuvataan jotakin asiaa.
Objekteja käytetään esimerkiksi käyttäjän tai tuotteen tietojen tallentamiseen

## Video 43
let person = {
  name: "Kasper",
  age: 22,
  greet: function () {
    console.log("Hei!");
  }
};

console.log(person.name);
person.greet();


## Video 44
Promise edustaa arvoa, joka saadaan myöhemmin.
Sitä käytetään pitkäkestoisissa operaatioissa, kuten datan hakemisessa palvelimelta, jotta ohjelma ei pysähdy odottamaan.

## Video 45
let promise = new Promise((resolve, reject) => {
  setTimeout(() => {
    resolve("Valmis!");
  }, 2000);
});

promise.then(result => {
  console.log(result);
});


## Video 46
async/await tekee promisejen käytöstä helpompaa ja selkeämpää.
Sen avulla koodi on helpompi lukea ja ymmärtää, vaikka taustalla tapahtuu asioita myöhemmin.

## Video 47
async function loadData() {
  let result = await fetchData();
  console.log(result);
}

function fetchData() {
  return new Promise(resolve => {
    setTimeout(() => {
      resolve("Data ladattu");
    }, 2000);
  });
}

loadData();


## Video 48
Package management tarkoittaa kirjastojen ja työkalujen asentamista ja hallintaa projektissa.
JavaScriptissä siihen käytetään usein npm tai yarn.

## Video 49
# alustetaan projekti
npm init -y

# asennetaan paketti
npm install lodash
Write your notes here.

## Video 50
Seuraava steppi on tehdä oikeita projekteja.




