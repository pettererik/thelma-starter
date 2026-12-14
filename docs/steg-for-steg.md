# Thelma steg for steg

Workshop-løypa. Sett av to timer første gang. Det meste av tida går til
oppsettet i steg 3. Selve filmen tar et kvarter.

## Før workshopen (20 min)

Ha dette klart, så bruker vi tida på å bygge:

- Claude Code installert, og du er logget inn
- En GitHub-konto
- En konto på fal.ai med 10 dollar i saldo
- CapCut installert fra capcut.com
- En mobilfilm på 30–60 sekunder der du snakker om noe du er lei av i jobben
  din. Stående format, ingen manus, ett opptak.

## Steg 1: Lag ditt eget repo (5 min)

1. Åpne startpakka på GitHub.
2. Trykk den grønne knappen **Use this template**, og velg **Create a new repository**.
3. Gi det et navn, for eksempel `thelma`.
4. Velg **Private**. Filmene og reglene dine er dine.
5. Trykk **Create repository**.

Nå har du din egen Thelma på GitHub. Alt hun lærer av deg, lagres der.

## Steg 2: Hent repoet ned på Macen (5 min)

1. På repoet ditt: trykk **Code** og kopier adressen.
2. Åpne Claude Code og skriv:

   > Klon repoet mitt fra [lim inn adressen] til en mappe som heter thelma, og åpne den.

3. Sjekk at du ser `CLAUDE.md` og `README.md` i mappa.

## Steg 3: Verktøyene (45 min)

Be Claude Code gjøre dette, ett punkt om gangen. Lim inn setningen og følg med.

1. **ffmpeg:**

   > Sjekk om jeg har ffmpeg med libass. Hvis ikke, installer npm-pakken ffmpeg-static og legg den i PATH.

2. **CapCut-biblioteket:**

   > Klon https://github.com/sun-guannan/VectCutAPI til ~/capcutapi, lag en .venv der og installer kravene fra README-en.

3. **Nøkkelen fra fal.ai:**
   - Gå til fal.ai/dashboard/keys og lag en nøkkel.
   - Kopier `.env.eksempel` til `.env` i mappa di.
   - Åpne `.env` selv og lim nøkkelen inn bak `FAL_KEY=`.
   - Lim aldri nøkkelen inn i chatten.

4. **Selvtestene:**

   > Kjør de fire selvtestene som står i README.md og si hva som mangler.

   Alle fire skal svare «demo ok». Gjør de ikke det, retter Claude Code det
   som mangler før du går videre.

## Steg 4: Lær Thelma hvem du er (10 min)

Skriv:

> sett opp thelma

Hun spør om firmaet, hva dere selger, språk, format, sluttkort og hva som
aldri får stå i en annonse. Svar kort. Svarene havner i `CLAUDE.md`.

Har du ikke sluttkort, lager dere et sammen: tre–fire sekunder med logoen din
på mørk bakgrunn.

## Steg 5: Første film (15 min)

1. Legg mobilfilmen din i mappa `opptak/`.
2. Skriv `thelma`.
3. Hun transkriberer og kommer med et forslag: to–tre b-roll og tre–fem
   tekstlinjer. Les forslaget.
4. Si ja, eller si hva du vil endre. Ingenting lages før du har sagt ja.
5. Hun lager klippene, bygger filmen og legger MP4-en i `eksport/`.
6. Se filmen. Si hva som er feil, i vanlige ord: «b-rollen er for lang»,
   «teksten dekker munnen». Hun skriver regelen inn og gjør det på nytt.

Første film koster rundt seks dollar på fal.ai.

## Steg 6: Lagre det Thelma har lært (2 min)

Skriv:

> Lagre endringene og send dem til GitHub.

Reglene dine ligger nå i ditt eget repo. Neste film blir bedre enn den første,
fordi hun husker det du rettet.

## Når noe ikke virker

- **«Fant ikke FAL_KEY»:** fila heter `.env`, ikke `.env.eksempel`, og ligger
  øverst i mappa.
- **Prosjektet dukker ikke opp i CapCut:** avslutt CapCut helt med ⌘Q og åpne
  den igjen. Den leser prosjektlista bare ved start.
- **Rettelsene dine forsvant i CapCut:** CapCut må være helt avsluttet før
  Thelma leverer prosjektet på nytt.
- **Filmen hakker:** si «klipp bare i ekte stillhet». Lengre film er bedre enn
  hakkete film.
- **fal.ai svarer 403 midt i en runde:** det går over av seg selv. Thelma
  prøver igjen.
