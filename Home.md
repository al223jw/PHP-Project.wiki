Vision

Mitt projekt är en slags kalender som visar vecka för vecka. Den är döpt till Tacoday då idén kom ifrån hur jag och vännerna skulle bestämma vilken dag vi skulle ha tacos dag. I applikationen kan man gå in och boka en dag man tycker är bra och för att kunna boka måste man självklart logga in först, med ett användar ID som ges ut av Admin. När man bokat på en dag så ska man ju själkvklart kunna se det via en notifikation och denna kan man nu se där det nyligen stod Book. Man kan ju självklart bara boka ett event per dag. För att det inte ska ligga och släpa bokningar till nästa vecka så rensas databasen när en ny vecka kommer. 

Minimum krav:

- koden ska finnas tillgänglig på ett publikt repo.

- Applikationen ska finnas tillgänglig på en publik webbsida.

- Uppgiften är gjord individuellt

- Ingen kod är kopierad, man har arbetat ensam

- Inga bibliotek och utomstående kod har använts

- Ingen javascript har använts

- HTML följer webbstandarden

- Applikationen har en sida(Index.php)


Krav:

- Applikationen har ett logginsystem.

- Applikationen ska kunna registrera nya användare

- Applikationen ska kunna ta emot bokningar.

- Applikationen ska kunna visa bokningar. 

- Applikationen har felhantering.

- Applikationen ska rensa sin bokningsdatabas varje vecka.

- Applikationen är väl testad utöver testfallen


Testfall/Testmetod

Mina testfall har varit tester som kollat funktionaliteten på sidan, att dom olika knapparna fungerar m.m. och gör det dom ska vara det knappen är till för.

Testmetoden som jag har använt mig av har varit manuella tester allt eftersom fler funktioner blev tillagda i applikationen.

Exempel kan vara då jag rensar alla notifikations, då kan jag manuellt gå in och göra så att applikationen tror att det är ny vecka och då renars hela databasen.

Exempel på testfall:

Testcase
Requirement
Goal
Method of testing
Status
Datahandling
When a new week starts the sheme should clear all the notification and leav new space for new bookings.
Clears the scheme.
Changing the week from week 49 to 50.
The sheme has been cleard and ready for new bookings.




