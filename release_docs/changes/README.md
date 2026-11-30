# Changelog fragments

Do not edit the entries in `release_docs/CHANGELOG.md` directly. Each pull
request describes its change in a new file in this directory, called a
*fragment*. Because every pull request adds its own file, pull requests no
longer conflict with each other over `CHANGELOG.md`.

`bin/make_changelog` renders the fragments into the generated block of
`CHANGELOG.md` (between the `BEGIN GENERATED CHANGELOG ENTRIES` and
`END GENERATED CHANGELOG ENTRIES` markers). A scheduled workflow regenerates
and commits that block on `develop`, and the release tarballs are always built
from freshly generated entries. The rest of `CHANGELOG.md` (Executive Summary,
Platforms Tested, Known Problems) is still maintained by hand.

## Where a fragment goes

```
release_docs/changes/
  breaking/<name>.md                  # Breaking Changes
  deprecation/<name>.md               # Deprecations
  feature/<component>/<name>.md       # New Features & Improvements
  bugfix/<component>/<name>.md        # Bug Fixes
  platform/<name>.md                  # Support for new platforms and languages
```

`<component>` is one of:

| Directory       | Rendered heading   |
|-----------------|--------------------|
| `configuration` | Configuration      |
| `library`       | Library            |
| `parallel`      | Parallel Library   |
| `fortran`       | Fortran Library    |
| `cxx`           | C++ Library        |
| `java`          | Java Library       |
| `hl`            | High-Level Library |
| `tools`         | Tools              |
| `performance`   | Performance        |
| `documentation` | Documentation      |
| `testing`       | Testing            |

## Naming a fragment

```
[<issue#>-]<short-description>.md
```

* Lowercase letters, digits and hyphens only, at most 64 characters.
* Start with the GitHub issue number when there is one, e.g.
  `6655-filter-pipeline-max-nfilters.md`.
* Names must be unique across the whole directory.

Within a section, entries are listed in file name order.

## What a fragment contains

The text that would previously have been added to `CHANGELOG.md`. Feature,
bug fix and deprecation fragments start with a `### ` title; breaking change
fragments may instead be a single `- ` bullet. Do not use `#` or `##`
headings, which belong to the generated sections. Example,
`bugfix/library/6655-filter-pipeline-max-nfilters.md`:

```markdown
### Fixed an assertion failure when a filter pipeline contains `H5Z_MAX_NFILTERS` filters

   An `assert()` in the internal function `H5Z_pipeline()` caused a crash in debug
   builds of the library when a filter pipeline contained exactly `H5Z_MAX_NFILTERS`
   filters. ...

   Fixes GitHub issue #6655
```

A change that needs entries in more than one section, such as a feature that
is also a breaking change, gets one fragment in each.

## Checking a fragment

```
bin/make_changelog --check     # validate every fragment
bin/make_changelog --draft     # print the rendered entries
```

The "Changelog" check on each pull request runs `--check` and fails if the
pull request adds no fragment. Pull requests that need no changelog entry
(CI, test-only or other internal changes) can be given the `skip-changelog`
label instead.

## At release time

The release manager runs `bin/make_changelog`, reviews the result and edits
the hand-written sections of `CHANGELOG.md`. After the release branch is
created, the fragments are deleted from `develop` (keep this README), which
empties the generated block for the next release. See
`release_docs/RELEASE_PROCESS.md`.
