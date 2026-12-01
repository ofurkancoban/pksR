## Update to version 0.2.0

* `pks_get()` returns the official district names and six detail columns
  of the source tables (district type, firearm cases, suspects by sex and
  nationality). A new vignette describes them.
* As asked by the CRAN team after the first submission, single quotes in
  the Title and Description are used only around package and software
  names.

## R CMD check results

0 errors | 0 warnings | 0 notes

## Test environments

* local: macOS 27.2 (aarch64), R 4.6.0
* win-builder: R-release and R-devel
* GitHub Actions: macOS (release), Windows (release), Ubuntu (devel,
  release, oldrel-1)

## Reverse dependencies

There are no reverse dependencies.

## Notes for the reviewers

* The package downloads data releases from GitHub
  (https://github.com/ofurkancoban/pksR-data). Examples that need the
  internet run only in interactive sessions (`@examplesIf interactive()`).
  Without internet the functions stop with an informative message or use
  the cache.
* Tests run offline with mocked responses (httr2::local_mocked_responses()).
* Files are written only to tools::R_user_dir("pksR", "cache"), and only
  when the user downloads data.
