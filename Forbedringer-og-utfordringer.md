
> I denne artikkelen vil vi skrive ned utfordringer vi møtte på underveis i utviklingen, og forbedringer de kan gjøre. Det presenteres også forslag til ny funksjonalitet som kan implementeres. I tillegg skrives det om ting som bør tenkes på videre når man utvikler produktet.

##### Table of Contents 
- [Forbedringer](#forbedringer)
- [Utfordringer](#utfordringer)
	- [Bugs](#bugs)
- [Nye funksjonaliteter](#funksjonaliteter)
- [Miljøvariabler](#miljovariabler)

<a name="forbedringer"/>

# Forbedringer

-   **Når man trykker på Lagre, så forsvinner ikke meldingen når man navigerer seg videre.**
    -   Kan fikse slik at den forsvinner etter 2 sekunder eller noe, og hvertfall at den forsvinner når man trykker seg videre i søknaden.
-   **Inputvalidering på søknadene.**
    -   Pr nå er ingen av input-feltene validert annet enn at vi har spesifisert hva som er mulig å skrive i feltet (eks om det er Number, så kan man kun skrive et tall og ikke tekst, men det er ikke validert for at nummeret er positivt og ikke negativt).
    -   FileUpload.tsx.
        -   Bør begrenses slik at man ikke kan laste opp uendelig store mengder, eller hva som helst.
    -   Number.tsx.
        -   Man kan kun skrive et tall, men det er ikke validert hvilket tall (postivit, negativt..).
    -   ShortText.tsx, LongText.tsx.
        -   Man kan kun skrive tekst: enten lang eller kort. Er ikke validert noe for hvilken tekst. Bør saniteres.
    -   RadioButton.
        -   Her kan man bare velge mellom "Ja" eller "Nei", så ingen ytterlige validering er hensiktsmessig.
    -   Date.tsx og Time.tsx
        -   Bør valideres at datoen som er satt faktisk er i fremtiden. Burde ikke være mulig å sette dato som har vært. Det samme gjelder med tid.
-   **Dato-intervaller.**
    -   Pr nå velger bare brukeren en startdato. På flere av arrangementene så foregår de over flere dager.
        -   Løsning: legge til et ekstra felt: sluttdato.
        -   Løsning: det kan hende material-ui eller React tilbyr et bibliotek for å velge et datointervall.
-   **Det er ikke satt** `**required**` **på noen av input-feltene.**
    -   Pr nå kan en bruker strengt tatt sende inn en tom søknad. Om dette skal la seg gjøre må det opprettes et nytt felt i Firebase under hvert input_field som bestemmer om det skal være required eller ikke (boolean).
-   **Security rules og sikkerhet.**
    -   Vi har lagt til forslag på hvordan security rules kan skrives i Firestore security rules i Firebase konsollen. Men ettersom disse ikke fungerte som forventet, har vi foreløpig en regel som tillater all lesing og skriving om man er autentisert. Disse bør utbedres.
-   **Hvordan man kobler opp bruker mot organisasjon.**
    -   Løsningen i dag er at admin må opprette en organisasjon (om den ikke alt eksisterer) også tildele brukeren en organisajon i Firebase. Her er det rom for forbedringer:
        -   En løsning er at brukeren selv velger organisasjon ved registerering. Om man går for denne løsningen, så må man passe på det faktisk stemmer og at det ikke går an å endre i ettertid. Det må til en slags validering slik at ikke hvem som helst kan tildeles en organisasjon. Da kan det for eksempel bli trøbbel med at andre ser en organisasjons søknader, kontonr etc som ikke skal vises til uvedkommende.
        -   En løsning er at det er et adminpanel i applikasjonen hvor admin kan tildele brukere en organisasjon. Som regel vet admin hvilken organisasjon brukeren tilhører, så her vil det være validering.
        -   En annen løsning kan være at admin tildeler én bruker organisasjon manuelt, også kan denne brukeren igjen legge til andre brukere i sin organisasjon. Da sikrer man at de som faktisk er med i organisasjonen, skal være det.
-   **Bedre adminpanel.**
    -   I dag kan admin kun se søknader som er påbegynt eller som er sendt inn. Dette er sortert etter dato søknaden ble opprettet, og delt inn i kategoriene: SNM, SC og SL.
    -   Kan legge til mulighet for at admin selv kan sortere på ting. Feks organisasjon, dato, bruker, søknadstype, idrett osv.
-   **En bruker tilknyttet en organisasjon skal også kunne se organisasjonens søknader, og ikke bare egne.**
    -   Pr nå er en bruker koblet opp mot en organisasjon, men det kan være hensiktsmessig å legge til et felt "users" under hver organisasjon slik at "relasjonen" går begge veier.
    -   Dette kan føre til at en bruker får flere søknader og kan da være en fordel å ha funksjonalitet for at brukeren selv skal kunne sortere disse, blant annet på dato, søknadstype, idrett osv.
-   **Ikke bruke Recoil til å holde på chapter-state.**
-   **Bruke callback-funksjoner i større grad.**
    -   Vi hadde aldri jobbet med det, og begynte ikke å bruke det før helt på slutten da produktet skulle innleveres, så det kan nok med fordel implementeres flere plasser.
-   **Legge til flere unit tester**
    -   Det er kun skrevet tester for noe funksjonalitet. Blant annet logikken bak det å opprette opprette og slette søknader.
-   **Endre URL på den deploya sida.**

<a name="utfordringer"/>


# Utfordringer

-   Recoil.
    -   Nytt rammeverk for state mangement utviklet av Facebook. Dette er ikke ferdig, og har dermed en del utfordringer som at man må sette det i local/session storage om den skal holde på den globale staten.
-   Subcollections på web i Firebase.
    -   Firebase støtter ikke funksjonalitet for å hente ut subcollections på web-apper: [https://firebase.google.com/docs/firestore/query-data/get-data](https://firebase.google.com/docs/firestore/query-data/get-data). Dette gjorde at vi måtte nøste ting ganske mye.
-   Opphenting av data. Siden vi har så mye nøstinger, må man iterer ganske mange ganger før man kommer til selve innholdet. Koden ble fort litt lang og komplisert, så denne kan det kanskje gjøres noe med.
    -   Sjekk copyDocument()-funksjonen.
-   En del feilmeldinger i konsollen som vi tror skyldes feil bruk av recoil, og som eventuelt kunne fjernes ved bruk av callback-funskjoner.
-   Vi bruker `const [loading, setLoading] = useState<boolean>()` ganske mange plasser hvor vi må vente på recoil før vi kan få lastet inn noe på siden. Det gjør slik at applikasjonen virker tregere.
-   Recoil bruker litt tid på å sette en ny state, så det vil si at når vi oppretter en ny søknad, lagrer noe, oppretter en ny søknad, så kommer det man lagret på sist søknad opp her. Det ligger der faktisk ikke (om man trykker fram og tilbake er det borte) i Firebase, men det ser sånn ut fordi Recoil ikke klarer å sette ny applicationID før den gamle rendres. Dette ble løst med å sette en `if (loading) {wait}`, men kan nok gjøres på en enda bedre måte.

<a name="bugs"/>

## Bugs

-   Attributtene på en søknad (f.eks budget_file og participant_cost på economy kapittelet) blir ikke sortert etter prioritet.
-   Chapters, altså i navbaren, blir ikke sortert etter prioritet på inndsendte søknader på den deploya versjonen.
-   Når man sletter en søknad, blir rett søknad slettet i Firestore, men det siste kortet blir slettet i UI-et. Det vises rett om man refresher siden. Dette må fikses, ettersom det er veldig forvirrende for en bruker.
-   Går ikke an å refreshe den deploya siden, da kommer det en 404 page not found.
-   Når man lagrer kommer det opp en alert varsel som en bekreftelse på at innholdet har blitt lagret. Denne blir værende helt til den manuelt blir krysset bort, et forslag er å legge til et tidsintervall, ihvertfall fjerne den når man bytter kapittel.
-   Ende til ende testen send-application ettersom den trykker på "neste" knappen på en side om denne finnes. Men på siste side har denne i ettertid blitt disabled.

<a name="funksjonaliteter"/>

# Nye funksjonaliteter

Dette er egentlig brukerhistoriene vi ikke rakk. Det vi gjorde ferdig er markert i grønt: [https://docs.google.com/spreadsheets/d/1eWbpwNgZTqfodsV1Gi3mIdg-WCaQ67MEnDUSQme3zVM](https://docs.google.com/spreadsheets/d/1eWbpwNgZTqfodsV1Gi3mIdg-WCaQ67MEnDUSQme3zVM)

-   Email-bekreftelse når man sender inn en søknad.
-   Admin får varsel på mail når en ny søknad er sendt inn.
-   Samarbeid på en søknad. Pr nå kan bare én person skrive på en søknad samtidig. Dette kan utvides til at flere samarbeider på samme søknad. Motivasjonen til å gjøre dette er gjerne at det er ulike personer som skriver ulike deler på en søknad. Det er gjerne ikke en person som gjør det, men for eksempel vil økonomiansvarlig fylle inn Økonomi-delen, og aktivtetsansvarlig vil fylle ut Aktivtets-delen.
-   Mulighet for en sammenlignings-funksjon. Motivasjonen for dette er at det gjør det lettere for NSI å velge ut og sammenligne søknader når de står stilt opp mot hverandre, enn om man ser 1 og 1 søknad.
-   Mulighet for å laste ned en søknad som PDF (både hos bruker og admin).
-   Mulighet for å endre/tilbakestille passord.
-   Admin kan ha mulighet til å godkjenne/avslå søknader.
-   Admin kan ha mulighet til å gi feedback på en søknad, som igjen vises til brukeren som søkte. Motivasjonen bak dette er at ofte så blir den første søknaden som sendt inn feil, eller den har mangler. Da må søkeren gjøre om søknaden, og sende den inn på nytt. Vi vil kutte dette steget slik at man heller får feedback før man sender inn søknaden, og har da muligheter til å rette den opp.

<a name="miljovariabler"/>

# Miljøvariablene vises i GitHub

We implemented github actions which runs the cypress test on push and pull_request to ensure that new functionality and code do not mess up the original. To be able to run the github actions we had to add the firebaseConfig explicitly into the code, which displays them on github. This could be a problem as we use password/email log in functionality. Others could then as stated in the firebase documentation: "use your API key to access Firebase’s authentication endpoints and make authentication requests against your project".

Another problem sharing the project-ID is that others could exploit this and make request on our behalf which could lead to economic loss.

This is an issue that should be further checked before the product goes public.