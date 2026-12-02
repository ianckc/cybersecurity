# Cybersecurity Notes

Personal course notes site built with [Docusaurus](https://docusaurus.io/). The site lives in [`docs/`](./docs/).

## Quick start

```bash
cd docs
npm install
npm start
```

Open [http://localhost:3000](http://localhost:3000).

## Writing notes

| Folder | Purpose |
|--------|---------|
| `docs/docs/advent-of-cyber-2026/` | Daily Advent of Cyber notes |
| `docs/docs/tryhackme/` | One note per TryHackMe room |
| `docs/docs/portswigger/` | One note per PortSwigger lab/topic |
| `docs/docs/concepts/` | Cross-course knowledge |
| `docs/docs/cheatsheets/` | Short reference pages |
| `docs/docs/templates/` | Copy these for new notes |

Do not commit flags, credentials, or full spoilers if this repo may become public.

## Scripts

Run these from `docs/`:

| Command | Description |
|---------|-------------|
| `npm start` | Dev server with hot reload |
| `npm run build` | Production build to `docs/build/` |
| `npm run serve` | Serve the production build |
