# new-project-setup

Bootstrap a new software project end-to-end: create GitHub repo, scaffold the tech stack, configure Vercel deployment, create Obsidian project note with hub connections, and register it in project-memory.

## When to use
- User says "start a new project", "create a new app", or "set up a repo for X"
- Beginning any of the recurring project archetypes: JS finance SPA, Python Flask web app, Python data pipeline
- After planning a new feature that warrants its own repo

## Established archetypes
This skill codifies the pattern used across all 4 active projects:

| Archetype | Stack | Example |
|-----------|-------|---------|
| `finance-spa` | Vanilla JS + Tailwind + Vercel | Finance-Dashboard, Congress-Trades |
| `flask-app` | Python Flask + Render/Vercel | Scoring-System |
| `data-pipeline` | Python + yfinance + Excel/CSV | Atomatic-Financial-Reporting |
| `telegram-bot` | Node.js/Python + Telegram API | Openclaw extensions |

---

## Execution procedure

### Step 0 — Interview the user
Ask (if not already specified):
1. Project name (will become repo name in kebab-case)
2. Archetype: `finance-spa` | `flask-app` | `data-pipeline` | `telegram-bot` | `custom`
3. Data sources: Yahoo Finance (keyless) / SEC EDGAR / Alpaca / custom API
4. Deployment target: Vercel / Render / local-only
5. Description (one sentence for README and Obsidian note)

### Step 1 — Create GitHub repo
```bash
gh repo create enrico1c/<project-name> \
  --public \
  --description "<one-line description>" \
  --clone \
  --gitignore Node  # or Python
```
Capture the local clone path.

### Step 2 — Scaffold project structure

#### finance-spa archetype
```
<project>/
  index.html          ← SPA entry point, dark-mode, Tailwind CDN
  app.js              ← main logic, fetch from data pipeline
  styles.css          ← custom vars (dark palette: #0f1117 bg, #1a1d2e panels)
  api/
    pipeline.py       ← data fetch + transform (yfinance or SEC EDGAR)
  package.json        ← scripts: build, dev
  vercel.json         ← routes + python runtime config
  .gitignore
```

Dark-mode palette (standard across all Finance projects):
- Background: `#0f1117`
- Panel: `#1a1d2e`
- Accent: `#6366f1` (indigo) or `#10b981` (green for gains)
- Text: `#e2e8f0`

#### flask-app archetype
```
<project>/
  app.py              ← Flask routes
  templates/
    index.html        ← Jinja2 + Tailwind CDN
  static/
    app.js
  requirements.txt    ← flask, yfinance, pandas
  vercel.json         ← or render.yaml
  .gitignore
```

#### data-pipeline archetype
```
<project>/
  pipeline.py         ← main ETL script
  requirements.txt    ← pandas, yfinance, openpyxl
  output/             ← generated Excel/CSV files
  .gitignore
```

### Step 3 — Configure Vercel deployment
Create `vercel.json`:
```json
{
  "version": 2,
  "builds": [
    { "src": "api/pipeline.py", "use": "@vercel/python" }
  ],
  "routes": [
    { "src": "/api/(.*)", "dest": "api/pipeline.py" },
    { "src": "/(.*)", "dest": "/$1" }
  ]
}
```
For Flask: use `@vercel/python` with `app.py` as entry.

### Step 4 — Set up GitHub Actions (if Vercel token exists)
Create `.github/workflows/deploy.yml`:
```yaml
name: Deploy to Vercel
on:
  push:
    branches: [main]
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Deploy
        run: npx vercel --prod --token ${{ secrets.VERCEL_TOKEN }}
        env:
          VERCEL_ORG_ID: ${{ secrets.VERCEL_ORG_ID }}
          VERCEL_PROJECT_ID: ${{ secrets.VERCEL_PROJECT_ID }}
```
Note: remind user to set GitHub secrets: `VERCEL_TOKEN`, `VERCEL_ORG_ID`, `VERCEL_PROJECT_ID`.

### Step 5 — Initial commit and push
```bash
cd <project>
git add .
git commit -m "Initial scaffold: <archetype> for <description>"
git push origin main
```

### Step 6 — CONNECTION RULE — search before Obsidian save
```bash
python "C:/Users/enric/.claude/scripts/obsidian_research.py" search "<project domain>"
python "C:/Users/enric/.claude/scripts/obsidian_research.py" search "<tech stack>"
python "C:/Users/enric/.claude/scripts/obsidian_research.py" search "<data source>"
```
Identify ≥3 existing notes to link. Always check:
- `Projects/Index.md`
- `Finance/Data-Sources.md`
- `Finance/Tech-Stack.md`

### Step 7 — Create Obsidian project note
Create `Projects/<ProjectName>.md`:
```markdown
---
tags: [project, <graph-tag>]
repo: https://github.com/enrico1c/<project-name>
stack: <archetype>
status: active
---

# <Project Name>

#graph/finance

**Repo:** [enrico1c/<project-name>](https://github.com/enrico1c/<project-name>)
**Stack:** <tech stack summary>
**Deploy:** <Vercel URL or local>
**Data:** <data sources>

## Description
<one paragraph describing what the project does>

## Architecture
<brief architecture notes>

## Hub Connections
[[Projects/Index]] · [[Finance/Data-Sources]] · [[Finance/Tech-Stack]]
```

### Step 8 — Update Projects/Index.md
Append to the project table in `Projects/Index.md`:
```markdown
| [<Project Name>](<ProjectName>.md) | <Stack> | <Description> | active |
```

### Step 9 — Update project-memory.md
Add the new project to the GitHub Projects table in:
`~/.claude/projects/c--Users-enric-Claude-Network/memory/project-memory.md`

---

## Quality gates
- [ ] GitHub repo created and cloned locally
- [ ] Project scaffold matches archetype conventions (dark-mode palette, Tailwind, vercel.json)
- [ ] Initial commit pushed to main
- [ ] `Projects/<ProjectName>.md` created with ≥3 wikilinks
- [ ] `Projects/Index.md` updated
- [ ] `project-memory.md` updated
- [ ] Vercel secrets reminder issued if deployment configured

---

## Usage
```
/new-project-setup
```
Or with arguments:
```
/new-project-setup --name congress-trades --archetype finance-spa --data "SEC EDGAR + yfinance" --deploy vercel
```
