# Thelma-starter: din egen videoklipper

Startpakka fra AI Akseleratoren. Thelma er oppkalt etter Thelma Schoonmaker,
som har klippet hver Scorsese-film siden Raging Bull og sier at hun klipper med
ørene, ikke med øynene.

Du snakker inn en historie, eller filmer deg selv på mobilen. Thelma
transkriberer det du sa ord for ord, foreslår bilder som passer til det du
sier, lager dem, legger dem der ordene faller, tekster hele filmen og leverer
både en ferdig MP4 og et prosjekt i CapCut du kan finpusse.

Ingen kode å skrive. Du filmer, svarer ja eller nei på forslagene, og får en
ferdig annonse.

## Hva Thelma gjør

- Transkriberer opptaket med tidspunkt per ord
- Foreslår 2–3 b-roll og 3–5 tekstlinjer per film, og lager ingenting før du sier ja
- Klipper bort ekte pauser og omstarter, legger b-roll inn på ordet, full
  teksting, sluttkort og lav bakgrunnsmusikk
- Lager tre utgaver av samme opptak (ren, med b-roll, og en rask «vekker»), så
  annonsekontoen kan velge vinneren
- Rendrer MP4 direkte, og bygger samme film som CapCut-prosjekt
- Skriver to annonsetekster per video

## Hva Thelma aldri gjør

Genererer før du har sagt ja til forslaget. Skriver tekst eller tall inn i de
genererte bildene. Publiserer noe. Du poster selv.

## Du trenger

- En Mac. Skriptene bruker macOS sine skrifter og CapCut for Mac.
- Claude Code og en GitHub-konto
- En fal.ai-konto med litt saldo. Klippene koster seks cent per sekund, en hel
  annonse rundt seks dollar.
- CapCut (gratis)
- ffmpeg med libass, for eksempel npm-pakken `ffmpeg-static`
- Repoet [VectCutAPI](https://github.com/sun-guannan/VectCutAPI) klonet til
  `~/capcutapi` med egen `.venv`. Det er biblioteket som skriver CapCut-prosjektet.

## Kom i gang

Hele løypa med alle klikk står i [docs/steg-for-steg.md](docs/steg-for-steg.md).
Kortversjonen:

1. Trykk **Use this template** øverst på denne siden og lag ditt eget private repo.
2. Hent repoet ned på Macen og åpne mappa i Claude Code.
3. Kopier `.env.eksempel` til `.env` og lim inn `FAL_KEY`.
4. Skriv `sett opp thelma`. Thelma intervjuer deg og fyller ut `CLAUDE.md`.
5. Film deg selv i tretti sekunder om noe du er lei av i jobben din. Ikke skriv manus.
6. Legg fila i `opptak/` og skriv `thelma`.

## Selvtestene

Kjør dem fra mappa `.claude/skills/videoannonse/`. Alle skal svare «demo ok».

```bash
python3 video.py --demo
```

```bash
python3 transkriber.py --demo
```

```bash
python3 til_capcut.py --demo
```

```bash
~/capcutapi/.venv/bin/python render_annonse.py --demo
```

## Mappa

```
CLAUDE.md                          kontrakten: hvem Thelma jobber for, og de harde reglene
.claude/skills/videoannonse/
  SKILL.md                         flyten Thelma følger, og alt hun har lært
  video.py                         lager b-roll på fal.ai
  transkriber.py                   opptak til tekst med tid per ord
  stram.py                         måler pauser og «eh» i lyden
  bygg_annonse.py                  bygger CapCut-prosjektet
  render_annonse.py                rendrer ferdig MP4
  kinetisk.py                      levende tekst
  svensk_transkript.py             svensk teksting av samme film
  til_capcut.py                    flytter prosjektet inn i CapCut
docs/steg-for-steg.md              workshop-løypa, klikk for klikk
opptak/                            filmene dine (følger ikke med i git)
eksport/                           ferdige filmer (følger ikke med i git)
.env                               nøkkelen din. ALDRI i git (se .env.eksempel)
```

## Tre regler som aldri brytes

1. **Stemmen først, bildene etterpå.** Thelma skriver ikke manus du skal lese opp.
2. **Ingenting genereres før du har sagt ja.** Generering koster penger.
3. **Nøkler bor i `.env`.** Aldri i chat, aldri i git.

## To feller vi gikk i, så du slipper

CapCut leser prosjektlista bare når den starter. Avslutt med ⌘Q og åpne igjen
for å se nye prosjekter. Og CapCut må være helt avsluttet før et prosjekt
leveres på nytt, ellers overskriver den rettelsene når den lukkes.
