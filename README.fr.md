<p align="right"><a href="README.md"><kbd>&nbsp;🇬🇧&nbsp;English</kbd></a></p>

# frarthur-cv

Portfolio et CV en ligne d'Arthur Fresse, en français et en anglais. Tout le contenu est stocké dans Supabase et modifiable depuis un panneau d'administration protégé par mot de passe.

## Fonctionnalités

- Cinq sections : À propos, Parcours, Projets, Contact, Galerie
- Bascule français/anglais
- Contenu chargé depuis des tables Supabase
- Panneau d'administration sur `/admin` pour modifier chaque section
- Statistiques GitHub (langages, frameworks, outils)
- Export du portfolio en Markdown, avec prompts prêts à l'emploi pour ChatGPT et Claude

## Prérequis

- Node.js et npm
- Un projet Supabase avec les tables `a_propos`, `a_propos_vedette`, `parcours`, `parcours_experience`, `parcours_logiciel`, `projets`, `contact`, `galerie` et `settings`

## Installation

```bash
npm install
```

## Utilisation

```bash
npm run dev
```

Ouvre [http://localhost:3000](http://localhost:3000). Le panneau d'administration se trouve sur `/admin`.

## Configuration

| Variable | Rôle |
| --- | --- |
| `NEXT_PUBLIC_SUPABASE_URL` | URL du projet Supabase |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Clé anonyme Supabase |
| `SUPABASE_SERVICE_ROLE_KEY` | Clé service role Supabase, utilisée par `/api/admin` |
| `GITHUB_TOKEN` | Jeton GitHub facultatif, utilisé par `/api/github-langs` |

À définir dans `.env.local` à la racine du projet. Le mot de passe admin courant est stocké dans la table `settings`, sous la clé `admin_password`.
