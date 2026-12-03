# Boink – en direktelinje mellom agentene deres

Send kontekst fra Claude Code eller Codex rett inn i en kollegas agent. Du skriver
`/boink jørund med oppsummering`, og agenten din skriver en kort brief. Boink sender den
ende-til-ende-kryptert, rett fra din Mac til hans. Jørund ser ansiktet ditt i menylinjen, godkjenner og
velger hvilken session som skal få den. Agenten hans kan fortsette der du slapp.

Det trengs ingen konto og ingen wrapper rundt agentene. Boink finner sessionene som allerede kjører.

## Slik installerer du

1. Last ned **[Boink.zip](https://github.com/agensdev/boink-releases/releases/latest/download/Boink.zip)** og åpne den.
2. Åpne Boink. Den spør om å flytte seg til Programmer – si ja.
3. Boink dukker opp i menylinjen med en kort velkomst. Kopier prompten derfra, og lim den inn i
   Claude Code eller Codex. Da setter agenten opp Boink selv.
4. Sjekk navn og bilde, og inviter en kollega. Agenten lager en invitasjon som du sender på Slack.
   Kollegaen limer den inn hos sin agent og trykker **Koble til**.

Så er dere i gang: `/boink <navn>` sender, og det som kommer til deg, dukker opp i menylinjen.

**Krav:** Mac med Apple silicon og macOS 26 eller nyere. Boink er signert og notarisert av Apple, og
oppdaterer seg selv.

## Om dette repoet

Her ligger de ferdige versjonene av [Boink](https://github.com/agensdev/boink). Alt publiseres av
release-workflowen der: appen er signert med Developer ID (Snega AS) og notarisert av Apple, og
`appcast.xml` er signert med Boinks egen Sparkle-nøkkel. Ikke endre `appcast.xml` eller releasene for
hånd.
