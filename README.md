# Industry and Research Resume LaTeX Template

A compact one-page LaTeX resume template for software engineers, researchers,
graduate students, and technical professionals who need to present both industry
experience and research-oriented work.

The project is designed to work well in two places:

- GitHub, as a clean public template repository.
- Overleaf, as a ready-to-compile LaTeX project.

## Preview

This repository contains source files only. Compile `main.tex` to generate the
PDF preview.

## Features

- One-page resume layout.
- English and Portuguese content files.
- Shared formatting through a single `main.tex` entry point.
- Plain LaTeX structure, easy to customize.
- Compatible with Overleaf using pdfLaTeX.
- GitHub-friendly repository hygiene files.

## Project Structure

```text
resume-template/
|-- .gitattributes
|-- .gitignore
|-- LICENSE
|-- README.md
|-- main.tex
|-- content_en.tex
`-- content_pt.tex
```

| File | Purpose |
| --- | --- |
| `main.tex` | Main file, layout, packages, and language selector. |
| `content_en.tex` | English resume content. |
| `content_pt.tex` | Portuguese resume content. |
| `README.md` | Usage instructions for GitHub and Overleaf. |
| `LICENSE` | MIT license for reuse and adaptation. |

## Use on Overleaf

1. Create a new Overleaf project.
2. Upload all files from this repository, or upload a ZIP of the repository.
3. Set `main.tex` as the main file.
4. Use the `pdfLaTeX` compiler.
5. Edit either `content_en.tex` or `content_pt.tex`.
6. Recompile `main.tex`.

Do not compile `content_en.tex` or `content_pt.tex` directly. They are content
partials loaded by `main.tex`.

## Use Locally

Compile with any standard LaTeX distribution that supports pdfLaTeX:

```bash
pdflatex main.tex
```

If you use `latexmk`:

```bash
latexmk -pdf main.tex
```

## Switching Languages

Open `main.tex` and locate:

```latex
\newif\ifenglish
\englishtrue
% \englishfalse
```

For English:

```latex
\englishtrue
% \englishfalse
```

For Portuguese:

```latex
% \englishtrue
\englishfalse
```

The selected value controls which content file is loaded:

```latex
\ifenglish
  \input{content_en.tex}
\else
  \input{content_pt.tex}
\fi
```

## Customization Checklist

- Replace the candidate name, email, LinkedIn, and GitHub URLs.
- Replace placeholder institutions, companies, dates, and locations.
- Keep bullet points short and results-oriented.
- Adjust section names only in the content files.
- Keep layout commands in `main.tex` unless you want to change the visual style.
- Recompile after each major edit to keep the resume within one page.

## Publishing on GitHub

Recommended repository settings:

- Use this repository as a template repository if you want others to fork it
  easily.
- Keep generated LaTeX auxiliary files out of Git. The `.gitignore` already
  covers common build artifacts.
- Avoid committing personal PDFs unless you intentionally want a public preview.
- Add screenshots or a compiled sample PDF only if the content is generic.
- Keep personal resume data out of the default template files.

## Target Audience

- Software engineers.
- Full-stack developers.
- M.Sc. and Ph.D. students.
- Research engineers.
- Applied AI/ML engineers.
- Technical professionals applying to both industry and research roles.

## Inspiration

Inspired by:

- FAANGPath Resume Template: https://www.faangpath.com/
- Resume layouts and career guidance shared by Sofhia Souza:
  https://www.linkedin.com/in/sofhiasouza/

## License

This project is available under the MIT License. See `LICENSE`.

## Maintainer

Adapted and maintained by Alecsander Matos.
