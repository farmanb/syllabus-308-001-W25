# Math 308 – 001: Introduction to Linear Algebra

Syllabus for Math 308, Section 001, Winter 2025, at **Louisiana Tech University**, written in [PreTeXt](https://pretextbook.org/documentation.html).

The course uses standards based grading. This repository follows the layout and conventions of the [`farmanb/syllabus-sbg`](https://github.com/farmanb/syllabus-sbg) template.

## Layout

```
project.ptx              PreTeXt project manifest (web, print, scorm targets)
publication/             Publication file: chunking, theme, brand logo, version flags
assets/                  Logos and favicons
source/
  main.ptx               Document root; XIncludes every section below
  course-vars.xml        Per-course values (see below)
  docinfo.ptx            External asset directory
  frontmatter.ptx        Author, copyright, license
  contact_information/   Instructor info, office hours, email etiquette
  course_information/    Description, topics, prerequisites, SLOs, methods
  evaluation/            Assessments, homework, scoring scale, grading scale
  standards/             The 18 standards, in five groups
  course_policies/       Textbook, attendance, late work, make-ups, honor code
  student_services/      Disability, counseling, ENS, withdrawal, LMS help, tutoring
  schedule/              make_schedule.py and the main.ptx schedule table
```

## Course details

Most per-course details are defined in [`source/course-vars.xml`](source/course-vars.xml), which the publication file names as its customizations file: the course number, section, term and year; the instructor's name and contact information; the department and institution; the textbook title and author; and the drop-with-a-`W` deadline.

Each value is a `<custom name="...">` element, and PreTeXt substitutes it for every `<custom ref="..."/>` in the source, so editing it in one place updates every section that references it.
A value may contain markup; for example, `website` holds a complete `<url>` element, since a custom value cannot be used inside an attribute.
To add a value, add a `<custom name="...">` to `course-vars.xml` and reference it with `<custom ref="..."/>`.

The textbook is David Austin's [*Understanding Linear Algebra*](https://understandinglinearalgebra.org/ula.html), which is free online. The links to it are in [`course_policies/textbook.ptx`](source/course_policies/textbook.ptx).

### Standards

Each file in [`source/standards/`](source/standards) is a standard *group*, with one `subsubsection` per standard. Each standard has an "I can…" assemblage that lists what mastery looks like and the homework from the textbook that goes with it.

| File | Group | Standards |
| --- | --- | --- |
| [`01.ptx`](source/standards/01.ptx) | Systems of Equations (SE) | 2 |
| [`02.ptx`](source/standards/02.ptx) | Vectors and Matrices (VM) | 5 |
| [`03.ptx`](source/standards/03.ptx) | Invertibility and Bases (IB) | 4 |
| [`04.ptx`](source/standards/04.ptx) | Eigentheory (ET) | 3 |
| [`05.ptx`](source/standards/05.ptx) | Orthogonality (OR) | 4 |

IDs follow the template's convention: `standard_group_N` for a group and `standard_group_N-M` for a standard inside it.

[`evaluation/grading_scale.ptx`](source/evaluation/grading_scale.ptx) is written for **18** standards (A for 17–18, B for 15–16, and so on). It is not computed from the standards files, so update the cutoffs if the number of standards changes.

## Building

[`requirements.txt`](requirements.txt) pins the PreTeXt-CLI version to build with. With the CLI installed:

```sh
pip install -r requirements.txt
pretext build          # build the default target (web)
pretext view           # preview in a browser
```

[`project.ptx`](project.ptx) defines three targets: `web` (HTML), `print` (PDF), and `scorm` (HTML packaged for an LMS). Build one at a time with `pretext build web`, and so on.

[`.devcontainer/devcontainer.json`](.devcontainer/devcontainer.json) lets the project be built in GitHub Codespaces, and [`.github/workflows/pretext-cli.yml`](.github/workflows/pretext-cli.yml) builds it on every pull request.

## Schedule

[`source/schedule/main.ptx`](source/schedule/main.ptx) is a single table with one row per class meeting (MWF), with thin rules between days and heavy rules between weeks. Topics link to the matching section of the textbook. The table has no Homework column, because homework is listed with each standard.

`make_schedule.py` generates a blank skeleton for a new term (see the [template README](https://github.com/farmanb/syllabus-sbg#schedule) for usage). It refuses to overwrite the existing `main.ptx` unless you pass `--force`.

In each Topic cell, put text that may need to wrap inside a `<p>`, and give a day with two topics two `<line>` elements. The `Assessments` and `Make-up Policy` sections both cross-reference the schedule, so mark the reassessment days there.

## Optional sections (version flags)

Sections tagged with a `component` attribute appear only when that component is listed in `<version include="…"/>` in [`publication/publication.ptx`](publication/publication.ptx).

| Flag | Controls | This course |
| --- | --- | --- |
| `homework` | The Homework section, and the Evaluation paragraph saying that mastering a standard takes an `M` on both the homework and an in-class assessment. | on |
| `BARC` | BARC university tutoring resources. | off |
| `mathclub` | Math Club tutoring resources. | off |

## License

This work is licensed under the [Creative Commons Attribution-ShareAlike 4.0 International License](https://creativecommons.org/licenses/by-sa/4.0/). See [`LICENSE`](LICENSE) for the full text.
