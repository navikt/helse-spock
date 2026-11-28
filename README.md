# Spock
[![main - spock](https://github.com/navikt/helse-spock/actions/workflows/main-spock.yml/badge.svg)](https://github.com/navikt/helse-spock/actions/workflows/main-spock.yml)
[![main - opprydding-dev](https://github.com/navikt/helse-spock/actions/workflows/main-opprydding-dev.yml/badge.svg)](https://github.com/navikt/helse-spock/actions/workflows/main-opprydding-dev.yml)

Sender påminnelser til Spleis for vedtaksperioder som har stått lenge i samme tilstand, slik at Spleis kan prøve å komme videre med dem.

## Hva appen gjør

- **Påminnelser om vedtaksperioder:** Spock følger med på tilstanden til alle vedtaksperioder og regner ut når hver av dem skal påminnes. Når tiden er inne, sender den en påminnelse til Spleis. Perioder som forkastes, slutter Spock å påminne.
- **Påminnelser om personer:** Spock kan også påminne Spleis om en hel person, slik at Spleis prøver å gjenoppta behandlingen. Det gjelder personer som har fått et tidspunkt for påminnelse i databasen. Appen setter ikke dette tidspunktet selv.
- **Avstemming:** Når Spleis sender ut en avstemming av en person, bruker Spock den til å rette opp sin egen oversikt over vedtaksperiodene. Spock starter ikke avstemmingen selv.

## Integrasjoner

- **Mottar** endringer i vedtaksperioder, forkastede vedtaksperioder og avstemte personer fra Spleis på rapiden.
- **Sender** påminnelser om vedtaksperioder og personer til Spleis på rapiden.

## Moduler

| Modul | Hva den gjør |
|---|---|
| `spock/` | Selve appen |
| `opprydding-dev/` | Egen app som sletter personer fra databasen i dev |

## Henvendelser
Spørsmål knyttet til koden eller prosjektet kan stilles som issues her på GitHub.

## For NAV-ansatte
Interne henvendelser kan sendes via Slack i kanalen #område-helse.
