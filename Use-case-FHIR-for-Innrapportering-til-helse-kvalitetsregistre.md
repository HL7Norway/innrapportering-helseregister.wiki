### Use-case-er
1. Innrapportere ny informasjon til helseregister
1. Fullføre eller korrigere tidligere innrapportering
1. Søke frem tidligere innrapporteringer fra helseperson/organisasjon
1. Søke frem tidligere innrapporteringer om pasient
1. Lage et spørreskjema i et fagsystem (usikkert om det er en helt annen klasse av use-cases)
1. La noen få tilgang til egne innrapporterte data/dokumenter
1. Populere data i Kohortutforsker i HAP

### Mulige Krav
1. Klient kan poste dokument/skjema
1. Klient kan søke på tidligere postede dokument med parametrene  
 a. Pasient-id  
 b. Seg selv (org og/eller personell)  
 c. Dokument-id (hvis persistent)  
 d. dokument-type
1. Klient kan oppdatere (POST) ny versjon, f.eks. oppdatere fra DRAFT

### Mulige spørringer (K = klient, S = server)
**1. Pasient med diagnose i en kontekst**  
`K: Finn pasienter med diagnose X OG der diagnosen er registrert mellom 2012 og 2019 OG er menn over 65`  
`S: Returnerer liste med pasienter`

**2. Gjenfinn en tidligere registrering på en pasient**  
`K: Finn dokumenter av typen A (f.eks. et komplett utfyllt skjema til et register) koblet til pasientene i forrige svar`  
`S: Returnerer liste med dokumenter`

**3. Gi meg et dokument**  
`K: Gjør eventuelt et utvalg basert på dokumentlisten, og ber om å hente ett og ett dokument fra den`  
 `S: Returnerer dokument(er)`