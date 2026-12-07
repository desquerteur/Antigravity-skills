# Third-Party Skill Attribution

These imported skills were added on May 30, 2026 as markdown-only imports.

Selection rule:
- Prefer active public repositories with MIT licenses.
- Use GitHub stars as a popularity proxy because direct download counts are not consistently available for `SKILL.md` repositories.
- Exclude or trim ecosystems that depend on proprietary runtimes, non-markdown installers, or local automation servers when that would make the imported skill misleading here.

Import rule:
- Only markdown content was imported into this repository.
- Non-markdown scripts, plugin manifests, binary assets, and engine-side automation helpers were intentionally omitted to keep this repository md-based.

## Imported From `jame581/GodotPrompter`

Source:
- [jame581/GodotPrompter](https://github.com/jame581/GodotPrompter)

Repository snapshot at research time:
- License: `MIT`
- Stars: `156`
- Last updated: `2026-05-30`

Imported skills:
- `3d-essentials`
- `player-controller`
- `camera-system`
- `physics-system`
- `ai-navigation`
- `animation-system`
- `procedural-generation`
- `godot-optimization`
- `shader-basics`
- `particles-vfx`

## Imported From `freshtechbro/claudedesignskills`

Source:
- [freshtechbro/claudedesignskills](https://github.com/freshtechbro/claudedesignskills)

Repository snapshot at research time:
- License: `MIT`
- Stars: `180`
- Last updated: `2026-05-30`

Imported skills:
- `threejs-webgl`
- `react-three-fiber`
- `babylonjs-engine`
- `playcanvas-engine`
- `web3d-integration-patterns`

## Considered But Not Imported

- `Besty0728/Unity-Skills`
  Reason: very popular (`1127` GitHub stars as of May 30, 2026) but most high-value modules are tightly coupled to its Unity REST server and editor automation flow, so importing the markdown alone here would create misleading or partially dead skills.
- `Randroids-Dojo/skills`
  Reason: useful engine-specific material, but the strongest Unreal/Godot entries are still more workflow- and script-coupled than the selected GodotPrompter and web-3D skills.
- `abagames/headless-godot-skill-kit`
  Reason: valuable headless workflow, but it depends on accompanying Godot patch/test scripts; omitted to keep this import strictly markdown-only and self-consistent.

## Expansion reviewed on October 14, 2026

427 complete skill packages were added; 27 existing root-level packages remain. This pass preserves supporting files and legal notices, unlike the earlier Markdown-only imports described above. Each import has a pinned commit and original entrypoint SHA-256 in its SOURCE.json.

| Source | Packages | License handling |
| --- | ---: | --- |
| [TheQtCompanyRnD/agent-skills](https://github.com/TheQtCompanyRnD/agent-skills) | 13 | BSD-3-Clause; package notices retained |
| [affaan-m/everything-claude-code](https://github.com/affaan-m/everything-claude-code) | 99 | CC-BY-SA-4.0, MIT; package notices retained |
| [anthropics/skills](https://github.com/anthropics/skills) | 6 | Apache-2.0; package notices retained |
| [erkamyaman/ionic-capacitor-skills](https://github.com/erkamyaman/ionic-capacitor-skills) | 18 | MIT; package notices retained |
| [firebase/agent-skills](https://github.com/firebase/agent-skills) | 13 | Apache-2.0; package notices retained |
| [gabriel-tutor/ionic-capacitor-skills](https://github.com/gabriel-tutor/ionic-capacitor-skills) | 1 | MIT; package notices retained |
| [github/awesome-copilot](https://github.com/github/awesome-copilot) | 112 | Apache-2.0, MIT; package notices retained |
| [openai/skills](https://github.com/openai/skills) | 20 | Apache-2.0, MIT; package notices retained |
| [supabase/agent-skills](https://github.com/supabase/agent-skills) | 2 | MIT; package notices retained |
| [wshobson/agents](https://github.com/wshobson/agents) | 143 | MIT; package notices retained |

The Qt packages use the BSD-3-Clause option. Per-package notices take precedence over repository-level licensing. Frontmatter normalization and repaired documentation links are recorded as adaptations in SOURCE.json. No blanket relicensing is applied.

The Vercel README states MIT, but the selected package ancestry did not contain a complete license file; those packages were not copied pending notice verification. A mixed-license aggregator was not copied. One duplicate security-review skill was excluded.

The prior root-level packages have not had their original licenses or missing non-Markdown dependencies reconstructed in this pass.

## Imported From `MengTo/Skills`

Source:
- [MengTo/Skills](https://github.com/MengTo/Skills) by Meng To

Repository snapshot:
- Commit: `ce62413effcfca620acaa36b983bb97732c562b8`
- License: `MIT` (Copyright (c) 2026 Meng To; full text in each skill's `LICENSE.txt`)
- Imported: `2026-11-21`; refreshed: `2026-12-07`

Import notes:
- 274 skills, markdown files only (`SKILL.md`, `REFERENCES.md`, `ARTICLE.md` and similar). Scripts and binary assets were omitted; each skill's `SOURCE.json` lists the omitted files.
- Categories mapped: `ui`, `web-design`, `illustration`, `media`, `video-editing`, `procedural-film` -> `frontend-design`; `3d`, `game-development`, `game-combat` -> `games-3d-cad`; `codex` -> `ai-agents`; `workflow`, `mac-development` -> `engineering-product`.
- No name collisions with existing skills; no skill was overwritten.


## Community expansion reviewed on December 3, 2026

48 skills from the most-used community skill repositories (selected by GitHub stars and how often they are shared on X), imported markdown-only and pinned to upstream commits in each `SOURCE.json`. Every imported file was scanned for remote-download/pipe-to-shell commands, encoded payloads, credential paths, telemetry and prompt-injection phrases; all hits were ordinary documentation (e.g. observability guidance). The only script kept, `git-guardrails-claude-code/scripts/block-dangerous-git.sh`, was read in full: it reads hook JSON from stdin and blocks destructive git commands, with no network access.

| Source | Commit | Skills | License |
| --- | --- | ---: | --- |
| [petergyang/no-ai-slop](https://github.com/petergyang/no-ai-slop) | `000650b` | 1 (`no-ai-slop`) | MIT, Copyright (c) 2026 Peter Yang |

| [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | `b37ebc7` | 3 (`ui-ux-pro-max`, `banner-design`, `slides`) | MIT, Copyright (c) 2024 Next Level Builder |
| [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) | `952435f` | 1 (`design-taste-frontend`) | MIT, Copyright (c) 2026 Leonxlnx |
| [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) | `41d4d9a` | 9 (`caveman`, `caveman-commit`, `caveman-review`, `investigate-first`, `lean-build`, `migration`, `safe-refactor`, `surgical-patch`, `verify-and-stop`) | Apache-2.0 OR MIT, Julius Brussee |
| [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | `ebd8654` | 6 (`ponytail`, `ponytail-audit`, `ponytail-debt`, `ponytail-gain`, `ponytail-help`, `ponytail-review`) | MIT, Copyright (c) 2026 DietrichGebert |
| [ayghri/i-have-adhd](https://github.com/ayghri/i-have-adhd) | `08ef211` | 1 (`i-have-adhd`) | MIT, Copyright (c) 2026 Ayoub Ghriss |
| [blader/humanizer](https://github.com/blader/humanizer) | `a32f244` | 1 (`humanizer`) | MIT, Copyright (c) 2025 Siqi Chen |
| [emilkowalski/skills](https://github.com/emilkowalski/skills) | `f2a50de` | 21 (animation, interaction and design-engineering skills; `prototype` imported as `emil-prototype`) | MIT, Copyright (c) 2026 Emil Kowalski |
| [obsidianmd/obsidian-skills](https://github.com/obsidianmd/obsidian-skills) | `9c9560a` | 7 (`defuddle`, `json-canvas`, `knap`, `obsidian-bases`, `obsidian-cli`, `obsidian-headless`, `obsidian-markdown`) | MIT, Copyright (c) 2026 Steph Ango (@kepano) |
| [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill) | `c1c8a8c` | 1 (`security-audit`) | MIT, Copyright (c) 2025-2026 Cloudflare, Inc. |
| [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design) | `8a6398c` | 1 (`diagram-design`) | MIT, Copyright (c) 2025 Cathryn Lavery |
| [obra/superpowers](https://github.com/obra/superpowers) | `22f0b46` | 13 | MIT, Copyright (c) 2025 Jesse Vincent |
| [mattpocock/skills](https://github.com/mattpocock/skills) | `58af1d7` | 13 | MIT, Copyright (c) 2026 Matt Pocock |
| [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) | `57d90c8` | 16 | MIT, Copyright (c) 2025 Addy Osmani |
| [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) | `5a37a63` | 4 | MIT (declared in README and SKILL.md frontmatter; notice added as `LICENSE.txt`) |
| [anthropics/skills](https://github.com/anthropics/skills) | `6e83444` | 1 (`claude-api`) | Apache-2.0 (per-package `LICENSE.txt`) |

Not imported in this pass:
- Name or purpose duplicates of skills already in the library or in this batch (for example Matt Pocock's `tdd` and `code-review`, Addy Osmani's `test-driven-development`, and Anthropic skills that were already imported).
- Vercel `writing-guidelines` and `web-design-guidelines` (no per-package license declaration), Anthropic `doc-coauthoring` (no license file), Anthropic `docx`/`xlsx`/`pdf`/`pptx` (source-available, not open license), and Anthropic `skill-creator` (depends on omitted scripts).
- Optional helper scripts (for example the Superpowers brainstorming visual server and executing-plans task helpers) were omitted; each `SOURCE.json` lists them.

## Book writing and publishing batch reviewed on December 4, 2026

20 skills for long-form nonfiction work: writing and line/copy editing, plain-language and prose audits, citation and fact checking, source verification and archiving, data charts, typography, and Pandoc/Typst production. Illustration and image-generation skills were excluded on purpose. All skills sit in `skills/data-documents/`, are pinned to upstream commits in each `SOURCE.json`, and carry the upstream `LICENSE`.

Review: every imported file was read or, for long reference files, read and pattern-scanned for remote-download/pipe-to-shell commands, encoded payloads, hidden Unicode (zero-width and bidi controls), credential paths, telemetry and prompt-injection phrases. Hits were ordinary documentation (API-key placeholders for PubMed/OpenAlex, which the scripts send only to those services). Kept scripts were checked for process execution and network use: `citation-management` talks only to doi.org, Crossref, DataCite, OpenAlex, NCBI E-utilities/PMC and arXiv; `scientific-writing` and `scientific-visualization` scripts are local-only; the two `pandoc` shell scripts call local pandoc/Chrome only.

| Source | Commit | Skills | License |
| --- | --- | ---: | --- |
| [ghanemzadeh/claude-skills](https://github.com/ghanemzadeh/claude-skills) | `fae6681` | 1 (`line-and-copy-editor`) | MIT, Copyright (c) 2026 Nasser Ghanemzadeh |
| [christopherkenny/skills](https://github.com/christopherkenny/skills) | `4682938` | 4 (`proofread`, `write-well`, `markdown-unwrap`, `latex-to-typst`) | MIT, Copyright (c) 2026 Christopher T. Kenny |
| [buyoung/skills](https://github.com/buyoung/skills) | `ac48095` | 2 (`clear-writing`, `typst-creator`) | MIT, Copyright (c) 2026 BuYoungLee |
| [softaworks/agent-toolkit](https://github.com/softaworks/agent-toolkit) | `3027f20` | 1 (`writing-clearly-and-concisely`) | MIT, Copyright (c) 2026 Leonardo Flores |
| [K-Dense-AI/claude-scientific-skills](https://github.com/K-Dense-AI/claude-scientific-skills) | `4c84072` | 3 (`citation-management`, `scientific-visualization`, `scientific-writing`) | MIT, Copyright (c) 2025 K-Dense Inc. |
| [ckorhonen/claude-skills](https://github.com/ckorhonen/claude-skills) | `68d57b8` | 1 (`practical-typography`) | MIT, Copyright (c) 2025 Chris Korhonen |
| [jamditis/claude-skills-journalism](https://github.com/jamditis/claude-skills-journalism) | `dc20f2f` | 4 (`fact-check-workflow`, `source-verification`, `data-journalism`, `web-archiving`) | MIT, Copyright (c) 2025 Joe Amditis |
| [eins78/agent-skills](https://github.com/eins78/agent-skills) | `ebb22c4` | 1 (`pandoc`) | MIT, Copyright (c) 2026 Max Albrecht |
| [Owl-Listener/designer-skills](https://github.com/Owl-Listener/designer-skills) | `42241ae` | 1 (`data-visualization`) | MIT, Copyright (c) 2026 MC Dean |
| [rhavekost/author-toolkit](https://github.com/rhavekost/author-toolkit) | `b5e15ef` | 2 (`narrative-nonfiction`, `prose-mechanics`) | MIT, Copyright (c) 2026 rhavekost |

Changes made on import:
- K-Dense skills: removed the "Citing Scientific Agent Skills" section, which instructed the agent to add the vendor's own paper to the user's manuscript references (a planted instruction). `citation-management`: omitted `scripts/search_google_scholar.py`, which can route requests through random free proxies.
- `typst-creator`: markdown-only (evals and validator scripts omitted). jamditis skills: markdown-only (`agents/openai.yaml` omitted). `pandoc`: tests omitted.
- `narrative-nonfiction`, `prose-mechanics`: the repository-level `references/finding-schema.json` was copied into each skill and the relative path adjusted.

Not imported in this pass:
- Licensing: apcamargo/typst-skills, jwynia/agent-skills and openai/plugins `visualize-data` (no license file); bahayonghang/academic-writing-skills (PolyForm Noncommercial); aktsmm `book-writing-workspace`/`fact-check` (CC BY-NC-SA); netresearch/german-technical-writing-skill and gauravmm `typst-author` (CC BY-SA, not MIT/Apache); Anthropic `doc-coauthoring` (no license file) and `pdf`/`docx` (source-available); K-Dense `matplotlib`/`seaborn` (SKILL.md declares the library licenses, not MIT).
- Scope: Orchestra `academic-plotting` and K-Dense `literature-review` (AI image generation via Gemini/OpenRouter); K-Dense `research-lookup` (paid Parallel/OpenRouter APIs); eins78 `pdf-zine` (installs a script via curl); jamditis `pdf-design` (one organisation's branding and remote upload), `editorial-workflow` (newsroom assignment tracking), `academic-writing` (grant/compliance); christopherkenny `assess-outline` (empirical research papers); K-Dense `peer-review` (reviewing others' manuscripts); Owl-Listener UI typography/grid/critique skills (screen UI, not print).
- Duplicates of skills already in the library: wshobson `avoid-ai-writing`, jamditis `ai-writing-detox`, coreyhaines31 `copy-editing` (covered by `humanizer`, `no-ai-slop` and the new `line-and-copy-editor`); YPares `typst-writer` (already at the root); wshobson accessibility skills.
- Coupled to their own repositories: tobyilee/book-writer (Korean, needs the repo's orchestrator and genre profiles), nolte `lektorat-apply`/`lektorat-auto-revise` (need the repo's spec/ and agents), YPares `research-assistant` (Jinja template placeholders), smerchek `markdown-to-epub` (ebooklib scripts; the `pandoc` skill covers EPUB), buyoung `document-writing` (design-system tooling) and `iterative-self-review`.
- leanpub/ghostai: repository not publicly reachable at review time.
