# Changelog

All notable changes to this extension are documented here. The format
is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/).

## [1.0.15] - 2026-11-29

### Added
- PHP 8.5 support. Magento 2.4.9 runs on PHP 8.5; the module was linted and its unit tests pass on PHP 8.5 with no deprecation notices.

### Fixed
- The product image plugins no longer calls `setAccessible()` on reflection objects, which has had no effect since PHP 8.1 and is deprecated in PHP 8.5.

## [1.0.14] - 2026-10-30

### Changed
- Released under the MIT License: this module is free and open-source software.

## [1.0.13] - 2026-10-04

### Fixed
- Hyva product page: the server-rendered main gallery image now carries the generated alt and title text instead of a placeholder label such as "Image"; merchant-written labels are still kept.
- The Alt Text Template and Title Text Template settings are now validated on save. Unknown tokens, unknown filters, incomplete tokens and templates longer than 255 characters are rejected with a message that names the problem.
- The help text of "Enable Template-Based Image Alt/Title" shows the token examples again.
