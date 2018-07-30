## Hovedoppgave: Nett-tjeneste fra etat A har behov for å vite hvilken etat B brukeren kommer fra

### _Teneste A er en OIDC-klient_
Bruker gjennomfører autentisering gjennom ID-porten og mottar standard id-token og aksess-token.
A bytter aksess-tokenet inn i en tokenutvekslingstjeneste (STS) og får tilbake et nytt token som har blitt beriket fra autorativ kilde med org.no tilhøyrande arbeidsgiver
Tjeneste A sjekker at beriket token inneholder org.no til lokalt godkjent virksomhet

Det skal lages en enkel demo-tjeneste A, men hovedjobben er å laga ein frittståande STS-applikasjon som realiserer steg 3. Applikasjonen skal snakke Ouauth2 Token Exchange spesifikasjonen ut mot tjeneste A. På "baksida" skal den sjekke mot ulike autorative kilder (kandidatar er Altinn Autorisasjon, AA-registeret, DFØ-ID, Azure AD).
Oppgaven kan utvides med tilleggsfunksjonalitet

### _Diverse use cases og notater for prosjektet._
* Se på hvordan man kan realisere identisk etats-identifisering på tvers av ulike autorative kilder.
* Se på hvordan tjenestene kan bestemme hvilke autorative kilder som skal brukes
* Se på andre kontekster som fullmakter eller vergemål
* Pilot på noen Difi-tenester: t.d arbeidsgiverportalen, samarbeidsportalen (DFØ)
* Føderasjon mellom ID-porten og STS (la ID-porten publisere sine integrasjoner over OIDC Federations spec slik at STS kan gjere tilgangskontroll på tokenexchange-endepunktet)

### _Hvilke eksterne kan vi samarbeide med?_

* Ta kontakt med DFØ. Enten integrasjon mot DFØ-ID, eller få dump av Difi-ansatte i DFØ og innstallere lokalt.
* Ta kontakt med Altinn. Tilgang til Altinn Autorisasjon
* NAV: AA-registeret
* Konsument/tjenestesida: DFØ. Sjekk med forvaltning

## Målsetting

Gi kunnskap inn i utredningen til høsten - kan difi / andre ta en nasjonal rolle på feltet? Hvordan kan man gi tjenester / API-konsumenter "tilleggsinformasjon" om en innlogget bruker på ein skalerbar og desentralisert måte?