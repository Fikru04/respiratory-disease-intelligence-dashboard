# Respiratory Disease Intelligence Dashboard

> A public-health intelligence prototype developed during the **November 16–18, 2026 CDC–Microsoft Build-a-thon** in Atlanta, Georgia.

![Microsoft–CDC Build-a-thon](https://img.shields.io/badge/Microsoft–CDC-Build--a--thon-243b64)
![Version](https://img.shields.io/badge/Version-6.1-2e8b57)
![Public Data](https://img.shields.io/badge/Data-Public-d97706)
![AI Assisted](https://img.shields.io/badge/AI-Assisted-6b46c1)

## Project summary

Public-health leaders often need to combine surveillance, laboratory, mortality, hospitalization, policy, and news information before they can answer four practical questions:

1. What changed?
2. What does it mean?
3. What may happen next?
4. What should leadership be prepared to answer?

This project explores an AI-assisted respiratory disease intelligence workflow designed to organize those signals into a decision-oriented briefing. It is a proof-of-concept for situational awareness—not a clinical tool, outbreak declaration system, or official public-health determination.

## Dashboard views

### Executive brief

![Executive Brief](docs/executive-brief.png)

A 90-second leadership-oriented summary of current respiratory disease activity and signals that may warrant additional monitoring.

### Influenza intelligence

![Influenza Intelligence View](docs/influenza-intelligence.png)

Compares observed activity with expected seasonal ranges and provides an England comparator for context.

### RSV intelligence

![RSV Intelligence View](docs/rsv-intelligence.png)

Supports pediatric early-warning monitoring and respiratory situational awareness.

### Cross-cutting respiratory assessment

![Cross-Cutting Respiratory Assessment](docs/cross-cutting-view.png)

Brings major respiratory conditions together to support interpretation of the overall trend.

### Policy and news context

![Policy and News Context](docs/policy-news-context.png)

Adds public policy decisions and surveillance-related news to the interpretation of observed activity.

## Intelligence framework

The proposed dashboard is organized around four products:

| Product | Decision question |
| --- | --- |
| Change Brief | What changed since the last reporting period? |
| Signal-Convergence Assessment | What is the overall respiratory story, and how confident are we? |
| Near-Term Outlook | What may happen over the next 2–6 weeks? |
| Leadership Question Forecast | What questions should leaders be prepared to answer? |

## Version 6.1 enhancements

Version 6.1 introduces an AI-assisted intelligence layer that supports:

- Meaningful-change identification since the previous reporting period
- Signal convergence across available surveillance indicators
- Trend-based near-term outlooks
- Anticipation of questions from public-health leadership

Generated narratives remain decision-support content and require human review against the underlying source data.

## Data and methodology

The project was designed around publicly available sources, including:

- CDC NREVSS and test-positivity data
- NHSN hospitalization data
- NCHS mortality data
- UK Health Security Agency comparator data
- Public policy and public-health news sources

The prototype uses seasonal reference periods and statistical signal classification. A typical-week estimate uses a historical median for the same ISO week with a ±2-week seasonal window. The upper expected limit combines robust dispersion measures, including IQR and MAD-based thresholds.

The classifications are signals for review. They do **not** confirm an outbreak. Confirmation requires additional evidence such as geographic clustering, clinical severity, hospitalization patterns, genomic linkage, and epidemiologic investigation.

## Architecture concept

```text
Public Data Sources
        ↓
Data Ingestion and Validation
        ↓
Seasonal Baselines and Signal Detection
        ↓
Visualization Layer
        ↓
AI-Assisted Intelligence Layer
        ↓
Leadership Decision Brief
```

## Build-a-thon recognition

This project was developed as part of the **Centers for Disease Control and Prevention Build-a-thon**, issued by **Microsoft’s Public Sector Center for Digital Skills**.

The Build-a-thon brought together cross-functional CDC teams and Microsoft experts for a hands-on, three-day experience focused on designing and prototyping AI applications for public-health work. The work included use-case scoping, iterative solution development, expert coaching, and practical application of Microsoft technologies such as Azure AI, Copilot Studio, Power Apps, and GitHub Copilot.

### Earned badge

![CDC–Microsoft Build-a-thon Participant badge](assets/microsoft-buildathon-badge.png)

The badge recognizes active participation in the three-day, in-person Build-a-thon, cross-functional collaboration, public-health use-case development, agentic-AI prototyping, and engagement with expert-led technical guidance.

Badge announcement: [LinkedIn post](https://www.linkedin.com/feed/update/urn:li:activity:7531343291225788417/)

### Skills represented

- AI agents
- Artificial intelligence
- Microsoft Azure
- Public health

## Repository contents

This supplied repository package currently contains the project documentation, dashboard screenshots, and earned badge asset:

```text
respiratory-disease-intelligence-dashboard/
├── README.md
├── assets/
│   └── microsoft-buildathon-badge.png
└── docs/
    ├── cross-cutting-view.png
    ├── executive-brief.png
    ├── influenza-intelligence.png
    ├── policy-news-context.png
    └── rsv-intelligence.png
```

The executable dashboard, data-ingestion pipeline, and application source code were not present in the supplied ZIP archive. The README therefore describes the prototype and visual evidence without presenting missing implementation files as available.

## Responsible use

- Validate important findings against the source data.
- Communicate uncertainty clearly.
- Treat generated narratives as decision-support content.
- Do not infer localized outbreaks from national positivity data alone.
- Use comparator data as context, not as a policy driver.
- Do not use this prototype as clinical guidance or as an official public-health determination.

## Public data and privacy notice

The project documentation describes the use of publicly available surveillance, laboratory, mortality, hospitalization, policy, and news data. No restricted, confidential, patient-level, proprietary, personally identifiable, or internal government data were included in the supplied repository package.

## Disclaimer

This repository contains an educational and demonstration proof-of-concept. The analyses, visualizations, statistical classifications, and AI-assisted summaries do not constitute clinical guidance, policy recommendations, or official positions, policies, or endorsements of CDC, HHS, Microsoft, or any other organization.

## Acknowledgments

Thanks to the CDC participants, Microsoft engineers, coaches, reviewers, and collaborators who contributed during the November 16–18, 2026 CDC–Microsoft Build-a-thon.
