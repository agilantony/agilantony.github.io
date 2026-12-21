# Writing samples - Agil Antony

22 technical writing samples in 8 categories, grouped by documentation type.
Published as a website at <https://agilantony.github.io>.

## Start here

**To read the samples**, go to <https://agilantony.github.io>. Everything is
rendered as formatted web pages, which is easier than reading Markdown source.

**To browse the source**, use the table below. Each category folder has its own
README listing what is inside.

## How this repository is organised

| Documentation type | Samples | Browse here | Read online |
|---|---|---|---|
| AI and automation | 6 | [`samples/ai-and-automation/`](./samples/ai-and-automation/) | [link](https://agilantony.github.io/samples/ai-and-automation/) |
| Git workflow | 1 | [`samples/git-workflow/`](./samples/git-workflow/) | [link](https://agilantony.github.io/samples/git-workflow/) |
| Command-line reference guide | 1 | [`samples/command-line-reference/`](./samples/command-line-reference/) | [link](https://agilantony.github.io/samples/command-line-reference/) |
| Quick reference guide | 6 | [`samples/quick-reference/`](./samples/quick-reference/) | [link](https://agilantony.github.io/samples/quick-reference/) |
| Feature documentation | 4 | [`samples/feature-documentation/`](./samples/feature-documentation/) | [link](https://agilantony.github.io/samples/feature-documentation/) |
| Troubleshooting guide | 2 | [`samples/troubleshooting/`](./samples/troubleshooting/) | [link](https://agilantony.github.io/samples/troubleshooting/) |
| Service description | 1 | [`samples/service-description/`](./samples/service-description/) | [link](https://agilantony.github.io/samples/service-description/) |
| Release notes | 1 | [`samples/release-notes/`](./samples/release-notes/) | [link](https://agilantony.github.io/samples/release-notes/) |

## Folder layout

```
index.md                  Portfolio landing page -> agilantony.github.io
README.md                 This file
_config.yml               Site theme and configuration
.gitignore                Excludes local Jekyll build output
samples/
  <category>/
    index.md              Category landing page
    README.md             Category contents, for browsing on GitHub
    <sample>.md           A writing sample
```

## How to find a sample

Three routes, depending on what you know:

- **By documentation type** - pick a category from the table above.
- **By reader need** - every sample states the user story it answers, on both
  the landing page and the sample itself.
- **By contributing team** - the "Contributed to" column records whether a
  sample went to RHACS documentation, OpenShift Data Foundation documentation,
  the CCS team, or the CCS toolbox team.

## Naming convention

One Markdown file per sample, kebab-case, named for the sample rather than the
product version. Each file opens with YAML front matter carrying its title,
category, user story, and contributing team. On the published site a file named
`telemetry-guide.md` is served as `telemetry-guide.html`.

## Attribution

Samples drawn from Red Hat product documentation remain copyright Red Hat, Inc.
and are reproduced here as writing samples. Each page carries an attribution
line.
