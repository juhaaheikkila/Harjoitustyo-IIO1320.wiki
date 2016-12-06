Muistiotositteet-tietokannan toteutus ASP.NET:llä.

Tiedot tallennetaan xml-tiedostoihin. Tämä .net-mäki olisi ollut vielä paljon jyrkempi, jos (my)sql-kantaa olisi käytetty.

Projektissa käytössä olevat extensions-lisäosat:
* bootstrap
* bootstap.less
* bootstrap.v3.datetimepicker
* jQuery
* Moments.js


Yhteinen masterpage: 0.Site.Master
* layout
* yhteiset toiminnot


Etusivu: 1. Index etusivu, infoa päänavikointi


Sivut 2.Users.aspx-, 3.Companies.aspx-, 4.Log-, 5.Vat codes- ja 9.JE -lomakkeilla:
Omat osiot
* tietojen syöttö/käsittely
* listaukset (näkymät)

*Sovelluksen käyttäjätunnus on nyt kovakoodattuna web.confgig-tiedostossa. Vastaavalla käyttäjätunnuksella pitää löytyä käyttäjä myös users.xml tiedostosta.*

