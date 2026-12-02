# Acceptanstest för CityBike

## US1 Registrera konto

Scenario: Vuxen kund med giltig e-post registrerar ett konto
  Given dagens datum är 2026-12-02
  And en person född 1995-06-15 fyller i registreringsformuläret med e-post anna.svensson@example.se
  When personen skickar formuläret
  Then skapas ett konto för anna.svensson@example.se
  And visas meddelandet "Ditt konto är skapat"

Spårbarhet: US1
Nivå om det automatiseras: enhetstest

Scenario: Person under 18 år nekas konto
  Given dagens datum är 2026-12-02
  And en person född 2009-12-03 fyller i registreringsformuläret med e-post elev@example.se
  When personen skickar formuläret
  Then skapas inget konto för elev@example.se
  And visas meddelandet "Du måste vara minst 18 år"

Spårbarhet: US1
Nivå om det automatiseras: enhetstest

Scenario: Ogiltig e-postadress nekas vid registrering
  Given dagens datum är 2026-12-02
  And en person född 1990-01-10 fyller i registreringsformuläret med e-post anna@
  When personen skickar formuläret
  Then skapas inget konto för anna@
  And visas meddelandet "Ogiltig e-postadress"

Spårbarhet: US1
Nivå om det automatiseras: enhetstest

## US2 Boka och låsa upp

Scenario: Ledig cykel bokas och låses upp
  Given kunden har ett aktivt konto utan pågående bokning
  And cykel 12 har status Available
  When kunden bokar cykel 12
  Then får cykel 12 status Booked
  And skickas en upplåsningssignal till cykel 12

Spårbarhet: US2, B1
Nivå om det automatiseras: integrationstest

Scenario: Redan bokad cykel kan inte bokas igen
  Given cykel 12 har status Booked
  When kunden försöker boka cykel 12
  Then visas meddelandet "Cykeln är inte ledig"
  And ingen upplåsning skickas

Spårbarhet: US2, B3
Nivå om det automatiseras: enhetstest

## US3 Se priset

Scenario: Avslutad resa med känd längd ger rätt pris
  Given kunden har avslutat en resa med cykel 12 som varade i 10 minuter
  And gällande prisregler ger 25 kr för en 10-minutersresa
  When kunden öppnar resans prisvy
  Then visas priset 25 kr

Spårbarhet: US3, P1
Nivå om det automatiseras: enhetstest

Scenario: Gränsfall vid 61 sekunders restid ger rätt pris
  Given kunden har avslutat en resa med cykel 12 som varade i 61 sekunder
  And gällande prisregler debiterar 61 sekunder enligt prisreglerna
  When kunden öppnar resans prisvy
  Then visas priset som motsvarar 61 sekunder enligt reglerna

Spårbarhet: US3, P2
Nivå om det automatiseras: enhetstest

## US4 Få kvitto

Scenario: Student får 10 procent rabatt på kvittot
  Given en kund med verifierad studentstatus och e-post student@example.se har en resa på 100 kr i 15 minuter
  When resan avslutas och kvittot skapas
  Then visar kvittot tiden 15 minuter, ordinarie pris 100 kr, rabatten 10 kr och beloppet att betala 90 kr
  And skickas kvittot till student@example.se

Spårbarhet: US4
Nivå om det automatiseras: enhetstest

Scenario: Inget kvitto skickas vid ogiltig e-postadress
  Given en kund med ogiltig e-postadressen anna@ har slutfört en resa på 50 kr i 8 minuter
  When resan avslutas och kvittohanteringen körs
  Then skickas inget e-postkvitto
  And visas meddelandet "Kvitto kunde inte skickas på grund av ogiltig e-postadress"

Spårbarhet: US4
Nivå om det automatiseras: systemtest

## US5 Underhåll av cykel

Scenario: Cykel blir bokbar igen när status ändras till Available
  Given cykel 12 har status Maintenance
  When teknikern ändrar status på cykel 12 till Available
  Then har cykel 12 status Available
  And kan en kund boka cykel 12

Spårbarhet: US5
Nivå om det automatiseras: systemtest

Scenario: Cykel med status Maintenance går inte att boka
  Given cykel 12 har status Maintenance
  When kunden försöker boka cykel 12
  Then visas meddelandet "Cykeln är under underhåll och kan inte bokas"
  And får cykel 12 ingen bokning

Spårbarhet: US5
Nivå om det automatiseras: systemtest

## US6 Skydd av kunduppgifter

Scenario: Anrop med giltig nyckel till kundlistan ger svar 200
  Given en behörig anropare har en giltig API-nyckel
  When anroparen skickar GET /api/admin/customers med giltig nyckel
  Then returneras svarskod 200
  And svaret innehåller kunduppgifter

Spårbarhet: US6
Nivå om det automatiseras: integrationstest

Scenario: Anrop utan nyckel till kundlistan nekas med 401
  Given en anropare saknar API-nyckel
  When anroparen skickar GET /api/admin/customers utan nyckel
  Then returneras svarskod 401
  And inga kunduppgifter lämnas ut

Spårbarhet: US6
Nivå om det automatiseras: integrationstest

## Reflektion

Scenarier som involverar faktisk fysisk upplåsning av cykel i verkligheten eller manuell granskning av hur e-postkvittot ser ut i en riktig e-postklient bör köras manuellt innan release för att fånga hårdvaru- och presentationsproblem som automatiserade tester missar.