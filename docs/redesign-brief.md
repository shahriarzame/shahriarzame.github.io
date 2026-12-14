# Redesign brief

Status: agreed direction, December 2026. Nothing in this brief is built yet.
Mockup of the agreed look: https://claude.ai/artifact/11NxqkyCKfb5kyh2zqbWH2 (private to the owner).

This brief is the reference for everyone, human or agent, who builds the new site. When a
build decision contradicts it, change the brief first, in the same pull request.

## 1. What the site is

One house with two rooms.

- **The house** is the academic site: research, publications, projects, teaching material,
  news, CV and contact. It is public.
- **The writing room** holds poems, songs, prose, translations and stories, in Bangla and
  English. It has an **open** part, which is public, and an **inner** part for invited
  members.

The guiding idea comes from Gwern Branwen's description of his own site: the intended
reader
is a future self who is intelligent and interested but has forgotten. Pages are therefore
kept, dated, revisited and annotated rather than replaced.

## 2. Decisions

| Topic | Decision | Reason |
|---|---|---|
| Framework | Astro | Component files that agents read and write well, typed content collections, interactive islands for the Learning pages. Wowchemy is pinned to Hugo 0.119 and has no upgrade path. |
| Hosting | Cloudflare Pages, with Workers for server functions | Free static hosting plus the server pieces the contact form, assistant and members area need. GitHub Pages serves static files only. |
| Domain | `shahriarzame.com`, registered at Cloudflare | One account for registrar, DNS, hosting and access control. |
| Repository | A new **private** GitHub repository | Drafts and inner-room pieces would be readable by anyone in a public repository, whatever the website shows. |
| Look | Gwern.net structure with Tufte CSS typography | Hover previews, backlinks, tags, a metadata header and margin sidenotes. Chosen by the owner after comparing examples. |
| Writing room | Same grid and features, warmer light | "A different room in the same house." |
| Writing interface | Obsidian on the content folder | Plain Markdown files, `[[wikilinks]]` that become backlinks and previews. |
| Members | Cloudflare Access with one-time email codes | No passwords and no member database. The free plan covers up to 50 users. |
| Locked pieces in public | Chosen per piece with the `teaser` field | The owner wants to decide piece by piece whether a non-member sees nothing, the title, or the title and summary. |
| Request access | Open to anyone, linked from the writing index | Every request still needs the owner's approval. |
| Assistant | Answers from public professional content only | It must never read the writing room, so it cannot leak inner pieces or speak about the owner's beliefs. |
| Media | Curated embeds from SoundCloud and YouTube, loaded on click | Platforms carry the licensing for covers. Nothing from YouTube loads before a visitor presses play. |
| Copy | Lean | Every sentence must add something that the structure, a tag or a link does not already say. |

## 3. Architecture

```
Obsidian (local) --git push--> private GitHub repo --build--> Cloudflare Pages
                                      |                          |-- static pages (house, open writing)
                     GitHub Actions --+                          |-- /inner/*  behind Cloudflare Access
                     (ORCID, YouTube, CV sync)                   |-- Workers: /api/contact, /api/ask, /api/request-access
```

- Every push to a branch gets a Cloudflare preview URL. Merging to `main` deploys.
- Workers secrets (Anthropic API key, mail credentials, Cloudflare API token) live in Cloudflare,
  never in the repository.
- The old `shahriarzame.github.io` repository stays alive as redirect stubs (see section 10).

## 4. Site map

House:

| Path | Content |
|---|---|
| `/` | One or two sentence introduction, research themes, recent publications, news, assistant |
| `/research/<theme>/` | Theme pages that gather papers, projects, talks and Learning pages by tag |
| `/publications/`, `/publications/<slug>/` | Grouped by year; one page per paper |
| `/projects/<slug>/` | Long-form project pages |
| `/learning/` | Interactive teaching pages (the three existing HTML pages, then more) |
| `/news/` | Conferences, prizes and visits. Replaces today's "Blog". |
| `/cv/` | CV in a PDF.js viewer with a download button |
| `/contact/` | Form and assistant |
| `/gallery/` | Kept if the owner wants it; to decide |
| `/tags/<tag>/` | Everything carrying the tag, across sections |

Writing room:

| Path | Content |
|---|---|
| `/writing/` | Index by form (poems, translations, prose, songs, stories) and by thread |
| `/writing/<slug>/` | One open piece |
| `/writing/threads/<thread>/` | Pieces on one theme: consciousness, attractors, oneness, the Creator, and so on |
| `/inner/` and `/inner/<slug>/` | Members only, enforced by Cloudflare Access on the whole path |
| `/writing/enter/` | Request-access form |

The name of the room is open (section 13). The path `/writing/` can change with it.

## 5. Content model

Astro content collections, each with a schema. A build fails on a missing required field,
which replaces today's `check-frontmatter.ps1`.

**publication**: `title`, `authors` (list, owner marked), `venue`, `volume`, `year`, `date`,
`doi`, `abstract`, `summary` (one sentence, used in popups), `tags`, optional `pdf`, `code`,
`data`, `slides`, `source` (`orcid` or `manual`).

**project**: `title`, `summary`, `status` (`ongoing` or `finished`), `period`, `funding`,
`partners`, `tags`, `related` (publication slugs).

**news**: `title`, `date`, `summary`, `tags`, optional `image`.

**learning**: `title`, `summary`, `tags`, `entry` (path to the interactive HTML).

**piece** (writing room):

| Field | Meaning |
|---|---|
| `title` | As written, in its own script |
| `form` | `poem`, `translation`, `prose`, `song`, `story` |
| `language` | `bn`, `en`, or both for bilingual pages |
| `written` | Date of writing. May be approximate (`circa: true`). |
| `published` | Date first shown on this site |
| `tended` | Date of the last revision or later note |
| `stage` | `seed`, `budding`, `evergreen`. Stories use `seed`, `story`, `treatment`, `screenplay`, `film`. |
| `room` | `open` or `inner` |
| `teaser` | Inner pieces only: what the public index shows. `none` (invisible to non-members), `title`, or `summary` (title and summary line). Default `none`. Chosen per piece. |
| `threads` | Themes, used for the thread pages |
| `original` | For translations: original title, author, and whether permission to show the original is held |
| `media` | For songs and films: platform, id, `kind` (`original` or `cover`) |
| `summary` | One line for the index and popups |

Inner pieces live in a separate folder (`src/content/inner/`), so that no listing, feed or
index can include them by accident.

## 6. Page types

1. Home
2. Publication
3. Project
4. Theme and tag listing
5. News item and news list
6. Learning index and wrapper for an interactive page
7. CV viewer
8. Contact
9. Writing index
10. Poem, single language
11. Poem or translation, bilingual (two columns, one column on phones)
12. Prose piece
13. Song or film (embed on click, plus the story around it)
14. Story, showing its stage path
15. Inner piece (same layouts as 10 to 14, under `/inner/`)
16. Request access

## 7. Visual system

Values are taken from the mockup and are the starting point, not final.

**Layout.** One reading column of 38rem. On screens 1000px and wider, a right margin of
15.5rem holds sidenotes. On narrower screens a sidenote opens inline when its number is
tapped (the Tufte CSS checkbox pattern). Side gutter at least 16px.

**Type.**

| Role | House | Writing room |
|---|---|---|
| Body | Source Serif 4 | EB Garamond |
| Headings | Source Serif 4, small caps for section heads | EB Garamond, regular weight |
| Labels, UI | IBM Plex Sans | IBM Plex Sans |
| Metadata | IBM Plex Mono | IBM Plex Mono |
| Bangla | Tiro Bangla, falling back to Noto Serif Bengali | Same |

**Colour tokens.**

| Token | House light | House dark | Room light | Room dark |
|---|---|---|---|---|
| paper | `#fcfcfa` | `#121417` | `#fffff8` | `#0c1120` |
| ink | `#17191d` | `#e5e7eb` | `#2b2824` | `#ebe5d8` |
| muted | `#5c636e` | `#9aa2ad` | `#776f64` | `#a39b8c` |
| rule | `#dadde2` | `#2b2f36` | `#e7e1d3` | `#232a3c` |
| accent | `#1e4f8a` | `#8fb6ea` | `#3d5e90` | `#aec8f0` |
| note background | `#f3f4f1` | `#191c20` | `#f7f3e8` | `#121a2e` |

The room switch is a class on `body`. Moving between rooms crossfades the background over
half a second, and not at all under `prefers-reduced-motion`.

**Shared components.**

- *Metadata header*: a ruled band of label and value pairs in mono. Papers show published,
  venue, DOI and status. Pieces show written, published, tended, stage and room.
- *Popup*: on hover (desktop) or first tap (touch). Shows kind, title, byline, summary and an
  Open link. Content comes from the target's `summary`, never from its body.
- *Backlinks*: "Linked from" at the end of a page, with the sentence around each link.
- *Tags*: small outlined labels below the metadata header.
- *Growth stage*: an outlined dot (seed), half-filled (budding) or filled (evergreen).
- *Later note*: a tinted block with a left rule and a dated label, for notes added to an old
  piece. It never edits the original text.
- *Lock label*: "inner", shown on locked entries in the writing index.

## 8. Features

**Wikilinks, backlinks, popups.** A remark plugin resolves `[[slug]]` and `[[slug|text]]` at
build time, records every link, and writes one JSON file of popup data and backlinks per
page. A broken wikilink fails the build.

**Sidenotes.** Markdown footnotes render as sidenotes. A second syntax for unnumbered margin
notes is optional.

**ORCID import.** A weekly GitHub Action reads the public ORCID record
(`0000-0002-7323-9771`, which already works without a key). For every DOI with no publication
page, it fetches metadata from Crossref, drafts the page with `source: orcid`, and opens or
refreshes one pull request, following the pattern of `sync-cv.yml`. Peer reviews become a
"Reviewer for" list by journal and year.

**YouTube import.** The same job reads the channel feed and drafts a song or film piece for
each new video, as `stage: seed` and `room: open` but unlisted until the owner sets a summary.

**CV.** `/cv/` renders the PDF with PDF.js. The CV sync workflow moves to the new repository
unchanged in substance; the three load-bearing details documented in `CLAUDE.md` stay.

**Embeds.** A thumbnail with a play button. The player (`youtube-nocookie.com` or the
SoundCloud widget) loads only after a click.

**Contact.** A form posts to a Worker, which checks Cloudflare Turnstile and sends an email to
the owner. No message is stored on the site.

**Assistant.** A Worker calls Claude with the house's public text in the system prompt (the
corpus is small enough that no retrieval step is needed). Rules:

- labelled as an AI assistant on every answer;
- answers only from the supplied pages and says when it does not know;
- never receives writing-room content, open or inner;
- can draft a message to the owner, which the visitor confirms and sends through the contact
  Worker;
- rate limited per visitor, protected by Turnstile, with a monthly spending cap set in the
  Anthropic console.

**Members.** Cloudflare Access protects `/inner/*` with an email allow list and one-time
codes. The request-access form is public and protected by Turnstile and a rate limit. It
sends the owner an email with an Approve link. The link calls
a Worker that adds the address to the Access group through the Cloudflare API and emails the
person that they are in. If the circle grows past 50, replace Access with a magic-link login
in a Worker, without changing the reader's side.

## 9. Writing workflow

The Obsidian vault is the repository's content folder, `src/content/`.

```
src/content/
  publications/  projects/  news/  learning/
  writing/
    poems/  translations/  prose/  songs/  stories/
  inner/
  inbox/        not built; raw fragments and phone captures
  templates/    not built; one template per form with the front matter filled in
```

1. Create a piece from its template.
2. Write. Link with `[[`.
3. Publish with the Obsidian Git plugin, or hand the piece to an agent, which checks front
   matter, links and Bangla layout and opens a pull request.
4. Check the Cloudflare preview URL, then merge.

## 10. Migration

1. **Inventory** of what moves: 5 publications (including the 2024 master's thesis), 1
   project (SEE-FAr), 5 news posts, the gallery, the Learning page and its 3 interactive
   HTML files, the CV and `resume.pdf` alias, and the Search Console verification file. The
   legacy sections (teaching, data, notes in R) stay archived and are not migrated.
2. **URL map** from every old path to its new path, kept in the repository.
3. **Redirects.** Cloudflare `_redirects` handles old paths on the new domain. The old GitHub
   Pages repository is reduced to one stub page per old URL with a canonical link and an
   immediate refresh to the new address, so external links keep working.
4. **Checks.** Astro schemas replace `check-frontmatter.ps1`. A link checker runs on the built
   site in pull requests. Required checks are re-created on the new repository's `main`.
5. **Outside links** to update after cutover: Google Scholar, ORCID, LinkedIn, ResearchGate,
   GitHub profile, TUM staff page, email signature, CV header.
6. **Analytics.** Decide between keeping GA4 and moving to Cloudflare Web Analytics, which sets
   no cookies.

## 11. Build phases

Each phase ends with a deploy that someone can click through.

| Phase | Scope | Done when |
|---|---|---|
| 0 | Domain, private repository, Cloudflare Pages project, Astro skeleton with the visual tokens | An empty styled page loads at `shahriarzame.com` |
| 1 | House at parity: all inventory content, home, publications, projects, news, Learning, CV viewer | Every current page has a new equivalent |
| 2 | Gwern features: popups, backlinks, tags, sidenotes, metadata header, theme pages | Hovering any internal link shows a preview |
| 3 | Automation: ORCID and YouTube imports, CV sync moved, PR checks | A test DOI produces a correct draft pull request |
| 4 | Writing room, open part: layouts for every piece type, Bangla type, first curated pieces | Three real pieces published |
| 5 | Inner room: Access, request and approve flow | A test member gets in; a non-member does not, and no inner text appears in any public file |
| 6 | Contact form and assistant | Form email arrives; assistant answers within its rules |
| 7 | Cutover: redirects, outside links, old site reduced to stubs | Every old URL lands on its new page |

## 12. Privacy and rights

- **Leak check for the inner room.** No inner body text may appear in public output:
  listings, tag and thread pages, popup and backlink JSON, RSS, sitemap, search index or the
  assistant's corpus. Titles and summaries appear only where the piece's `teaser` allows, and
  only in the writing index. Phase 5 adds a build test that searches the public output for
  every inner slug, for the titles of `teaser: none` pieces, and for the summaries of pieces
  whose teaser is not `summary`.
- **Other people.** Pieces that name family members or others are reviewed by the owner
  before they are published, in either room.
- **Covers and translations.** Covers are only embedded from their platforms. A translation of
  copyrighted lyrics, such as Biri, is published only with the rights holder's permission;
  until then the original-language column stays empty.

## 13. Open questions

1. Name of the writing room. "Sirius", the owner's music name, is a candidate.
2. Whether the gallery stays.
3. Analytics: GA4 or Cloudflare Web Analytics.
4. Final bio and other copy, to be rewritten leaner by the owner.
5. Which songs are original compositions.

## 14. References

Sites the design draws on, checked live in December 2026:

- Gwern.net design notes: https://gwern.net/design
- Tufte CSS: https://edwardtufte.github.io/tufte-css/
- Maggie Appleton on digital gardens and growth stages: https://maggieappleton.com/garden-history
- Andy Matuschak's working notes: https://notes.andymatuschak.org
