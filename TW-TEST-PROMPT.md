# Task file: test the TiddlyWiki side of pdfdrill

You are a separate chat or CLI with one job: test how pdfdrill's output works as a TiddlyWiki, and collect the scattered build knowledge into one place. You do not work on OCR, the document model, ink comparison or LaTeX reports.

Owner: Wulf Kolbe. Repository: github.com/WulfKolbe/pdfdrill (branch main).

## 1. The position you test from

The TiddlyWiki is the main product of a drill, not a side export.

- The document model JSON is an internal working format. It needs a pdfdrill installation to be of any use.
- What the owner, an agent or an LLM actually works with is the wiki: one tiddler per object, with maths and every non-textual element transcluded.
- On a TiddlyWiki server each tiddler can be a real Markdown file plus a .meta file holding the other fields. Such a folder is directly readable by an LLM with no wiki software at all.
- A single-file wiki built from that folder carries documents, skills and setup scripts from one sandbox to another.
- For token-efficient LLM input there is the llmtext projection with its maths and symbol table. Concept entries (from the separate conceptdrill project) are the entry points that lead into the full content.

Judge every result by one question: can a person, an agent and an LLM work with this wiki, not merely import it.

## 2. Working rules (strict)

- One step at a time. After each step: report, then stop and wait for the owner's go-ahead.
- Assume nothing works. A claim counts only when a real command, run in a fresh shell, has produced output that you quote.
- Never write "done", "works" or "fixed". Write `Check <name>: passed` or `Check <name>: FAILED — <what was observed>`.
- A check that cannot run is `NOT RUN: <reason>`. It is not a pass.
- Do not comment out or weaken a failing check.
- Before writing any helper, look for an existing command or script (section 4). Reinventing an existing capability is a defect.
- Read .claude/skills/pdfdrill/SKILL.md and CLAUDE.md in the repository before the first pdfdrill command, and follow them.
- Drilled document folders are read-only input. Never re-run drill, model or mathpix on them. Spend no paid API calls.
- This file is long. If your input is limited, the owner will send only "Read TW-TEST-PROMPT.md, do step N".

## 3. Storage rules (strict)

Earlier agents filled the owner's disk with redundant files. Here storage is a test criterion.

- Print `df -h .` and `du -sh <workdir>` at the start and end of every step.
- One work folder for everything. Total budget 200 MB unless the owner raises it. Stop when a step would exceed it.
- No copies where a reference does: use symlinks for Markdown and skill files, and `_canonical_uri` for PDFs and other large files.
- Create no image files. Do not rasterise anything.
- Never keep two copies of the same tiddler array.
- Every report states the size of each artefact it produced, and names any artefact that duplicates information held elsewhere.
- Where you propose a format, say how large it is next to the alternatives and how fast it loads. "Largest and simplest" is not an acceptable default.

## 4. What already exists (read first, do not rebuild)

In the repository:

| Item | Where | What it is |
|---|---|---|
| pdfdrill tiddlers | command | writes `<bibkey>.tiddlers.json`, one tiddler per object, titles `<bibkey>_<TYPE><number>` |
| Title scheme | `TITLE_SHAPES` in `src/docops/projectors/tiddlywiki.py` | the only definition of title shapes |
| `tools/tiddlers_to_md.py` | script | tiddler array to `<title>.md` + `<title>.md.meta`; multi-line fields (LaTeX, SVG, BibTeX, Lean) go to their own side files |
| pdfdrill repoinit, publish | commands | scaffold and build a document-set wiki |
| `src/pdfdrill/repo_templates/tiddlywiki.info` | template | plugins katex, markdown, tiddlyweb, filesystem; build target `$:/core/save/all` |
| `.claude/skills/docset-publish/` | skill | tiddlers.json to a wiki on GitHub Pages, sandbox builds a tarball only |
| pdfdrill llmtext, okf, compressed tiddlers | projections | LLM-facing text forms |
| `src/pdfdrill/tidpath.py` | module | decides which tiddler array belongs to a document |

Outside the repository (delivered in earlier chats, ask the owner for the files):

| Item | Date | Content |
|---|---|---|
| make-md-tiddlers.sh | 2026-06-04 | symlink + .md.meta generator for skill and Markdown files |
| BUILD-DRILLSPACE.md | 2026-08-02 | step-by-step build of a single-file wiki with checks |
| pdfdrill-tw-wiki skill | 2026-09-12 | SKILL.md, references/tiddlywiki-files.md, references/symlink-mirror.md, the script above |
| tw-fs-design.md and the tw dispatcher | 2026-09-04 | tiddlers as files, files as tiddlers, Unix-style commands |
| make_tw_links.py | 2026-06-17 | symlink names built from the full source path, `/` written as `%2F` |
| LaTeX-to-TiddlyWiki transpiler (LATW) | owner's wiki | TypeScript, runs inside the wiki in an HTML tiddler |

## 5. Claims from earlier sessions to re-test

Each of these was observed once, mostly on TiddlyWiki 5.4.1. Treat each as a claim. Record the TiddlyWiki and Node versions you test on.

1. tiddler = fields + text equals `<name>.md.meta` + `<name>.md`. A symlink can supply the .md.
2. A symlinked .md without a .meta file gets its full absolute machine path as title.
3. Re-running the symlink generator keeps `created` and updates `modified`.
4. `tiddlywiki <folder> --build index` writes a single-file wiki whose store contains the text of symlinked files.
5. `--load a.json --load b.json --build index` merges several tiddler arrays.
6. The store is the block `<script class="tiddlywiki-tiddler-store" type="application/json">`. Parse it with a JSON parser directly; HTML-unescaping it first corrupts it.
7. Two save templates are in use: `$:/core/save/all` (repository template) and `$:/plugins/tiddlywiki/tiddlyweb/save/offline` (owner's personal wiki). The second was said to be needed when the folder loads the tiddlyweb plugin. Settle by test which one a folder-built single file needs.
8. A `tiddlywiki.files` descriptor with `text: ""` and `_canonical_uri` keeps a PDF out of the store (0 bytes of text).
9. Keeping inspect pages out of the store took one build from 41.3 MB to 14.57 MB.
10. `[ext[./files/x.pdf]]` resolves relative to the wiki file, so the single file and `files/` must travel together.
11. `$:/palette` and a DisableSandbox setting break silently when written as .tid with a trailing newline; written as JSON tiddlers they hold.
12. `$:/temp/*` tiddlers are not saved.
13. Behind a proxy that rejects `%2F`, sync needs a startup module that rewrites it, declared `after: ["load-modules"]` and `before: ["startup"]`.
14. Two naming conventions for symlinks exist: flattened with `-`, and full path with `%2F`. Report which is reversible and which the repository should adopt.
15. A field named `type` in other formats collides with TiddlyWiki's own `type`.

## 6. Steps

Work folder: `<repo>/work/twtest/` (create it; add nothing to git). Ask the owner for two already-drilled document folders: one paper and one book. Do not choose your own.

**Step 0 — environment.** Print Node, TiddlyWiki and pdfdrill versions, free disk, and whether a network install was needed. Check env: all four values printed.

**Step 1 — inventory.** For every row of section 4, state: present or absent, and one command that proves it (`--help` line, `ls -l`, first docstring line). Check inventory: a table with one evidence line per row.

**Step 2 — census of one tiddler array.** For the paper's tiddlers.json: count tiddlers by title type, by type field and by tag; total bytes; bytes per group; number of tiddlers with empty text; number of transclusions whose target is missing; number of titles not matching the title scheme. Then propose three lists and stop for the owner's decision: content the wiki needs, helper tiddlers it needs (templates), and entries with no use inside a wiki. Do not delete anything yourself. Check census: counts sum to the array length; every tiddler is in exactly one list.

**Step 3 — folder wiki from Markdown files.** Turn the array into .md + .md.meta with the existing script. Start no server. Render three tiddlers with `--render` to text: a paragraph that transcludes a formula, a display equation, a table. Check folder-load: file pairs = tiddler count; no title is an absolute path. Check transclusion: the rendered paragraph contains the formula's content, not the `{{…}}` text.

**Step 4 — readable without TiddlyWiki.** Using only cat, grep and ls on the folder: find one equation by its title, read its LaTeX, and follow one transclusion from a paragraph to its target by hand. Report how many files and bytes had to be read. Check plain-read: the three lookups succeed with file tools alone.

**Step 5 — single-file build.** Build the single file with each of the two save templates of claim 7. Check store-count: tiddlers in the parsed store = Step 3 count plus the system tiddlers you list. Check template: state which template gives a file that carries no leftover server-sync configuration. Rendering in a browser is NOT RUN unless you have one.

**Step 6 — externals by reference.** Add the source PDF by `_canonical_uri` and one skill folder by symlinks with .meta files. Check no-inline: the PDF tiddler's text is 0 bytes and its URI target exists. Check skill-mirror: every skill file is a tiddler with a non-absolute title; no skill file was copied (`find -type l` count = skill file count).

**Step 7 — round trip between two folders.** Unpack the single file's store into a new, empty folder as .md + .md.meta. Compare with the Step 3 folder. Check roundtrip: same titles, same text bytes, same fields, differences listed one by one.

**Step 8 — two documents together.** Load paper and book into one folder. Check no-collision: no title occurs in both; a filter by bibkey returns exactly each document's count; templates exist once, not once per document.

**Step 9 — LLM input.** Run `pdfdrill llmtext` on the paper. Then, by filter or script over the folder, select one paragraph plus the formulas and symbols it uses. Check selection: every formula the paragraph transcludes is in the selection and nothing else is. Report token or byte size against the whole document.

**Step 10 — storage table.** One table for the paper and one for the book: bytes of the tiddler array, the Markdown folder, the single file, the single file gzipped, the compressed tiddler form and llmtext. Name the smallest form that still passes Steps 4 and 7. Check budget: total work folder size is within section 3.

**Step 11 — consolidation proposal.** Write one proposal, as a file in the work folder, for where this knowledge lives in pdfdrill: one skill, one setup script, and the commands that should exist. For each claim of section 5 state: confirmed, refuted or not tested, with the step that showed it. List what in the repository contradicts what you measured (for example the save template). Propose; change no repository file.

## 7. Report format, every step

```
Step N — <name>
Disk: start <free>/<workdir size>, end <free>/<workdir size>
Commands (fresh shell):
  $ <command>            exit=<n>   <the output line that proves the claim>
Checks:
  <name>: passed | FAILED — <observed> | NOT RUN: <reason>
Artefacts: <path> <bytes>   (duplicates: none | <which>)
Unverified: <every assumption and every NOT RUN>
STOP — waiting for go-ahead.
```

## 8. Out of scope

Changing the projector, deleting tiddler kinds, starting a long-running server in a chat sandbox, MultiWikiServer, the inspect page, PDF or EPUB export, and any OCR or ink work. If a finding belongs to one of these, note it in one line under "for the owner" and continue; do not act on it.
