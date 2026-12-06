# Razpisnik

**Review Slovenian public tenders against a company profile. See why a tender is relevant and which participation requirements still need evidence.**

[Ožbej Bohanec’s website](https://ozbejbohanec.com/) · [Razpisnik case study](https://ozbejbohanec.com/projects/razpisnik-public-procurement/) · [Watch the 15-second walkthrough](media/walkthrough.mp4)

![Razpisnik showing a fictional energy-monitoring tender scored at 72 out of 100 for relevance, with document completeness marked unknown](razpisnik-demo.png)

*Local application with a fictional company and tender. The clip shows search, the score breakdown and an outstanding eligibility check.*

## What I built

1. **Find a tender.** The shared catalog collects notices from Slovenia’s e-Naročanje portal. CPV codes and keywords rank notices against the company profile, and the score breakdown explains the match.
2. **Check eligibility.** Participation requirements have their own checks. Missing evidence stays marked as unknown. Award criteria are displayed separately.
3. **Review the sources.** A local language model drafts findings from tender documents and company websites. The reviewer can inspect quoted excerpts and judge whether each interpretation is supported.

[View the mobile interface](media/mobile.png)

## Architecture

```mermaid
flowchart LR
    A["e-Naročanje notices"] --> B["Shared C# ingestion worker"]
    B --> C["PostgreSQL"]
    D["React and TypeScript workspace"] --> E["ASP.NET Core API"]
    E --> C
    E --> F["Keycloak sign-in"]
    E --> G["Document and AI background jobs"]
    G --> H["Document parser and local Ollama model"]
```

PostgreSQL stores the shared catalog alongside organization-specific profiles and documents. The API checks organization membership, and PostgreSQL policies enforce row-level access on private records.

## Verified in the private pilot

I designed and built Razpisnik independently, from the hackathon prototype to the private pilot. In November 2026, a pilot check paged through **1,206 distinct captured notices**. In a separate check, I verified **three excerpts** displayed in a website-profile draft against the original sources. User adoption and time savings remain unmeasured.

This repository documents the project and demonstrates the interface. The application is operated as a private pilot.
