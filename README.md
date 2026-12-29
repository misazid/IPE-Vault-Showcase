![IPE Vault portfolio banner with the MIST campus illustration](assets/banner.webp)

# IPE Vault

**Preserving knowledge. Empowering engineers.**

IPE Vault is a public academic resource hub for Industrial and Production Engineering students at the Military Institute of Science and Technology. It organizes the curriculum by level, term and course, with a separate workspace for administrators to curate and publish material.

[Visit the live project](https://ipe-vault.mistipe.workers.dev/) · [Architecture](docs/ARCHITECTURE_OVERVIEW.md) · [Development journey](docs/DEVELOPMENT_JOURNEY.md) · [Screenshots](#production-screenshots)

![Next.js](https://img.shields.io/badge/Next.js-App_Router-005461) ![Supabase](https://img.shields.io/badge/Supabase-Postgres_%26_Auth-005461) ![Cloudflare](https://img.shields.io/badge/Cloudflare-Workers-E8AF17) ![Google Drive](https://img.shields.io/badge/Google_Drive-Document_integration-E8AF17)

| Course offerings | Academic terms | Academic levels |
| ---: | ---: | ---: |
| **88** | **8** | **4** |

Catalog counts verified against the public production course map. The counts describe the curriculum, with separate publication workflows for course files and other content.

## The problem

Course materials often move through separate folders and cohort conversations. That makes it difficult to tell which files match a particular course or curriculum edition. IPE Vault gives students a consistent place to browse the curriculum and gives maintainers a workflow for reviewing material before publication.

## What the project delivers

- **Public discovery** through search, a filterable course directory, a curriculum map, and the interactive Tower 2 term selector.
- **Course resource pages** for notes, slides, question banks, and lab materials. Eligible Google Drive links support in-page previews and direct opening according to Drive permissions.
- **IPE Toolkit** for legitimate software links, license information, platform details, and related courses.
- **Simple contributions** using course-aware email drafts. Administrators review incoming materials and decide what to publish.
- **Responsive design** with light and dark themes and public navigation that works without a student account.
- **Role-based curation** with MFA. The Owner manages notices, administrator access, and curriculum. Content Admins maintain academic resources, software, and batch photographs.
- **Guided publishing** with category-specific fields and draft, preview, and publish actions. Contributors and intended audiences can be assigned to different batches.

[See the feature walkthrough](docs/FEATURES.md)

## Architecture and publication flow

```mermaid
flowchart LR
  Visitor["Public visitor"] --> App["IPE Vault on Cloudflare Workers"]
  Admin["Authorized administrator"] --> App
  App --> Data["Supabase Cloud"]
  App --> Drive["Google Drive previews"]
  Git["Private GitHub repository"] --> Build["Cloudflare Workers Builds"]
  Build --> App
  Showcase["Public portfolio repository"] --- Portfolio["Documentation and screenshots"]
```

1. A student selects a course or prepares a **Request Notes** or **Share Notes** email.
2. An administrator checks relevance, attribution, and publication permission, then categorizes and publishes eligible material.
3. The public catalog surfaces the published entry. Google Drive retains control over access to the linked document.
4. Application updates reach production through Cloudflare’s build integration with the private repository.

## Production screenshots

These are signed-out captures of the live website. The course resource screen shows its live empty state.

![IPE Vault desktop homepage](assets/screenshots/homepage.webp)

| View | View |
| --- | --- |
| [Interactive Tower 2 with Level 2 selected](assets/screenshots/tower-2.webp) | [Academic terms](assets/screenshots/academic-terms.webp) |
| [Course directory](assets/screenshots/course-directory.webp) | [Curriculum process-flow map](assets/screenshots/curriculum-map.webp) |
| [Course resource interface](assets/screenshots/course-resources.webp) | [IPE Toolkit and Software Corner](assets/screenshots/software-toolkit.webp) |
| [Mobile homepage](assets/screenshots/mobile.webp) | [Dark mode](assets/screenshots/dark-mode.webp) |

## Engineering and digitalization

The project applies curriculum modeling, information architecture, content governance, release verification, and responsive design to an academic workflow. IPE Vault is an **AI-assisted engineering and digitalization project**. AI assisted with software development and review alongside project direction and institutional context.

Future opportunities include expanding permission-cleared resources, improving accessibility through recurring audits, and rehearsing recovery from encrypted backups. [Development journey and opportunities](docs/DEVELOPMENT_JOURNEY.md)

## Developer

**Muhaiminul Islam Sazid** · IPE 08 · 2026

Industrial and Production Engineering · Military Institute of Science and Technology (MIST)

[GitHub](https://github.com/misazid) · [LinkedIn](https://www.linkedin.com/in/muhaiminul-islam-sazid/) · [Live project](https://ipe-vault.mistipe.workers.dev/)

IPE Vault is an independent, student-led academic resource platform. This is not an official website of the Military Institute of Science and Technology (MIST).
