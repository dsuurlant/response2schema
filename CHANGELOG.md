# Changelog

All notable changes to this project will be documented in this file.

## [1.0.7](https://github.com/dsuurlant/response2schema/tree/1.0.7) (2026-12-13)

### Added
- Added .mailmap to unify author identities in git history

### Security
- Bumped `symfony/yaml` to v7.4.26 to fix CVE-2026-109413 (unbounded recursion in the YAML inline lexer)

## [1.0.6](https://github.com/dsuurlant/response2schema/tree/1.0.6) (2026-05-29)

### Changed
- Updated dependencies
- Updated PHPUnit config and test names

## [1.0.5](https://github.com/dsuurlant/response2schema/tree/1.0.5) (2024-11-26)

### Added
- Added NOTICE.md
- Added CHANGELOG.md
- Added box.json.dist for PHAR packaging

### Changed
- Updated .gitignore
- Updated LICENSE.md
- Updated author email

### Removed
- Removed `clue/phar-composer` as it is no longer updated and `symfony/process` needs a security fix

## [1.0.4](https://github.com/dsuurlant/response2schema/tree/1.0.4) (2023-10-09)

### Changed
- Bump dependencies to fix [CVE-2023-29197](https://github.com/advisories/GHSA-wxmh-65f7-jcvw)

## [1.0.3](https://github.com/dsuurlant/response2schema/tree/1.0.3) (2022-10-07)

### Changed
- Updated Symfony dependencies
- Updated PHP min requirement
- Use newer Phar packager
- Updated author email

### Removed
- Removed travis config + badge

## [1.0.2](https://github.com/dsuurlant/response2schema/tree/1.0.2) (2021-03-27)

### Changed
- Update to last minor OAS version
- Update dependencies
- Replace `fzaninotto/faker` with `fakerphp/faker`
- Update contact information

## [1.0.1](https://github.com/dsuurlant/response2schema/tree/1.0.1) (2020-05-26)

### Added
- Add bin reference to composer.json

### Changed
- Update README.md

## [1.0.0](https://github.com/dsuurlant/response2schema/tree/1.0.0) (2020-05-25)

### Added
- Initial commit
