Repo: OSGeo/grass (base: main) <- Shreyanshsingh23:cmake-escape-fix
Title: cmake: Escape backslashes in docs grep pattern and file regexes

## Description

`\|` and `\.` inside quoted CMake arguments are not valid escapes. I changed them to `\\|` and `\\.` in `build_addon.cmake` (file regexes) and `generate_docs.cmake` (the grep pattern), matching `include/Make/HtmlRules.make`.

## Motivation and context

Refs #8220 (the CMP0010 warnings part; the library loading part was already fixed by 2dccbe6).

In an addon `CMakeLists.txt` without `cmake_minimum_required()`, CMake keeps the backslash and prints the CMP0010 warnings from the issue. In the GRASS build itself the backslash is dropped, so the `grep -v` pattern matched nothing. mkhtml.py strips those lines later, so the HTML output was not affected.

## How has this been tested?

- `cmake -P` scripts including the old and new `build_addon.cmake`, with and without a policy version: old code warns or drops the backslash, new code keeps `\|` in both cases without warnings.
- Full CMake configure and build on Ubuntu 24.04 (`-DWITH_PDAL=OFF`): no escape warnings, build succeeds.
- `gersemi --check` passes on both files.

## Types of changes

- [x] Bug fix (non-breaking change which fixes an issue)
- [ ] New feature (non-breaking change which adds functionality)
- [ ] Breaking change (fix or feature that would cause existing
functionality to not work as before)

## Checklist

- [x] PR title provides summary of the changes and starts with one of the
[pre-defined prefixes](utils/release.yml)
- [x] My code follows the [code style](doc/development/style_guide.md)
of this project.
- [ ] My change requires a change to the documentation.
- [ ] I have updated the documentation accordingly.
- [ ] I have added tests to cover my changes.

I used an AI assistant while working on this; I reviewed and tested the change.
