# Changelog

## [0.6.5](https://github.com/Victor02091/template_python_project/compare/v0.6.4...v0.6.5) (2026-12-05)


### Bug Fixes

* remove usleess python installation step in ci ([5e6c111](https://github.com/Victor02091/template_python_project/commit/5e6c1112d7780c76927272a5733cc58a34b8a890))
* verify release-please changelog workflow ([40df07d](https://github.com/Victor02091/template_python_project/commit/40df07d8f8715040ef6732948a346f71a7fdf583))


### Performance Improvements

* use hatchling for faster builds ([60b764f](https://github.com/Victor02091/template_python_project/commit/60b764f4368236fb214e337b65b02a3078ad44bb))

## [0.6.4](https://github.com/Victor02091/template_python_project/compare/v0.6.3...v0.6.4) (2026-11-29)


### Bug Fixes

- verify release-please workflow ([5adf5cb](https://github.com/Victor02091/template_python_project/commit/5adf5cb4026f10954d03461bee008285761b70ed))

## [0.6.3](https://github.com/Victor02091/template_python_project/compare/v0.6.2...v0.6.3) (2026-11-01)


### Bug Fixes

- use head commit in ci instead of latest tag

### Documentation

- add copier terminal demo
- add mkdocs ui screenshot section

### Miscellaneous Chores

- bump actions versions

## [0.6.2](https://github.com/Victor02091/template_python_project/compare/v0.6.1...v0.6.2) (2026-09-07)


### Code Refactoring

- rename entrypoint start-app to start-main

## [0.6.1](https://github.com/Victor02091/template_python_project/compare/v0.6.0...v0.6.1) (2026-09-07)


### Documentation

- add project structure in readme

## [0.6.0](https://github.com/Victor02091/template_python_project/compare/v0.5.3...v0.6.0) (2026-08-07)


### Features

- add pkg_root
- use validators to check user inputs
- auto format and fix code after generation
- add end of generation message

### Bug Fixes

- use uv to run .setup.py

### Miscellaneous Chores

- add license

## [0.5.3](https://github.com/Victor02091/template_python_project/compare/v0.5.2...v0.5.3) (2026-08-03)


### Bug Fixes

- gitemail so setup tool is happy
- remove precommit hook from initial commit

### Documentation

- add template parameters documentation

### Miscellaneous Chores

- add CI to check template

## [0.5.2](https://github.com/Victor02091/template_python_project/compare/v0.5.1...v0.5.2) (2026-05-07)


### Bug Fixes

- "paths" instead of "imports"
- remove emoji library to clean mkdocs.yaml

## [0.5.1](https://github.com/Victor02091/template_python_project/compare/v0.5.0...v0.5.1) (2026-02-23)


### Features

- add deploy doc on github pages
- add contacts in readme
- publish tests results on github action

### Bug Fixes

- use uv run mypy in precommit to ensure reproductibility
- pass filenames for better reproductibility

## [0.5.0](https://github.com/Victor02091/template_python_project/compare/v0.4.0...v0.5.0) (2026-02-15)


### Features

- add mkdocs documentation
- detect git url for mkdocs
- enforce docstring when mkdocs

### Bug Fixes

- missing notebook index.md

### Documentation

- add mkdocs info

### Other

- fix line too long

## [0.4.0](https://github.com/Victor02091/template_python_project/compare/v0.3.0...v0.4.0) (2026-02-08)


### Features

- add test env
- add mypy
- add mypy in pre-commit
- add mypy in CI
- add ty

### Bug Fixes

- use pytest-env to avoid pydantic to crash
- update new hook name

### Documentation

- add repo structure image
- add doc on how to manage packages
- add --dev flag exemple

### Other

- add missing new line

## [0.3.0](https://github.com/Victor02091/template_python_project/compare/v0.2.1...v0.3.0) (2026-02-06)


### Features

- add .env example
- add constants.py
- add logging

### Bug Fixes

- don't commit when updating
- prevent commit during updates
- error in bash command

### Documentation

- correct . for consistency

## [0.2.1](https://github.com/Victor02091/template_python_project/compare/v0.2.0...v0.2.1) (2026-02-05)


### Documentation

- update ci/cd description

## [0.2.0](https://github.com/Victor02091/template_python_project/compare/v0.1.0...v0.2.0) (2026-02-05)


### Features

- add ANN and ARG ruff rules
- add github action and bitbucket pipelines
- autodetect folder name

### Documentation

- update link
- add test folder to default command

## 0.1.0 (2026-02-05)


### Features

- add gitignore
- add pyproject.toml
- add src folder
- add auto install of dependencies
- commit template init
- add vscode settings
- add lint rules
- add python 3.13
- add dockerfile
- add basic readme content
- add notebook folder
- add settings.py
- add author and email
- auto load git infos
- add tests folder and config
- add pre-commit
- add gitlab ci config

### Bug Fixes

- use project slug in pyproject
- remove duplicate dash
- add exception if install fails

### Documentation

- update readme
- add ruff commands
- add docker commands
- add instructions

### Code Refactoring

- use uv sync command instead of script

### Miscellaneous Chores

- init copier template

### Other

- t autodetect project name and project slug
- correct line too long
