I brukermanualen står det om hvordan man som admin kan ta i bruk det som ligger i Firebase. Blant annet vil en admin kunne legge til felter i en søknad, slette felter, gi brukere admin-tilgang, og ha en oversikt over alle brukere og søknader som er registrert på Arrangere. 

All data ligger under Firestore. Brukere som er opprettet kan sees under Authentication.

## Oppbygningen av en søknadsmal (template)

* Et dokument tilsvarer et kapittel. Et kapittel er i denne sammenhengen et overordnet begrep som omfatter flere attributter som skal ligge på samme sted i søknaden. Det korresponderer til ChapterWrapper i koden.
* Et kapittel er består av en tittel, beskrivelse, prioritet, en liste med knapper og en liste med attributter. Attributter er i denne sammenhengen en overordnet begrep som omfatter flere input-felter. Det vil si at et kapittel har flere attributter, mens en attributt har flere input-felter. Det korresponderer til InputWrapper i koden.
* En attributt i listen attributes har en beskrivelse, priritet og en liste med input-felter (input_fields). Listen med input-felter er selve input-feltet der brukeren kan skrive inn ting.
* Et input-felt består av beskrivelse, prioritet, type og value. Input-feltet sin type korresponderer til ShortText.tsx, LongText.tsx... osv i koden.


## Oppbygning av en søknad (innsendt eller påbegynt)
Denne er lik som en søknadsmal (det er en kopi av templaten), bortsett fra at her er alt nøstet en gang til lengre inn. Det vil si at i "snmApplications", "scApplications" og "slApplications" så tilsvarer ett dokument én søknad. 

* På det ytterste laget har vi alle kapitlene (acitvites, general, economy..) sammen med en del andre felter som må til for å koble bruker opp mot søknad. Det er blant annet lagt til status-felt som forteller om søknaden er påbegynt (in progress) eller innsendt (submitted), date for når søknaden er opprettet, user_id, user_email og user_oganization.
* Hvert kapittel har én eller flere attributter, som igjen har én eller flere inputfelter. På disse inputfeltene (input1, input2, input3..), så vil man se hva som faktisk er lagret på søknaden som bruker har skrevet inn.

## Hvordan legge til felt i en søknad

## Typer som kan bli lagt til: 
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
3. For at en bruker skal kunne skrive inn noe på det nye kapittelet ditt, må du først opprette en attributt, også opprette inputfelter for denne attributen. Dette er henholdsvis forklart i "Hvordan legge til et inputfelt" og "Hvordan legge til en attributt" ovenfor.



