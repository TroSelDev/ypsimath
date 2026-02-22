# YpsiMath

YpsiMath er en AI-støttet læringsplattform for matematikk i norsk videregående skole.

Repoet er bygget som et teknisk case for å vise end-to-end leveranse: produkt, arkitektur, AI-integrasjon, sikkerhet, test og drift.

## Kort overblikk

- Fullstack: Next.js App Router + Supabase + AI-lag
- Rollemodell: elev, lærer og admin med separat flyt
- Datakontroll: RBAC + RLS + validering med Zod
- AI-bruk: chat, retrieval, oppgaveanalyse, innholds- og prøveflyt
- Drift: CI, observability, sikkerhets- og personvernsjekklister
- Prosjektstatus: taskplanen i `STATUS.md` er markert ferdig (TASK-001 til TASK-078)

## Hva som er implementert

### Elevfunksjoner
- Wiki med matematikkinnhold (Markdown + KaTeX)
- Chat med streaming og hybrid RAG-kontekst
- Flashcards med SM-2 spaced repetition
- Fremgangsvisning på kompetansemål
- Øvingsprøver og oppgavebesvarelse med tekst/bilde

### Lærer- og adminfunksjoner
- Klasseoversikt, heatmap og elevdetaljer
- Prøvegenerering og PDF-flyt
- AI-assistert retting/feilanalyse med overstyring
- Innholdsreview med statusflyt
- Brukeradministrasjon og audit-orienterte handlinger

## Arkitekturvalg og begrunnelse

| Valg | Begrunnelse | Trade-off |
| --- | --- | --- |
| Modulær monolitt (ikke mikroservices) | Rask iterasjon og enklere drift i tidlig fase | Mindre isolasjon enn tjenestedelt arkitektur |
| Supabase (Postgres/Auth/Storage/pgvector) | Felles dataplattform med lav operasjonell friksjon | Sterkere plattformkobling |
| Hybrid RAG (vektor + FTS + rank fusion) | Mer robuste svar i mattefaglig domene | Øker kompleksitet i retrieval-laget |
| AI som beslutningsstøtte, ikke autonom beslutning | Bevarer faglig ansvar hos lærer | Mindre automatiseringsgrad |
| Role-first ruting i App Router | Tydelige grenser mellom elev/lærer/admin | Mer eksplisitt policy-arbeid i kode |
| Defense in depth (app + DB) | Reduserer risiko for feilkonfigurasjon i ett lag | Flere steder å vedlikeholde sikkerhetsregler |

Se `docs/architecture.md` og `DECISIONS.md` for detaljert beslutningsgrunnlag.

## Sikkerhet og personvern

- RLS i Supabase på bruker- og elevnære data
- API-auth guards på beskyttede endpoints
- CSP/CORS/security headers i app-konfig
- Rate limiting på sentrale API-flyter
- Personverndokumentasjon og DPIA/GDPR-sjekkpunkter i repo

Relevante dokumenter:
- `docs/security-checklist.md`
- `docs/gdpr-checklist.md`
- `docs/dpia.md`
- `docs/dpa-log.md`

## Kvalitet og drift

CI (`.github/workflows/ci.yml`) kjører:
- typecheck
- lint
- Vitest
- Playwright-regresjon

I tillegg:
- Lighthouse CI på PR (`.github/workflows/lighthouse-ci.yml`)
- Sentry + Vercel Analytics (se `docs/observability.md`)
- Nattlig Manim-rendering for videoinnhold (`.github/workflows/manim-render.yml`)

## Lokal kjøring

Forutsetninger:
- Node.js 22 (samme som CI)
- pnpm

Installer avhengigheter:

```bash
pnpm install
```

Sett opp miljøvariabler:

```bash
cp .env.local.example .env.local
```

Start appen:

```bash
pnpm dev
```

## Verifikasjon lokalt

```bash
pnpm tsc --noEmit
pnpm eslint .
pnpm vitest run
pnpm test:e2e
```

Merk: E2E krever seedet testdata og riktig miljøoppsett.
Se `docs/testing-guide.md`.

## Struktur (hurtigoversikt)

```text
src/
  app/
    (auth)/
    (student)/
    (teacher)/
    (admin)/
    api/
  lib/
    rag/
    ai/
    generation/
    schemas/

docs/
  architecture.md
  testing-guide.md
  observability.md
  security-checklist.md
  gdpr-checklist.md
  LAUNCH.md
```

## Dokumentert modenhet

- Krav og omfang: `PRD.md`
- Taskdekomponering: `TASKS.md`
- Løpende status: `STATUS.md`
- Arkitekturbeslutninger: `DECISIONS.md`
- Launch-sjekkliste: `docs/LAUNCH.md`

## Relevans for KI-utviklerrolle

Prosjektet demonstrerer praktisk erfaring med:
- LLM-er og KI-agenter i reelle brukerflyter
- Programvareutvikling med test, CI og observability
- Container-/driftsnær tenkning rundt AI-systemer
- Sikkerhets- og personvernforankret systemdesign
- Strukturert beslutningslogg og sporbar leveranse

## Authorship

Developed and maintained by Aleksander Trovum Seland.

## Lisens

Legg til valgt lisens ved ekstern gjenbruk (for eksempel MIT).
