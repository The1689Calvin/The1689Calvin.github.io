# The 1689 Calvin

GitHub Pages builds this site with Jekyll. Edit scripture.md to revise the opening study.

To add a journal entry, create a file such as _posts/2026-01-15-inspection.md using the actual publication date. Begin with this header and write Markdown below it.

```yaml
---
layout: default
title: First inspection
section: Hardware
theme: terminal
---
# First inspection
```

Use Hardware, OS or Theology for section. Omit theme for theology. Each section lists matching posts automatically.

## Preview on macOS

With Ruby and Bundler installed, run these commands from the repository root.

```sh
bundle install
bundle exec jekyll serve --livereload
```

Open http://localhost:4000 and press Control+C in the terminal to stop the server.

## Add a cigar review

Create a Markdown file under _posts using the publication date and a short name, such as _posts/2026-01-15-cigar-name.md. Replace the example text below. The journal automatically lists posts with section set to Cigars.

```markdown
---
layout: default
title: "Brand and blend"
section: Cigars
---
# {{ page.title }}

**Size and origin** — Vitola, length, ring gauge and country.

**Construction** — Wrapper, draw and burn.

**Tasting notes** — Opening, midpoint and finish.

**Final thoughts** — What stood out? Would you revisit it?
```
