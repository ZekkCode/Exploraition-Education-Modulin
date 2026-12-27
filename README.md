<div align="center">
  <img src="./public/modulin-logo-2.png" alt="Modulin logo" width="150" />
  <h1>Modulin</h1>
  <p><strong>AI that drafts complete lesson plans for Indonesian teachers, ready to edit and export to Word.</strong></p>
  <p>
    <a href="https://modulin-ai.my.id"><img src="https://img.shields.io/badge/try_it-modulin--ai.my.id-1f7a67" alt="Try Modulin" /></a>
    <img src="https://img.shields.io/badge/Next.js-16-black?logo=next.js" alt="Next.js 16" />
    <img src="https://img.shields.io/badge/React-19-blue?logo=react" alt="React 19" />
    <img src="https://img.shields.io/badge/Gemini-API-8E75B2?logo=google" alt="Gemini API" />
  </p>
  <p>English | <a href="README.id.md">Bahasa Indonesia</a></p>
</div>

![Modulin home page](docs/screenshot.jpg)

Indonesian teachers write a *modul ajar* (lesson plan) for each topic, in a fixed official structure with learning goals, activities, worksheets and assessment rubrics. Modulin drafts the whole document from a short form, and the teacher then reviews and edits it.

**1st Place, Best Digital Product, ExplorAItion Batch 2 (2026).**

## What it does

- **Drafts all the parts**: learning outcomes, goals, activities, worksheets, and assessment rubrics.
- **Follows the official structure** of BSKAP Kemendikbudristek No. 032/H/KR/2024.
- **Six teaching models**: problem-based, project-based, discovery, inquiry, cooperative, and CIRC, each with its own lesson steps.
- **Grounded in curriculum references**: relevant passages are looked up first and given to the model.
- **Editable result**: a rich text editor in the browser, not a locked PDF.
- **Export** to Word and PDF.

## How it works

```mermaid
flowchart LR
    A[Short form: subject, phase, topic, model] --> B[Look up curriculum references]
    B --> C[Gemini returns structured JSON]
    C --> D[Editor in the browser]
    D --> E[Word or PDF]
    D --> F[(Supabase)]
```

| Path | Contents |
|---|---|
| `src/app/(dashboard)/` | Form, editor, and saved modules |
| `src/app/api/` | Generation, reference lookup, modules, and Word export |
| `src/lib/rag/` | Curriculum references and retrieval |
| `src/lib/export/` | Word document builder |
| `schema/` | Supabase database schema |
| `markdown/` | Product and architecture notes (Indonesian) |

Built with Next.js, React, Tailwind CSS, Tiptap, Auth.js, Supabase, and the Google Gemini API.

## Run it for evaluation

You need Node.js 20.9 or newer, a Supabase project, and a [Gemini API key](https://aistudio.google.com/apikey).

```bash
git clone https://github.com/ZekkCode/Exploraition-Education-Modulin.git
cd Exploraition-Education-Modulin
npm install
cp .env.example .env.local
npm run dev
```

Fill in `.env.local`, run `schema/modulin_schema.sql` in the Supabase SQL editor, then open <http://localhost:3000>. Keep `GEMINI_API_KEY` on the server: never give it a `NEXT_PUBLIC_` prefix.

## Planned

- Turn a lesson plan into presentation slides
- Question bank linked to each topic
- Dark mode

## Team

[ZekkCode](https://github.com/ZekkCode), [zeovarince](https://github.com/zeovarince), and [Renoslendra](https://github.com/Renoslendra).

## License

All rights reserved, see [LICENSE](./LICENSE). The code is public for portfolio review and evaluation. Any other use needs written permission from the Modulin team.
