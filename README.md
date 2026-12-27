<p align="right"><a href="README.fr.md"><kbd>&nbsp;🇫🇷&nbsp;Français</kbd></a></p>

# frarthur-cv

Personal portfolio and CV site of Arthur Fresse, in French and English. All content is stored in Supabase and edited from a password-protected admin panel.

## Features

- Five sections: About, Resume, Projects, Contact, Gallery
- French/English language toggle
- Content loaded from Supabase tables
- Admin panel at `/admin` to edit every section
- GitHub language, framework and tooling statistics
- Portfolio export as Markdown, with one-click prompts for ChatGPT and Claude

## Requirements

- Node.js and npm
- A Supabase project with the tables `a_propos`, `a_propos_vedette`, `parcours`, `parcours_experience`, `parcours_logiciel`, `projets`, `contact`, `galerie` and `settings`

## Installation

```bash
npm install
```

## Usage

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). The admin panel is at `/admin`.

## Configuration

| Variable | Role |
| --- | --- |
| `NEXT_PUBLIC_SUPABASE_URL` | Supabase project URL |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Supabase anonymous key |
| `SUPABASE_SERVICE_ROLE_KEY` | Supabase service role key, used by `/api/admin` |
| `GITHUB_TOKEN` | Optional GitHub token, used by `/api/github-langs` |

Set these variables in `.env.local` at the project root. The current admin password is stored in the `settings` table under the `admin_password` key.
