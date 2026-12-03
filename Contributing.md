**Help readers understand a mechanism, trace a claim to evidence, or reproduce a result.**

There are two contribution surfaces: this GitHub wiki and the publication at [onconsensus.com](https://onconsensus.com/). A wiki edit updates learning documentation. Website articles, annotated papers, templates, and styles live in the [main repository](https://github.com/onConsensus/website) and follow its pull-request workflow. GitHub documents the wiki's separate editing and Git workflow in [Adding or editing wiki pages](https://docs.github.com/en/communities/documenting-your-project-with-wikis/adding-or-editing-wiki-pages).

## Pick a focused contribution

| Contribution | Include |
| --- | --- |
| Factual correction | Page, exact claim, primary source, and proposed replacement |
| Clearer explanation | The confusing passage, intended audience, and a worked example |
| Protocol guide | Failure and timing model, mechanism, safety argument, liveness conditions, and limitations |
| Research annotation | Faithful bibliographic metadata, established result, assumptions, and open questions |
| Experiment report | Implementation version, workload, fault schedule, raw artifacts, and measurement definitions |
| Website improvement | Reproduction steps or screenshots, changed files, and relevant validation |

Use [repository issues](https://github.com/onConsensus/website/issues) when you cannot edit the wiki. The repository supplies [pitch](https://github.com/onConsensus/website/blob/main/.github/ISSUE_TEMPLATE/pitch.md) and [correction](https://github.com/onConsensus/website/blob/main/.github/ISSUE_TEMPLATE/correction.md) templates for publication work. Observe the [Code of Conduct](https://github.com/onConsensus/website/blob/main/CODE_OF_CONDUCT.md).

## Suggested wiki page structure

Start with the reader's question and a short explanation in ordinary language. Define prerequisites and assumptions before introducing notation. Describe the mechanism, show a concrete execution, and explain a failure or boundary case. Finish with questions the reader can answer, primary sources, and links to related pages.

For mathematical claims, define every symbol and connect the formula to the mechanism. For diagrams, explain what the arrows and states mean. Use tables for exact comparisons. A diagram should communicate ordering, branching, or a relationship that is harder to see in prose.

## Evidence and attribution

Prefer original papers, specifications, official implementation documentation, and reproducible artifacts. Put a citation near the claim it supports. For a changing specification, record a version, tag, commit, or retrieval date. Separate an author's claim from an independently reproduced observation. Never invent a benchmark, quotation, incident, reviewer, or approval.

This approach follows the publication's [sourcing principles](https://onconsensus.com/ethos/#sourcing) and [standards](https://onconsensus.com/standards/). The [research library](https://github.com/onConsensus/website/wiki/Research-Library) is a starting point for literature, not a substitute for reading the relevant sections.

## Publication articles and human bylines

The existing publication [AI policy](https://onconsensus.com/standards/#ai) restricts generated analytical prose under human article bylines and requires labeling generated illustrations. Its publication process also calls for a second editor's review. This wiki's initial edition is explicitly labeled AI-assisted educational documentation; it does not claim that a named human wrote or approved its pages.

Do not copy a wiki page into the publication under a human byline and assume it has passed those editorial requirements. The publication's existing standards remain the authority for article authorship, conflicts, review, and corrections. This wiki does not revise them.

## Creating a website article

Add a Markdown file to `_posts/` named `YYYY-MM-DD-slug.md`. The required metadata is `title`, `author`, `date`, and `section`; the author must match an actual `_authors/` entry. The allowed sections are governance, research, development, cryptography, culture, and dispatches. Use the current [_data/schemas.yml](https://github.com/onConsensus/website/blob/main/_data/schemas.yml) and [pull-request checklist](https://github.com/onConsensus/website/blob/main/.github/PULL_REQUEST_TEMPLATE.md) rather than inventing fields.

An annotated paper belongs in `_papers/`. Preserve the external paper's title and authors. Use `paper_url` for its source link and `annotator` for the contributor's author slug. A paper's researchers and its annotator are distinct. If you include an abstract, verify the quotation and the applicable reuse rights; an original short summary in the notes is often more useful. See the [README's paper guide](https://github.com/onConsensus/website/blob/main/README.md#adding-an-annotated-paper).

## Corrections, stable links, and images

For a substantive wiki correction, use a descriptive edit message and add a dated correction note when readers need to understand the earlier error. Preserve established page slugs when possible. Website article corrections use the existing `corrections` metadata and editorial process; do not confuse a Git commit message with the public corrections record.

For article illustrations, follow the image manifest in `_data/article_images.yml` and the associated schema notes. Supply useful alternative text, a caption identifying generated artwork when applicable, and the correct social-preview configuration. Changing the manifest avoids unnecessary changes to timestamped article source. The [website development guide](https://github.com/onConsensus/website/wiki/Website-Development) explains the relevant files.

## Before asking for review

Read the page aloud for unexplained terms. Check every internal link and the strongest factual claims against their sources. Inspect formulas, tables, and diagrams in the rendered page. For website changes, run the applicable checks documented in [Website development](https://github.com/onConsensus/website/wiki/Website-Development). State what you verified and what you could not verify.

The repository distinguishes editorial-content and code licenses; consult [LICENSE](https://github.com/onConsensus/website/blob/main/LICENSE), [LICENSE-CONTENT](https://github.com/onConsensus/website/blob/main/LICENSE-CONTENT), and [LICENSE-CODE](https://github.com/onConsensus/website/blob/main/LICENSE-CODE) before reusing material. A citation does not itself grant permission to reproduce an entire paper or image.

[Home](https://github.com/onConsensus/website/wiki/Home) · [Website development](https://github.com/onConsensus/website/wiki/Website-Development)
