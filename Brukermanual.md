I brukermanualen står det om hvordan man som admin kan ta i bruk det som ligger i Firebase. Blant annet vil en admin kunne legge til felter i en søknad, slette felter, gi brukere admin-tilgang, og ha en oversikt over alle brukere og søknader som er registrert på Arrangere. 

All data ligger under Firestore. Brukere som er opprettet kan sees under Authentication eller under "user"-collection i Firestore. Alle filer som er lastet opp av brukere kan sees under "Storage".

#### Table of Contents
- [Oppbygning av en søknadsmal](#template)
- [Oppbygging av en søknad](#application)
- [Hvordan legge til felt i en søknad](#addfield)
- [Hvordan slette felt i en søknad](#delete)
- [Hvordan gi en bruker admin-tilgang](#admin)
- [Hvordan legge til en organisasjon](#organization)

<a name="template"/>

## Oppbygningen av en søknadsmal (template)

* Et dokument tilsvarer et kapittel. Et kapittel er i denne sammenhengen et overordnet begrep som omfatter flere attributter som skal ligge på samme sted i søknaden. Det korresponderer til ChapterWrapper i koden.
* Et kapittel består av en tittel, beskrivelse, prioritet, en liste med knapper og en liste med attributter. Attributter er i denne sammenhengen et overordnet begrep som omfatter flere inputfelter. Det vil si at et kapittel har flere attributter, og en attributt har flere inputfelter. Det korresponderer til InputWrapper i koden.
* En attributt i listen attributes har en beskrivelse, prioritet og en liste med inputfelter (input_fields). Listen med inputfelter er selve feltet der brukeren kan skrive inn ting.
* Et inputfelt består av beskrivelse, prioritet, type og value. Inputfeltet sin type korresponderer til ShortText.tsx, LongText.tsx... osv. i koden.

Under ser du et bilde av kapittelet "økonomi" (som heter economy" i databasen), og hva som er attributter og inputfelter som tilhører attributtene.

<img src="https://user-images.githubusercontent.com/43408175/116200152-43a7a700-a738-11eb-933d-6771761441a8.png" width="800">
<img src="https://user-images.githubusercontent.com/43408175/116200144-40acb680-a738-11eb-8190-c84e0a9f9156.png" width="800">


<a name="application"/>

## Oppbygning av en søknad (innsendt eller påbegynt)
Denne er lik som en søknadsmal (det er en kopi av templaten), bortsett fra at her er alt nøstet en gang til lengre inn. Det vil si at i "snmApplications", "scApplications" og "slApplications" så tilsvarer ett dokument én søknad. 

* På det ytterste laget har vi alle kapitlene (acitivites, general, economy..) sammen med en del andre felter som må til for å koble bruker opp mot søknad. Det er blant annet lagt til status-felt som forteller om søknaden er påbegynt (in progress) eller innsendt (submitted), dato for når søknaden er opprettet, user_id, user_email og user_organization.
* Hvert kapittel har én eller flere attributter, som igjen har én eller flere inputfelter. Under value på disse inputfeltene (input1, input2, input3..), så vil man se hva som faktisk er lagret på søknaden som bruker har skrevet inn.

<a name="addfield"/>

## Hvordan legge til felt i en søknad

**Typer som kan bli lagt til:**
* "short text": tekstboks for kortere svar.
* "long text": tekstboks for lengre svar.
* "number": boks for svar med kun tall.
* "radio button": check-boks.
* "date": daoboks for velging av dato.
* "file": for filopplastning.
* "time": for klokkeslett.

"xxTemplate" er selve søknadene som blir vist til brukeren. Det er i disse templatene du kan endre på søknadsmalene. Gå innpå "scTemplate", "snmTemplate" eller "slTemplate" ut fra hvilken søknadsmal du vil endre på.

### Hvordan legge til et inputfelt
1. Gå inn i kapittelet -> attributes -> input_fields på der du vil redigere.
2. For å legge til et inputfelt må du trykke på + ved siden av input_fields. 
3. Kall "Field" for "inputX" der X er påfølgende tall fra inputene som allerede er der. Om det er både en input1 og input2 der, så skal det stå input3 på ditt nyopprettede field.
4. På "Type" velger du "map".
5. Når du har valgt "map" vil det komme opp ytterligere felter under der. Her skal du legge inn følgende: desc (string) som beskriver hva du vil brukeren skal skrive inn i inputfeltet, priority (number) hvor denne skal være plassert i søknaden (OBS: viktig å ikke ha samme prioritet som noen av de andre inputfeltene), og type (string). Type kan være en av de som er presentert ovenfor. Velg etter ditt behov.
6. Trykk på "Add", og da skal det være lagret et nytt felt i din søknad. 

### Hvordan legge til en attributt
1. Gå innpå kapittelet --> attributes. 
2. Trykk på + knappen ved siden av attributes.
3. Her skal "Field" være noe som representerer det som omfatter inputfeltene. Her kreves det kanskje litt mer kompentanse på hva som kan være et logisk navn, men om du vil legge til feltet: blir det matservering?, så kan attributt-navnet være "food". Denne må bli laget som en map.
4. Under ditt nye attributt "food", må du lage enda en map for "input_fields" og en priority (som er number). Det er viktig at dette skrives sånn. Prioriteten må du sjekke ut fra hvor du vil at den skal vises i søknaden, og ikke ta samme prioritet som noen av de andre atrtibuttene har.
5. Du kan legge til ytterligere felter som: title og desc om det er hensiktsmessig.
6. For å ha input-felter som faktisk skal fylles inn av bruker, så må du legge til inputfelter under input_fields som beskrevet i "Hvordan legge til inputfelt".

### Hvordan legge til et kapittel
1. Når du står inne i templaten du vil ha, så trykker du "Add document" for å legge til et nytt kapittel.
2. Et kapittel består av en title (string), desc (string), priority (number), attributes (map) og buttons (map) som du bør fylle inn.
3. For at en bruker skal kunne skrive inn noe på det nye kapittelet ditt, må du først opprette en attributt, også opprette inputfelter for denne attributten. Dette er henholdsvis forklart i "Hvordan legge til et inputfelt" og "Hvordan legge til en attributt" ovenfor.

<a name="delete"/>

## Hvordan slette felt i en søknad
Det er veldig viktig at du aldri sletter en template - da er det ikke noe som vil vises til en bruker og det vil ikke være mulig å opprette nye søknader. Gå innpå "scTemplate", "snmTemplate" eller "slTemplate" ut fra hvilken søknadsmal du vil endre på.

### Hvordan slette et input-felt
1. Gå innpå kapittel -> attributes -> input_fields og finn den input-feltet du vil slette. Ved siden av der det står "inputX", så vil det være en søppelkasse som indikerer at du vil slette feltet. Trykk på denne, så vil du få opp en ekstra pop-up som faktisk spør om du vil slette. 
2. Det er viktig å sjekke om du kan endre på prioritet siden du har slettet et av feltene. Dette vil ikke ha noe å si for hvordan søknaden ser ut til bruekr, men det kan bli et problem etter hvert om det er mye slettinger og adding av felt.

OBS: Når du først har slettet et felt, så kan det ikke angres på! Da må du eventuelt opprette det samme feltet på nytt.

### Hvordan slette en attributt
1. Gå innpå kapittel -> attributes.
2. Velg den attributten du vil slette. Da vil du slette alle input-felter som denne attributten har.

### Hvordan slette et kapittel
1. Gå innpå den templaten hvor du vil slette en søknad. 
2. Trykk på de tre knappene som står ovenfor "Start collection" og trykk på "delete document". Da vil du slette et helt kapittel og alle attributtene. 

<a name="admin"/>

## Hvordan gi en bruker admin-tilgang
Du kan se alle brukerne som lages i Authentication i Firebase, men de kan også sees under collection "user" i Firestore. Det er i denne collectionen du må endre for å gi en bruker admin-tilgang.

1. Gå inn på "user"-collection i Firestore.
2. Finn den brukeren du vil gi admintilgang til. Et dokument tilsvarer én bruker. Det nummeret du ser som står på hvert dokument er bruker IDen til hver bruker. 
3. Trykk på dokumentet (brukeren) og gå til "role"-feltet. Dette skal normalt være tomt om det er en vanlig bruker.
4. Skriv inn "admin" i dette feltet.

Når dette er gjort vil brukeren få admintilgang.

<a name="organization"/>

## Hvordan legge til en organisasjon

1. Gå innpå Firestore og under collection "organizations".
2. Klikk "add document".
3. Kall dokumentet det organisasjonen heter.
4. Legg til tre felter: account_number, organization og organization_number. Account_number er kontonummeret til organisasjonen, organization er hva organisasjonen heter og organization_number er organisasjonsnummeret. Alle feltene skal være av type string.

Se dokumentet "exampleOrg" for hvordan det skal se ut.

## Hvordan koble en bruker opp mot en organisasjon
For å koble en bruker opp mot en organisasjon, så må denne organiasasjonen allerede finnes. Om den ikke finnes, følg "Hvordan legge til en organisasjon" før du begynner på dette steget.

1. Gå inn på collection "user" og finn den brukeren du vil koble en organisasjon opp mot.
2. På brukeren går du til feltet "organization".
3. På dette feltet skriver du inn hvilken organisasjon det skal være. Her er det viktig at du skriver navnet på det dokumentet heter i "organizations"-collection. For å ta eksempelet ovenfor, så kalte jeg mitt dokument "exampleOrg" - det er da dette navnet jeg må skrive inn på brukeren sitt felt "organization": "exampleOrg".


