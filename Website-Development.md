**A practical map of the onConsensus website, its content model, and its build workflow.**

This page describes the repository at commit [`118a7d0`](https://github.com/onConsensus/website/commit/118a7d00fbfd9378490b2712b922735c64b1c712), inspected on **3 December 2026**. Check current source files before applying these instructions after a structural change. This is a documentation review; it does not claim that a build or deployment was run for the wiki.

## Architecture

The site uses Jekyll, Liquid templates, Sass, and browser JavaScript. Ruby dependencies are declared in the [Gemfile](https://github.com/onConsensus/website/blob/118a7d00fbfd9378490b2712b922735c64b1c712/Gemfile), including the GitHub Pages gem and supported plugins. The basic development server uses Ruby and Bundler. Auxiliary deployment and PDF workflows also use Node, Playwright, and Python tools; “static site” does not mean every automation is Ruby-only. See the actual [deployment workflow](https://github.com/onConsensus/website/blob/118a7d00fbfd9378490b2712b922735c64b1c712/.github/workflows/deploy.yml).

| Path | Purpose |
| --- | --- |
| `_posts/` | Dated editorial articles; configured routes use `/feed/:slug` |
| `_papers/` | Annotations of external research papers; routes use `/papers/:name/` |
| `_authors/`, `_series/`, `_lists/`, `_pages/` | Authors, series, curated reading lists, and standalone pages |
| `_data/` | Taxonomy, content schemas, glossary, artwork, provenance, and generated indexes |
| `_layouts/`, `_includes/` | Shared page structures and Liquid components |
| `_sass/`, `assets/css/main.scss` | Styles and design tokens |
| `js/`, `assets/katex/`, `assets/fonts/` | Browser behavior, mathematical rendering, and local assets |
| `scripts/` | Metadata generation, validation, audio, print, and other build helpers |
| `.github/workflows/` | Editorial checks, site build, publication, previews, and auxiliary outputs |
| `admin/` | Decap CMS configuration |

The collection and routing definitions are in [_config.yml](https://github.com/onConsensus/website/blob/118a7d00fbfd9378490b2712b922735c64b1c712/_config.yml). The [README](https://github.com/onConsensus/website/blob/118a7d00fbfd9378490b2712b922735c64b1c712/README.md) and [replit.md](https://github.com/onConsensus/website/blob/main/replit.md) provide additional project context.

## Local preview

From a checkout, with Ruby and Bundler installed:

```bash
bundle install
bundle exec jekyll serve --host 0.0.0.0 --port 5000
```

For a production-mode compilation:

```bash
JEKYLL_ENV=production bundle exec jekyll build
```

Jekyll writes to `_site/`. A successful local compilation is useful feedback but does not reproduce every CI generation step, external dependency, or auxiliary artifact. For a full reproduction, follow the exact workflow revision you are investigating. The inspected CI uses Ruby 3.2.

## Content validation

The content contract is documented in [_data/schemas.yml](https://github.com/onConsensus/website/blob/118a7d00fbfd9378490b2712b922735c64b1c712/_data/schemas.yml) and enforced by [scripts/validate_frontmatter.rb](https://github.com/onConsensus/website/blob/118a7d00fbfd9378490b2712b922735c64b1c712/scripts/validate_frontmatter.rb). The validator checks required fields, types, and references between collections. When adding a field, update the schema and the validator's type map together.

Useful checks from the editorial workflow are:

```bash
ruby scripts/validate_frontmatter.rb
ruby scripts/test_validator.rb
ruby scripts/test_timestamps.rb
```

The [editorial workflow](https://github.com/onConsensus/website/blob/118a7d00fbfd9378490b2712b922735c64b1c712/.github/workflows/editorial.yml) also runs Vale with the project's prose rules. These checks do not independently establish the truth of technical claims; source review remains necessary.

## Mathematics and illustrations

On website pages that use equations, enable `math: true` and follow the current README's double-dollar syntax. The inspected configuration has kramdown emit explicit math delimiters, which the local KaTeX integration renders. Ordinary single dollar signs remain useful for currency. GitHub wiki rendering is separate: inspect its own preview when adding math or Mermaid diagrams.

The article-image manifest `_data/article_images.yml` stores artwork paths, thumbnails, dimensions, alternative text, and captions. Path-specific defaults in `_config.yml` provide social-preview images. Schema comments describe full-size 1280 × 720 artwork and 640-pixel-wide thumbnails. Keep these mappings consistent and preserve existing source-to-timestamp associations. See the [schema notes](https://github.com/onConsensus/website/blob/118a7d00fbfd9378490b2712b922735c64b1c712/_data/schemas.yml).

## Understand the workflows

| Workflow | Observed role | Relevant limitation |
| --- | --- | --- |
| `editorial.yml` | Prose linting, metadata validation, validator self-tests, and timestamp association tests | Passing checks does not imply editorial approval |
| `build-check.yml` | Generates supporting metadata, checks permanent identifiers, builds Jekyll, and runs htmlproofer | External-link checks and some auxiliary artifact paths are excluded |
| `deploy.yml` | Builds the Pages artifact, checks embargo gating, renders list PDFs, and publishes | It runs independently of `build-check`; this page does not assert a deployment gate that the file does not contain |

The deployment schedule in the inspected source is hourly, in addition to pushes to `main` and manual dispatch. A scheduled workflow is not an exact publication-time guarantee. If an embargo depends on a fresh build, verify the completed deployment and the rendered public page. The inspected [build-check](https://github.com/onConsensus/website/blob/118a7d00fbfd9378490b2712b922735c64b1c712/.github/workflows/build-check.yml) also runs a daily health check.

## Repository identity and CMS configuration

The repository documented here is **`onConsensus/website`**. At the inspected commit, `_config.yml` and `admin/config.yml` still contain **`onConsensus/onconsensus`** repository references. Treat this as a configuration mismatch to verify before relying on generated GitHub links or CMS publishing. The wiki does not claim the CMS is configured for this repository or silently change those settings. The exact [CMS backend configuration](https://github.com/onConsensus/website/blob/118a7d00fbfd9378490b2712b922735c64b1c712/admin/config.yml) is the evidence.

## Troubleshooting by symptom

| Symptom | First place to inspect |
| --- | --- |
| A paper link points back to itself | Check that the external link uses `paper_url`, not Jekyll's `url` |
| A post fails metadata checks | Compare required fields and author/section references with the schema |
| An equation is literal text | Check the page's math setting, delimiter syntax, and rendering script |
| Local build passes but CI fails | Read the first failed generator or validation step before debugging layout code |
| An edited article's timestamp no longer verifies | Inspect source-byte changes and the source-to-proof mapping; do not claim the old proof covers new bytes |
| An update is missing from the website | Verify the commit, deployment artifact, successful publish, and public response separately |

Wiki pages live in the wiki's own Git repository and are edited independently of the Jekyll source, as described in [GitHub's wiki documentation](https://docs.github.com/en/communities/documenting-your-project-with-wikis/adding-or-editing-wiki-pages). Publishing this wiki does not itself deploy a new website article.

[Contributing](https://github.com/onConsensus/website/wiki/Contributing) · [Home](https://github.com/onConsensus/website/wiki/Home)
