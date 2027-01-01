---
title: Citation
teaching: 2
exercises: 0
---

::::::::::::::::::::::::::::::::::::::: objectives

- Explain why providing citation information in a repository matters for credit
  and reproducibility.
- Make your repository easy to cite with a `CITATION.cff` or `CITATION` file.

::::::::::::::::::::::::::::::::::::::::::::::::::

:::::::::::::::::::::::::::::::::::::::: questions

- Why should I provide citation information for my work?
- How can I make my work easier to cite?

::::::::::::::::::::::::::::::::::::::::::::::::::

Software and scripts are central to modern research, yet they are often hard to
cite consistently. As Mike Jackson explains in
[*How to cite and describe software*](https://www.software.ac.uk/publication/how-cite-and-describe-software),
citing only an associated journal article is often not enough: many research
tools have no dedicated paper, and even when one exists, the version of the
software used in an analysis may differ from the version described in the paper.
Adding explicit citation metadata to your repository helps others credit
contributors and record the exact version they used, especially when releases
are archived with a persistent DOI (see the [Hosting](13-hosting.md) episode).

The recommended way to provide this metadata is to add a
[Citation File Format (`CITATION.cff`)](https://citation-file-format.github.io/)
file at the root of your repository. CFF is a standardized, human- and
machine-readable YAML format for software and datasets:

```yaml
cff-version: 1.2.0
message: "If you use this software, please cite it using these metadata."
title: "My Research Software"
authors:
  - family-names: "Doe"
    given-names: "Jane"
version: "1.0.0"
date-released: "2025-05-01"
license: "MIT"
repository-code: "https://github.com/example/my-research-software"
```

Including a `CITATION.cff` file integrates with common research tools:

- On GitHub, it automatically enables a
  ["Cite this repository" sidebar widget](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-citation-files)
  with ready-to-copy APA and BibTeX snippets.
- When you
  [archive GitHub releases on Zenodo](https://docs.github.com/en/repositories/archiving-a-github-repository/referencing-and-citing-content),
  Zenodo reads the metadata from `CITATION.cff`, and reference managers such as
  Zotero can import it directly.
- You can create and update a `CITATION.cff` file using the
  [cffinit](https://citation-file-format.github.io/cff-initializer-javascript/)
  web tool, and optionally include a `preferred-citation` (such as an associated
  journal article) when one exists.

Some projects also (or instead) include a plain-text `CITATION` or
`CITATION.txt` file with human-readable instructions and a
[BibTeX](https://www.ctan.org/pkg/bibtex) or
[BibLaTeX](https://www.ctan.org/pkg/biblatex) entry, such as the archived
[Software Carpentry `CITATION` file](https://github.com/swcarpentry/website-archive/blob/gh-pages/CITATION).
When no umbrella paper or book exists for a project, BibLaTeX provides a
dedicated `@software` entry type for citing software directly. Because tools
such as GitHub and
[`cffconvert`](https://github.com/citation-file-format/cffconvert) can generate
BibTeX entries from `CITATION.cff`, maintaining a `CITATION.cff` file avoids
keeping multiple formats in sync by hand.

## Further Reading

- Mike Jackson,
  [*How to cite and describe software*](https://www.software.ac.uk/publication/how-cite-and-describe-software),
  Institute for Research Software.
- Smith AM, Katz DS, Niemeyer KE, FORCE11 Software Citation Working Group
  (2016), *Software citation principles*, PeerJ Computer Science 2:e86,
  [https://doi.org/10.7717/peerj-cs.86](https://doi.org/10.7717/peerj-cs.86).
- *The Turing Way* chapter on
  [Making Research Objects Citable](https://book.the-turing-way.org/communication/citable/citable-cite/).

:::::::::::::::::::::::::::::::::::::::: keypoints

- Provide explicit citation metadata so others can credit contributors and
  record the exact software version they used.
- Add a `CITATION.cff` file to give both humans and tools (such as GitHub,
  Zenodo, and Zotero) standardized citation metadata.
- Plain-text `CITATION` files and BibTeX/BibLaTeX entries (including the
  BibLaTeX `@software` type) can also specify how to cite a project.

::::::::::::::::::::::::::::::::::::::::::::::::::
