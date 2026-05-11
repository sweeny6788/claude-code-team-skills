# Team Claude Code — Standard Skills & Agents

Standard skill + agent toolkit for our client demo work (real-estate, hospitality, e-commerce, boutique sites — React / Vite / Tailwind on Vercel).

**28 components total:** 15 catalog skills + 4 catalog agents + 9 external skills.

---

## Quick install

Paste the message below into a Claude Code session. Claude will run all three commands and you'll have the same toolkit as the rest of the team.

> Please install our team's standard Claude Code skill + agent set so I have the same toolkit as everyone else. Run all three commands and confirm when finished.

### Command 1 — install 15 catalog skills (aitmpl.com)

```bash
npx --yes claude-code-templates@latest --skill "creative-design/theme-factory,web-development/tailwind-design-system,web-development/shadcn,development/vercel-deploy,business-marketing/copywriting,business-marketing/seo-fundamentals,business-marketing/schema-markup,creative-design/accessibility-auditor,creative-design/premium-web-design,business-marketing/page-cro,business-marketing/form-cro,business-marketing/copy-editing,business-marketing/programmatic-seo,creative-design/imagegen,media/image-enhancer" --yes
```

### Command 2 — install 4 catalog agents (aitmpl.com)

```bash
npx --yes claude-code-templates@latest --agent "devops-infrastructure/vercel-deployment-specialist,web-tools/seo-analyzer,ui-analysis/screenshot-ui-analyzer,business-marketing/content-marketer" --yes
```

### Command 3 — install 9 external skills (Anthropic / Vercel / OpenAI / fal.ai)

**Windows (PowerShell):**

```powershell
$ErrorActionPreference='Stop'; $tmp="$env:LOCALAPPDATA\Temp\team-skills-fetch"; if (Test-Path $tmp) { Remove-Item $tmp -Recurse -Force }; New-Item -ItemType Directory -Path $tmp | Out-Null; $dest="$env:USERPROFILE\.claude\skills"; $repos=@(@{u='https://github.com/anthropics/skills.git';n='anthropics'},@{u='https://github.com/vercel-labs/agent-skills.git';n='vercel'},@{u='https://github.com/openai/skills.git';n='openai'},@{u='https://github.com/fal-ai-community/skills.git';n='fal'}); foreach($r in $repos){ git clone --depth 1 $r.u "$tmp\$($r.n)" 2>&1 | Out-Null }; $copies=@(@{s="$tmp\anthropics\skills\pdf";n='pdf'},@{s="$tmp\anthropics\skills\pptx";n='pptx'},@{s="$tmp\anthropics\skills\docx";n='docx'},@{s="$tmp\anthropics\skills\xlsx";n='xlsx'},@{s="$tmp\openai\skills\.curated\figma-implement-design";n='figma-implement-design'},@{s="$tmp\vercel\skills\web-design-guidelines";n='web-design-guidelines'},@{s="$tmp\vercel\skills\react-view-transitions";n='react-view-transitions'},@{s="$tmp\fal\skills\genmedia";n='genmedia'},@{s="$tmp\fal\skills\genmedia-workflow";n='genmedia-workflow'}); foreach($c in $copies){ $t=Join-Path $dest $c.n; if(Test-Path $t){ Remove-Item $t -Recurse -Force }; Copy-Item $c.s $t -Recurse -Force; Write-Output "OK $($c.n)" }; Remove-Item $tmp -Recurse -Force
```

**macOS / Linux (bash):**

```bash
set -e
tmp="$(mktemp -d)"
dest="$HOME/.claude/skills"
mkdir -p "$dest"

git clone --depth 1 https://github.com/anthropics/skills.git    "$tmp/anthropics"
git clone --depth 1 https://github.com/vercel-labs/agent-skills.git "$tmp/vercel"
git clone --depth 1 https://github.com/openai/skills.git        "$tmp/openai"
git clone --depth 1 https://github.com/fal-ai-community/skills.git  "$tmp/fal"

for pair in \
  "$tmp/anthropics/skills/pdf:pdf" \
  "$tmp/anthropics/skills/pptx:pptx" \
  "$tmp/anthropics/skills/docx:docx" \
  "$tmp/anthropics/skills/xlsx:xlsx" \
  "$tmp/openai/skills/.curated/figma-implement-design:figma-implement-design" \
  "$tmp/vercel/skills/web-design-guidelines:web-design-guidelines" \
  "$tmp/vercel/skills/react-view-transitions:react-view-transitions" \
  "$tmp/fal/skills/genmedia:genmedia" \
  "$tmp/fal/skills/genmedia-workflow:genmedia-workflow"
do
  src="${pair%%:*}"
  name="${pair##*:}"
  rm -rf "$dest/$name"
  cp -R "$src" "$dest/$name"
  echo "OK $name"
done

rm -rf "$tmp"
```

---

## What you're getting

### Catalog skills (15) — Command 1

**Design / multi-theme demo work**
| Skill | Purpose |
|---|---|
| `theme-factory` | 10 preset themes, swap on the fly |
| `tailwind-design-system` | tokens, variants, responsive patterns |
| `shadcn` | shadcn/ui component library |
| `premium-web-design` | Awwwards-tier React components |
| `accessibility-auditor` | WCAG 2.1 AA / AAA compliance |

**Deployment**
| Skill | Purpose |
|---|---|
| `vercel-deploy` | "push this live" → Vercel URL |

**Marketing / copy / SEO**
| Skill | Purpose |
|---|---|
| `copywriting` | headlines, CTAs, page copy |
| `copy-editing` | edit & polish existing copy |
| `seo-fundamentals` | E-E-A-T, Core Web Vitals |
| `schema-markup` | JSON-LD for real estate, hotel, etc. |
| `programmatic-seo` | scale pages from templates + data |
| `page-cro` | conversion optimization |
| `form-cro` | contact / lead-capture forms |

**Image generation pipeline** (pairs with the Canva MCP)
| Skill | Purpose |
|---|---|
| `imagegen` | OpenAI gpt-image-1.5 hero / asset gen |
| `image-enhancer` | sharpen / upscale / clean artifacts |

### Catalog agents (4) — Command 2

| Agent | Purpose |
|---|---|
| `vercel-deployment-specialist` | deploys, debugs, configures Vercel |
| `seo-analyzer` | analyzes deployed URLs for SEO issues |
| `screenshot-ui-analyzer` | reviews screenshots of your live demos |
| `content-marketer` | blog posts, marketing content |

### External skills (9) — Command 3

**Anthropic official document skills** (client deliverables)
| Skill | Purpose |
|---|---|
| `pdf` | generate / parse / fill PDFs |
| `pptx` | pitch decks, presentations |
| `docx` | proposals, briefs, letters |
| `xlsx` | pricing sheets, comparison tables |

**Design-to-code**
| Skill | Purpose |
|---|---|
| `figma-implement-design` | Figma URL → 1:1 code (OpenAI curated) |

**Vercel Labs** (canonical from the Vercel team)
| Skill | Purpose |
|---|---|
| `web-design-guidelines` | official UI/UX review checklist |
| `react-view-transitions` | slick page transitions for premium demos |

**fal.ai genmedia** (image + video generation, 1200+ models)
| Skill | Purpose |
|---|---|
| `genmedia` | foundational fal.ai CLI skill |
| `genmedia-workflow` | multi-step gen pipelines (incl. video) |

---

## Image / video pipeline (Canva + OpenAI + fal.ai)

**Static hero image:**
1. `imagegen` → generate base with OpenAI gpt-image-1.5 *(requires `OPENAI_API_KEY`)*
2. `image-enhancer` → sharpen / upscale / clean artifacts
3. Canva MCP → import, brand layout, add typography, export

**Hero video / animated loop / heavier asset:**
1. `genmedia` → pick a fal.ai model (image, video, upscale) *(requires `FAL_KEY`)*
2. `genmedia-workflow` → multi-step pipelines, batch jobs
3. Canva MCP → composite into the final layout

**Set keys once on your machine (PowerShell):**

```powershell
setx OPENAI_API_KEY "sk-..."   # restart terminal afterwards
setx FAL_KEY        "fal-..."  # restart terminal afterwards
```

**Set keys once on your machine (bash / zsh):**

```bash
echo 'export OPENAI_API_KEY="sk-..."' >> ~/.zshrc
echo 'export FAL_KEY="fal-..."'        >> ~/.zshrc
source ~/.zshrc
```

---

## Client deliverables pipeline

| Deliverable | Skill |
|---|---|
| Listing brochure / hotel rate card | `pdf` |
| Demo handover deck | `pptx` |
| Proposal / engagement letter | `docx` |
| Pricing comparison / variant matrix | `xlsx` |
| Client provided a Figma file | `figma-implement-design` |

---

## Troubleshooting

| Issue | Fix |
|---|---|
| `npx not found` | install Node.js LTS from [nodejs.org](https://nodejs.org) |
| `git not found` | install Git for Windows from [git-scm.com](https://git-scm.com) |
| Command hangs | re-run; first install downloads from GitHub |
| Skills not appearing | restart Claude Code after install completes |
| Where things land | `%USERPROFILE%\.claude\skills` and `\.claude\agents` (Windows) — `~/.claude/skills` and `~/.claude/agents` (mac/linux) |

---

The original plain-text installer is preserved as [`claude-code-team-skills-install.txt`](./claude-code-team-skills-install.txt) for reference.
