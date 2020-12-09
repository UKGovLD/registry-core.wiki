Version 2.2.0 is a minor release of registry-core which adds new features and fixes some minor bugs.

This version is compatible with version [2.2.0](https://github.com/UKGovLD/registry-config-base/releases/tag/registry-config-base-2.2.0)
of registry-config-base, and some new features require this version.

## Acknowledgments

This release was supported and funded by French geological survey –  [BRGM](https://www.brgm.eu/) and the French environmental information systems research center – INSIDE.

## Features

### Internationalisation
Added support for internationalisation of the registry UI,
including some enhancement of multilingual data presentation and making the UI fully translatable.

[Documentation](https://github.com/UKGovLD/registry-core/wiki/Internationalisation)

### Notification
Added support for publishing registry events to external notification systems, eg. through JMS or STOMP protocol.

[Documentation](https://github.com/UKGovLD/registry-core/wiki/Notification)

### ROR Format
Added a new download format for registers which conforms to [INSPIRE](http://inspire.ec.europa.eu/registry)
registry federation standards.

[Documentation](https://github.com/UKGovLD/registry-core/wiki/ROR-Format)

## Minor Changes
* Enhanced the presentation of multilingual values in HTML and CSV formats so that they are ordered deterministically.

## Bug Fixes
* [120](https://github.com/UKGovLD/registry-core/issues/120) - Fixed media type errors on login and user management forms.